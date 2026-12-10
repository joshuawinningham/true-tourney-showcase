# TrueTourney — architecture notes

These notes describe the real system as of December 2026. They are derived from the private codebase; nothing here is aspirational. Where a feature is built but not yet switched on (email alerts), it is called out as such.

## 1. System overview

TrueTourney is two projects in one repository:

1. **Data pipeline**: plain Node.js/TypeScript scripts that crawl, normalize, diff, geocode and commit tournament data.
2. **Site**: a Next.js 16 App Router application that imports the committed JSON at build time, including the hand-verified director listings, and renders every public page statically.

```mermaid
flowchart LR
    subgraph Sources
        U[USSSA state event sites<br/>38 subdomains: 19 states x 2 sports]
    end

    subgraph Pipeline["Daily pipeline (Node 22 + cheerio)"]
        C[Crawl listings, detail pages,<br/>division tables] --> G[Crawl guards]
        G --> D[Diff vs previous snapshot<br/>append changes.jsonl]
        D --> GEO[Geocode venues<br/>Census, then Nominatim]
        GEO --> CP[City-page registry]
    end

    subgraph Git["Git repository (the data store)"]
        E[events.json snapshot]
        CH[changes.jsonl]
        IDX[event-index.json]
        GC[geocodes.json]
        DL[director-listings.json]
        CL[clicks/YYYY-MM.jsonl]
    end

    subgraph Vercel
        B[Static build<br/>Next.js 16] --> S[www.truetourney.com]
    end

    R[(Upstash Redis<br/>click buffer)]
    M[Resend]

    U --> C
    CP --> E & CH & IDX & GC
    E --> B
    CH --> B
    DL --> B
    S -- "/go/* redirects" --> R
    R -- nightly drain --> CL
    S -- director form --> M
    M -- verified by hand --> DL
```

**Scheduling.** A shell script runs under launchd on a Mac mini, the only crawl host since December 2026, at 04:00 (America/Phoenix) with a retry at 08:00. Each run checks git history for today's "Data refresh" commit and exits if the crawl already happened, so the retry is a no-op on a day 04:00 succeeded and the source sees exactly one crawl per day. The crawl does not run on GitHub Actions, because the source's CDN blocks GitHub-hosted runners; GitHub Actions is used for the checks in §6 only. The site's own scheduled jobs (the alerts digest and held director forms, §5) run as Vercel cron routes.

**Deploy.** The pipeline commits and pushes; Vercel's git integration rebuilds the site. A `vercel.json` `ignoreCommand` skips the build when nothing under the site directory changed, so click-log-only commits do not trigger deploys.

## 2. Data model

All primary data lives in committed files. There is no relational database.

| File | Purpose |
|---|---|
| `events.json` | Full current snapshot of every crawled event and its divisions (~12.7 MB in December 2026). Copied into the site's `src/data` and imported at build time. |
| `director-listings.json` | Director-submitted tournaments in the same shape, one entry each with a `director:<n>` id, added by hand after the director is verified. Kept in its own file because the nightly crawl rewrites `events.json` wholesale; an entry without an approval date is held back. |
| `changes.jsonl` | Append-only diff log. One row per observed field change: timestamp, event id, event name, division (or null), field, old value, new value. A trailing 14-day window is bundled into the site to compute "+N teams this week". |
| `event-index.json` | Every event ever seen, keyed by id and never pruned, with first-seen and last-seen dates. Lets click and change rows for ended events still resolve to a name. |
| `geocodes.json` | Cache keyed by normalized address: lat/lon, source (census or nominatim), resolved-at; failed lookups are recorded and retried after 30 days. |
| `city-pages.json` | Registry of `state/sport/city` pages with the date each first qualified. Entries are never removed. |
| `clicks/<YYYY-MM>.jsonl` | Durable outbound-click log, one file per month, drained from Redis nightly. |

**Event record.** Each event carries: an id namespaced by source (`usssa:<id>`), name, sport (`baseball` or `fastpitch`), sanctioning body, event type (for example NIT or State Qualifier), start and end dates plus the raw date text, city and state plus the raw location text, age range plus the raw age text, event-level entry fee, gate fee text, director name, teams entered, registration URL, a list of venues (name, raw address, city, state, zip) and a list of divisions (name, sub-label, age, class, entry fee, gate fee, max entries, teams entered, games guaranteed, format, registration URL). Bookkeeping fields record `divisions_status` (`ok`, `empty` or `error`), when it was scraped and when content last changed.

