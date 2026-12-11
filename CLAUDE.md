# Lawn and Pool Robots (lawnandpoolrobots.com)

Affiliate review site: robot lawn mowers, robotic pool cleaners, pool heat pumps, robot and battery snow blowers, and their setup and care. Owner: Raheel. All site email (hello@lawnandpoolrobots.com), notifications and questions go to raheelsohail@gmail.com. Timezone America/Chicago. Sister sites: stillwaterandsteam.com, teeroomjournal.com (do not cross-link heavily).

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (robot-mowers|pool-robots|snow-clearing|setup-care), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
- `static/`: style.css, favicon, robots.txt, `_redirects` (affiliate short links `/go/<name>`). `ga_id.txt` holds the Google Analytics ID.
- `social/<slug>.md`: social kit per guide (not published).
- Commit as "Lawn and Pool Robots" <aisignaldaily.news@gmail.com>; push with `git -c push.negotiate=true push origin HEAD:main`.

## Content rules (non-negotiable)
- Author byline is Raheel (real person). Never invent personas, testimonials, reviews, or claim hands-on testing that did not happen. Say "researched from specs, prices and owner feedback" unless Raheel tried it.
- Treat rated area and slope figures as the brand's best-case claims; say so.
- Every price, spec and warranty is checked against its source on the day of writing; link sources.
- Safety: robot mowers have blades (children, pets, wildlife); pool robots and chargers near water (follow the maker's electrical instructions). No pool-chemistry health claims.
- Affiliate links only through `/go/<name>` redirects once a program approves us; otherwise link to the brand page without tracking.
- Disclosure near the top of every page (template handles it). Discount codes only if provided by the brand or network. Never offer cashback or rebates from our commission.
- Never bid on brand names in paid ads.

## SEO / AEO checklist for every guide
Searcher-wording title and H2s; answer-first sentence under the title and every H2; one ORIGINAL cross-brand table (8-12 products, each row sourced); "Good for / Skip it if"; true cost-to-own math; FAQ in searcher wording; 3-5 internal links; visible updated date; sources. About one guide per day; never pad or duplicate. Seasonality: mower demand peaks April to July; publish mower buying guides before March.

## Affiliate programs (apply at 8-10 guides)
Snow clearing and pool heat pumps (added 2026-12-08): Greenworks (6% base, Rakuten), EGO via retailers, Yarbo (robot snow blower), online pool-equipment retailers for heat pumps. Snow safety: auger hazards, never clear a jam by hand; rated clearing area is a best-case figure.
Pool: Aiper (8-10%, 45d), CHASING (10%, Awin), Beatbot (~8%), WYBOT (Awin). Mowers: Mammotion (Impact/FlexOffers; also pool), Segway Navimow (Awin, 90d), eufy (7-15%), ANTHBOT (10%+, Awin), Hookii (5-12%, Awin), Sunseeker (5%, 60d), Ecovacs (5%), Dreame (6%+). Low: Worx (3%), Husqvarna (5%, dealer-led).

## Pain gaps (added 2026-12-11)
Before choosing a topic, read research/pain-gaps.md. Prefer its topics and add its table columns where they apply. It is not published (build.py only copies static/ and generated pages).

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Pull Google and Bing autocomplete for 3-5 seeds around the candidate topics (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them).
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.

## Season calendar (added 2026-12-11; our planning estimates, confirm with Google Trends when in doubt)
Dec-Feb: snow-clearing topics plus mower buying guides that must be live before March (mower demand peaks Apr-Jul). Mar-Aug: pool robots and pool heat pumps. Sep-Nov: mower winter storage, snow blowers.
When two candidate topics score about the same in the Topic value check, pick the one whose season is now or starts within 8 weeks (Google needs weeks to rank a new page).

## Build features (added 2026-12-11; keep them working)
build.py imports extras.py: social card images per guide (static/og/, committed; regenerated when a title changes), "Keep reading" related guides, real sitemap lastmod dates, /feed.xml, /llms.txt, WebSite/Organization/ProfilePage schema. Commit static/og/ with each new guide. Do not remove these.

## Money checklist for every guide (added 2026-12-11)
- Lead with the buying-intent answer, then the comparison table; every product row links the maker or retailer page (or /go/ once approved) so a click is one step away.
- Add a "Price check" line with the date and the cheapest place we found (maker or retailer), never invented discounts.
- Link the matching tool and 1-2 related guides (keeps readers on the site, which matters for ads later).
- Prefer topics with commissionable products (online sellers with affiliate programs listed above) over dealer-only products.
- One ORIGINAL visual per guide, drawn in code from the guide's own sourced numbers (inline SVG in the markdown, or a PNG made with Pillow saved under static/img/<slug>-*.png): e.g. run-time or cost-over-5-years bars, a sizing diagram, a room/clearance diagram. Give it alt text and a one-line caption with the source. Never copy brand photos unless a program supplies them for affiliates.
- Topic clusters: each hub gets one pillar guide plus narrow guides that link up to it; link new narrow guides to the pillar and the pillar back to them.
