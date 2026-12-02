---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | home (it) | Firecrawl scrape, waitFor 5000, maxAge 0: rendered body, no header or menu | none |
| 2026-11-26 | company | navigation menus, FAQ accordions | Playwright: menus and FAQ answers open only on click, one answer open at a time (click each, read after each) | none |
| 2026-11-26 | company | service, Dual, blog, event, jobs pages | Exa fetch (batched): full text, but FAQ answers and Dual product tabs collapsed; /it/ai-framework redirects to /en | /it/about not found |
| 2026-11-26 | company | LinkedIn company and profiles, press | Exa search (category people, descriptive queries): profile text with dates | none |
| 2026-11-26 | competitors | Reply AI hub, Codemotion for-companies home and conference page (JS counters) | Firecrawl scrape, 5 to 6 s wait | Exa fetch returned 560 characters on Reply and counters at 0 on Codemotion |
| 2026-11-26 | competitors | Talent Garden corporate pages, Codemotion tech hiring, Machine Learning Reply, sitemap.xml | Exa fetch | none |
| 2026-11-26 | competitors | funding, headcount, rankings, national statistics | Exa search | none |
| 2026-11-26 | audience | Jobs board (58k characters), AI Adoption deck PDF, blog case pages, Substack and interview pages | Firecrawl scrape (waitFor 5000, maxAge 0) for the jobs page; Exa fetch for blogs, PDF, interviews (cap 9,000 to 12,000 characters cuts long pages) | Playwright script on /it/dualintelligence found no FAQ question buttons, Dual FAQ still unopened |
| 2026-11-26 | audience | founders' LinkedIn posts and articles, company registries, annual reports, press | Exa search (descriptive queries, category people for posts); registries and reports come back as highlights | none |
| 2026-11-26 | audience-deep | Reddit threads | Firecrawl search with includeDomains reddit.com returns titles and 100 to 300 character excerpts only | Exa search returns no Reddit; Exa fetch SOURCE_NOT_AVAILABLE; Firecrawl scrape unsupported; Playwright on a thread lands on "Prove your humanity" |
| 2026-11-26 | audience-deep | G2, Capterra, Gartner reviews, job ads of Allianz, Intesa Sanpaolo, Generali, podcast transcripts | Exa search highlights carry review text and full ad bodies; Firecrawl scrape for Gartner (summary only, reviews behind login) and a podcast transcript (47k characters, read by pattern search) | none |
| 2026-11-26 | audience-deep | Osservatori del Politecnico di Milano press releases and reports | Exa search highlights give the full press release; reports are behind a login | report extract |
| 2026-11-26 | narrative | Meta Ad Library (keyword search, Italy, all ads) | Playwright: rendered after 6 s, read with innerText in two slices; keyword search shows ads by others that name the company, the company's own page shows a single advertiser result | none |
| 2026-11-26 | narrative | LinkedIn Ad Library | Chrome browser, own tab, get_page_text: list page text only; detail page not opened | Playwright: HTTP 403, Cloudflare "Attention Required!" |
| 2026-11-26 | narrative | GitHub repo and releases, Glassdoor, Jobstore, Hugging Face dataset, press | Exa search (repository stats and review text come back as highlights) | none |
| 2026-11-26 | narrative | Luma events calendar | Firecrawl scrape, waitFor 5000, maxAge 0: past events only, years not printed | none |
| 2026-11-26 | voice | datapizza.tech home, inner pages, blog index and posts, compiled stylesheets, logo svg | curl with a browser user agent: the Next.js site is server rendered (549,000 characters on the home), copy, CSS tokens and font loader read at no scraper call | none |
| 2026-11-26 | voice | branding format on home and one inner page | Firecrawl scrape, formats branding, waitFor 5000, maxAge 0: primary and secondary match the stylesheet tokens, the accent #86EFAF is an unused token and the logo red is missed | none |
| 2026-11-26 | voice | LinkedIn company page and founders' posts, Telegram, YouTube, Spotify, podcasts | Exa fetch on the company page returns record plus nine recent posts with dates and reactions; Exa search (category people) returns founders' posts whole | Instagram: Exa fetch of a counter site returned profile numbers only, no captions |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