Raw strings are kept next to normalized values on purpose: a parsing fix can be applied to the stored snapshot without re-crawling.

**Identity.** Event identity is the numeric source id. Division identity for diffing is name + sub-label + occurrence index. URL slugs are `<name>-<id>`, and only the trailing id is authoritative, so a renamed event's old URL still resolves and redirects (308) to the canonical slug.

**Redis.** One list key holds click rows pushed at request time; a second holds director forms waiting for their notification email (§5). The nightly drain reads the list length, fetches that many rows, appends them to the committed log, then trims exactly the count it read so rows arriving mid-drain survive. Re-reads are de-duplicated on the file side, because a lost click cannot be recovered but a double count can.

## 3. Data pipeline

The daily script runs these stages in order; a failing crawl stops the run and nothing is committed.

1. **Sync**: `git pull --rebase --autostash`, reinstall dependencies if the lockfile changed.
2. **Drain clicks** from Redis and commit them separately (runs before the crawl guard so the 08:00 retry still drains clicks on a day the crawl already ran).
3. **Crawl guard**: exit if today's refresh already exists in git history.
4. **Crawl** each of the 38 state-and-sport sites (17 of the 19 crawled states are published; the other two collect history ahead of launch):
   - Listing pages are paged and parsed with cheerio.
   - Detail pages yield labelled fields, hidden form inputs and a venues table.
   - Divisions come from the source's WordPress admin-ajax endpoint, which requires a per-page nonce read from inline script data. (The nonce requirement appeared unannounced in September 2026 and broke one day's crawl; the crawler now fetches it fresh per event.)
   - An event cross-listed on two subdomains is kept once.
   - Politeness: single-threaded, ~1.1 s between requests, a declared `TrueTourneyBot` user agent pointing to the public `/bot` page, and retries with 5 s / 20 s / 60 s backoff on 5xx and network errors. The source's disallowed API paths are never called.
