# TrueTourney — youth sports tournament directory

**Live:** https://www.truetourney.com/
**Built and operated by:** [Joshua Winningham](https://www.joshwinningham.com)

> The source code for TrueTourney is private. This repository is a public showcase: a product overview, [architecture notes](ARCHITECTURE.md) derived from the real codebase, and [screenshots](screenshots/) of the live product. A code walkthrough is available on request via https://www.joshwinningham.com/#contact.

## What it does

TrueTourney is a directory of youth travel baseball and fastpitch softball tournaments across nineteen US states (Texas, Tennessee, Arkansas, Mississippi, Georgia, Alabama, Louisiana, Florida, Oklahoma, Missouri, Kentucky, Indiana, Pennsylvania, Kansas, Ohio, West Virginia, Illinois, Virginia and South Carolina). Instead of marketing copy, every listing shows the numbers families actually compare: entry fee, gate fee, games guaranteed, and live spots remaining, broken down by division.

The data comes from a scheduled crawl of public USSSA state event sites, plus tournaments that directors submit and that are verified by hand, normalized into one schema and republished as a fully static Next.js site that rebuilds after every refresh. As of December 10, 2026 the home page counts 2,422 upcoming tournaments, and the site tracks 25,154 divisions across 36 state-and-sport hubs and 355 city pages.

## Who uses it

- **Families and coaches** comparing weekends: browse by state, sport, age group, month or city, filter instantly, then jump to the sanctioning body's registration page.
- **Tournament directors**: list a new event or claim an existing listing for free through the directors form, with the option to publish their contact details. Each director who lists gets a private link to review and correct their listings.
- **Search engines and AI assistants**: every page carries structured data (SportsEvent, CollectionPage, Organization) and a public `/bot` page documents the crawler.

## My role

I designed, built, deployed and operate TrueTourney solo: product scope, the data pipeline, the Next.js site, SEO, email, hosting and the daily operations that keep the data fresh. The project started in mid-August 2026, reached its first eight states by late September 2026 and nineteen by December 2026 through phased state launches.

## Key features

- **State and sport hubs** with facet pages by age group (5U–18U), month and city, all statically generated, plus a Baseball / Fastpitch switch on every state page and a header menu per sport.
- **Instant client-side filtering** by typing or clicking chips; chips combine with OR inside a facet and AND across facets, so no combined-facet pages are needed.
- **Event detail pages** with per-division entry fee, gate fee, games guaranteed, format and fill, plus "+N teams this week" momentum and a short "What's changed" line derived from the change log.
- **Similar tournaments the same weekend** on event pages: up to three events in the same sport on overlapping dates, sharing an age group, within about 60 miles and with room left.
- **Add to calendar** (Apple/Outlook `.ics` and Google Calendar), on the page and in the sticky bar beside Register, plus directions links for every venue and a share button.
- **Registration links, calendar adds and shares are logged** server-side by the redirect, calendar and share routes, with bot filtering, so outbound activity can be reported without any client-side tracking script.
- **Director listings**: tournaments submitted through the directors form are verified by hand and published beside the crawled events, a director's tournaments link to each other, and a form whose notification email can't be sent is held and delivered later.
- **Email alerts and saved searches**, built and switched off until launch: watch an event or save a search, confirm by email, then get a daily digest of what changed.
- **Guides** on what a tournament weekend really costs: entry fees, gate fees, stay-to-play hotels and USSSA age divisions.
- **Data quality guards** that refuse to overwrite a good snapshot with an incomplete crawl, and an append-only change history behind every listing.
- **Search-ready output**: per-page metadata built from the data, JSON-LD, dynamic Open Graph images, sitemap with real `lastmod`, `llms.txt`.
- **Automated checks on every pull request**: GitHub Actions type checks the pipeline and the site, runs the unit tests, then builds the site and drives it with 15 Playwright browser tests at desktop and phone size.

## Tech stack

| Layer | Choice |
|---|---|
| Site | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4 |
| Data pipeline | Node.js 22, TypeScript, cheerio (HTML parsing), native `fetch` |
| Data store | JSON snapshots and an append-only change log committed to git |
| Click buffer | Upstash Redis (REST), also holding director forms until their email can be sent |
| Alerts store | Postgres (Neon, HTTP driver), built and switched off |
| Email | Resend (director notifications; alert emails once alerts launch) |
| Geocoding | US Census Geocoder, Nominatim fallback, committed cache |
| Hosting | Vercel (static build, Analytics, Speed Insights, cron) |
| Scheduling | launchd on a Mac mini for the nightly crawl; Vercel cron for the site's own jobs |
| Testing and CI | Playwright (Chromium, desktop and phone size), Node's built-in test runner, GitHub Actions |

## Why it's built this way

- **Git is the database.** Snapshots, the change log, the event identity index, geocodes and click logs are committed files. That gives complete history for free, lets the site be purely static, and means a bad crawl can never corrupt production: if the guards reject a run, nothing is committed and yesterday's site stays up.
- **Static site, rebuilt per data commit.** A directory that changes once a day does not need a database behind every request. Every page renders in the build, and Vercel's git integration redeploys only when files under the site change.
- **Redis only as a buffer.** Outbound clicks are the main thing that happens at request time. They are pushed to a Redis list and drained nightly into the committed log, so the durable record stays in git and the runtime dependency stays tiny. The one other use is a short list of director forms whose email could not be sent, which an hourly job empties.
- **Trust the numbers, not the source.** The upstream division endpoint intermittently answers "no data" for about 5% of events. The pipeline treats an empty answer as a suspect, re-asks later in the run, carries known divisions forward on error, and caps how many divisions any single day is allowed to remove. Raw source strings are stored beside normalized values so a parsing bug can be fixed without re-crawling.
- **Compliance first.** Only one source is crawled, after a written terms-of-use and robots.txt review. The crawler is single-threaded at roughly one request per second, announces itself with a named user agent and a public `/bot` page, stores no youth personal data, and publishes director contact details only when the director opts in.
- **Launch switches, not rewrites.** Adding a state is a one-line change in a list (a crawled state also joins a second list in the same file), and a state opened by a director listing gets a sport page only while it has an upcoming event there; city pages are earned by event count and persist once created, protecting the search equity of every URL.

## Screenshots

| | |
|---|---|
| ![Home](screenshots/01-home.png) | ![State and sport hub](screenshots/02-state-sport-hub.png) |
| ![Event detail](screenshots/03-event-detail.png) | ![Directors page](screenshots/04-directors.png) |

## Source and walkthrough

The production repository is private because it contains the crawler, operational scripts and data. I am happy to walk through the code, the pipeline guards and the deployment on a call: **https://www.joshwinningham.com/#contact**.