5. **Suspect handling**: an empty division response only marks an event as suspect. It is re-asked at the end of that site's crawl (up to three bursts) and again in an end-of-run sweep. Only events empty in every time-separated pass are recorded as `empty`. Fetch errors mark the event `error` and the previous snapshot's divisions are carried forward rather than publishing an empty list.
6. **Crawl guards** refuse to overwrite the snapshot if any site returns zero events (a few small sites flagged as possibly empty may list none, if their listing page answered), more than 5% of division fetches errored, the total event count falls below half the previous snapshot, or the run would shed more divisions than a per-day budget allows (10 fully emptied events per day; partial losses capped at the larger of 25 or 4% of the previous snapshot, scaled by the baseline's age). Guard changes are validated by replaying them against every committed snapshot.
7. **Diff**: eleven event-level and six division-level fields are compared with the previous snapshot; additions, removals and changes are appended to the change log. Division churn is skipped when either side is in `error` status. `content_changed_at` is stamped only when content actually changed and feeds the sitemap's `lastmod`.
8. **Geocode** new venue addresses with the US Census batch geocoder first (public domain, no key), then Nominatim at one request per second as fallback. Google's geocoder is deliberately not used because of its caching and display terms. A no-op run makes zero network requests.
9. **City pages**: a city earns a page at three or more upcoming events and keeps it down to one.
10. **Commit and push** as the repository owner (required for Vercel's git integration to deploy), with pull-rebase-retry on conflict.

Logging is console output with per-site progress and field coverage. There is no paging; a failed run simply means no commit, and the 08:00 retry or the next night's run takes over.

## 4. Site

### Routes

| Route | Rendering | Notes |
|---|---|---|
| `/` | static | Organization and WebSite JSON-LD |
| `/[state]/[sport]` | static, `dynamicParams=false` | 36 hubs in December 2026: both sports for every crawled state, and a sport page for a director-only state while it has an upcoming event there; CollectionPage/ItemList JSON-LD |
| `/[state]/[sport]/[filter]` | static | age (`12u`), month (`september-2026`) or city slug |
| `/event/[slug]` | static for upcoming, on-demand for stale slugs | SportsEvent + BreadcrumbList JSON-LD; past events 404; renamed slugs 308 |
| `/event/[slug]/opengraph-image` | generated | per-event Open Graph card via `next/og` |
| `/event/[slug]/calendar.ics` | dynamic | inline `.ics`; `?to=google` redirects to the Google Calendar flow |
| `/event/[slug]/google-calendar` | dynamic | HTML page that navigates to Google's template URL (works around iOS cold-start app handoff) |
| `/go/[eventId]` | dynamic | logs the click, 302 to the registration URL |
| `/go/hotel/[eventId]` | dynamic | logs the click, 302 to a hotel search with dates pre-filled (used by calendar entries; the event page itself has no hotel links) |
| `/event/[slug]/share` | dynamic, POST | beacon from the share button; logs a share row, returns 204 |
| `/directors` | static + server action | submit or claim a tournament |
| `/directors/update` | dynamic, noindex | a director's private page for reviewing and correcting their listings |
| `/guides`, `/guides/*` | static | five guides on tournament costs and age divisions, each with its own share card |
| `/tournament-websites` | static + server action | request a stand-alone website for a tournament |
| `/alerts/manage`, `/api/alerts/*` | dynamic | subscribe, confirm, unsubscribe, manage and the daily digest cron; all 404 while alerts are switched off |
| `/api/directors/held` | dynamic, hourly cron | delivers director forms held when their email could not be sent |
| `/bot`, `/privacy` | static | crawler disclosure and privacy notes |
| `sitemap.xml`, `robots.txt`, `llms.txt` | generated / static | robots allows all crawlers; disallows `/go/`, calendar and share endpoints, alerts, and the director update page |

Venue pages are built but intentionally unpublished (not linked, not in the sitemap) until they meet a quality bar.

### Filtering

Listing pages ship all of a hub's events to the client, and a single component filters by text and chip selection. Because chips are OR within a facet and AND across facets, the site can offer rich filtering without generating combined-facet pages that would be thin for search.

### Structured data and metadata

Every route builds its title and description from the data (fee span, date span, cities, holiday weekends), sets a canonical URL, and emits JSON-LD. Event pages describe the organizer as a Person or Organization by heuristic, every venue as a Place with postal address and coordinates, and each division as an Offer marked in stock or sold out from fill data. Outbound registration links are `nofollow`; the event stats grid is `data-nosnippet`.

### Event page extras

Below the divisions, an event page can show other dates of the same series, a director's other tournaments (director listings only), and up to three similar tournaments the same weekend: same sport, overlapping dates, at least one shared age group, every field within about 60 miles in a straight line from the geocode cache, and at least one shared-age division with room. They are listed nearest first, never ranked by price, and the section is left off director-submitted listings. A "What's changed" line above Register reports up to three facts from the last 14 days of the change log, checked against the event as it stands today.

## 5. Key flows

### Authentication

There are no accounts and no admin UI. The two private pages, a director's update page and the alerts manage page, use a random key in the link instead of a login; for directors only the key's SHA-256 hash is committed, and both pages are noindex and disallowed in robots.txt. Director submissions and claims are verified manually by email reply, and a director's corrections arrive as an email that is applied by hand, so nothing on the site changes by itself. Operational tasks are local CLI scripts (click report, source probes).

### Director submissions (email)

The directors form posts to a Next.js server action. The action sends a plain-text notification through the Resend REST API to the directors inbox with reply-to set to the submitter. An automatic receipt to the submitter is built but switched off since December 2026, because each submission gets a personal reply. Mail is sent from a dedicated sending subdomain so its DKIM records stay clear of the root domain's SPF and MX. Tracking is disabled. A honeypot field silently accepts bot submissions. If the notification cannot be sent (a daily sending limit, an outage, a missing key), the finished email is parked in Redis and the director is told it arrived; an hourly Vercel cron delivers held forms once sending works again, removing each only after Resend accepts it. Only if the form cannot be held either is the user offered a pre-filled `mailto:` fallback. After each submission the form offers "Add another tournament" with the director's details still filled in.

### Email alerts (built, switched off)

Watching an event and saving a search (state, sport, optional age range) are built but not live: one environment flag makes the routes answer 404 and hides the Watch button and search prompts. A subscription is confirmed by an emailed link; a daily Vercel cron composes a digest of what changed for each subscriber from the change-log window that ships with each deploy, skips the run if that day's data has not landed, and records sends in a ledger so a re-run never mails twice. Rows live in Postgres (Neon, over its HTTP driver) and hold only ids, never names or fees. A random token in every link stands in for an account, and every email carries one-click unsubscribe headers.

### Outbound click tracking

Registration and hotel links go through `/go/*` routes; the calendar routes and the share beacon log their own rows the same way. Each route resolves the destination from the site's own data or a hardcoded template (no open redirects; unknown ids 404), then records a click row in Redis inside Next.js `after()` so the redirect is never delayed. Rows carry the timestamp, event id, destination, referrer, user agent, coarse geo from Vercel headers (country, region, city; never the IP), and a bot verdict from named, re-runnable rules (user agent, non-US geo, missing page referrer, and burst detection at report time). Rows are flagged, never dropped, and the report re-derives every verdict.

### Calendar

The `.ics` route generates the file inline; the Google path renders a tiny page that navigates to Google Calendar's template URL. The link builders have their own unit tests, run with `node:test`.

## 6. Deployment and operations

- **Hosting**: Vercel, project root set to the site directory, canonical host `www` with the apex redirecting. Vercel cron runs the alerts digest daily (it exits at once while alerts are off) and the held-forms delivery hourly.
- **Configuration**: environment variables for the Upstash REST URL and token (or the Vercel marketplace aliases), the Resend API keys and optional from-addresses, the alerts database URL and on/off switch, an optional cron secret, and source-probe credentials used only by the pipeline. Pipeline scripts load a local `.env` with a small hand-rolled parser; there is no dotenv dependency.
- **Runtime dependencies**: the pipeline depends on cheerio only; the site adds Neon's Postgres driver for alerts. The site has no component library and no client-side analytics beyond Vercel Analytics and Speed Insights (cookieless).
- **Privacy**: the site sets no cookies, has no accounts, and stores only coarse geo on click rows.
- **Testing and checks**: TypeScript strict mode across both projects, a `node:test` suite for calendar links, and crawl-guard replays against committed snapshots.
- **Browser tests** (added December 2026): 15 Playwright tests, each run in Chromium at desktop and phone size. They open a tournament from a list, check that Register goes through the logged `/go/` redirect and that an unknown event id is a 404, download the calendar file, filter a state page by typing and by chip, follow the sport switch and the header menus, and confirm the main pages fit a phone's width. The tests pick an event from the page they are on, because the data changes every night.
- **CI** (added December 2026): a GitHub Actions workflow runs on every pull request and on pushes to `main` that touch code or site data. One job type checks both projects and runs the unit tests; a second builds the site and runs the browser tests against that build. It uses no secrets. Vercel still builds and deploys on its own.
- **Test isolation**: the browser tests only ever run against a local server started with the click buffer and the mail key blanked, so a test click can never land in the real click log. They never follow a link off the site and never submit a form.
- **Failure modes**: a bad crawl produces no commit; a Redis outage loses that day's click rows but never blocks a redirect; an email outage holds director forms for later delivery, and only falls back to a `mailto:` link if they cannot be held.

## 7. Timeline

| Date | Milestone |
|---|---|
| 2026-08-15 | Pipeline scaffolded: normalized schema and crawler for Texas and Tennessee |
| 2026-08-25 | Arkansas and Mississippi launched |
| 2026-09-08 | Georgia and Alabama launched |
| 2026-09-11 | Source added a nonce requirement; crawler updated same day |
| 2026-09-22 | Louisiana and Florida launched (first eight states live) |
| 2026-09-24 | Division-shed guard split into two budgets; longer retry window |
| 2026-10-10 | Email alerts and saved searches built, switched off until launch |
| 2026-10-13 | Five guides published at `/guides` |
| 2026-10-24 | Railway crawl fallback removed |
| 2026-11-03 | Oklahoma, Missouri and Kentucky launched |
| 2026-11-17 | Indiana launched; director-submitted listings published, opening Pennsylvania; seven more states added to the crawl |
| 2026-11-19 | Event pages gain similar tournaments the same weekend, a "What's changed" line and a share button |
| 2026-12-01 | Kansas and Ohio launched; header menus per sport |
| 2026-12-07 | Mac mini becomes the only crawl host; click log split into monthly files |
| 2026-12-08 | Virginia and South Carolina launched; West Virginia and Illinois opened by director listings; private director update pages; held director forms |
| 2026-12-09 | GitHub Actions CI on every pull request; Playwright browser tests at desktop and phone size |

About 265 commits in the first six weeks, of which roughly 100 are automated data-refresh and click-log commits.
