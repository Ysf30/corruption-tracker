# American Political Corruption Tracker

A structured, searchable database of potential corruption, conflicts of interest, and abuses of power involving Donald Trump, his administration, and Republican officials — from January 20, 2025 onward.

## Bounty

- **Bounty:** https://poidh.xyz/base/bounty/1577 — "Build an American Political Corruption Tracker"
- **Reward:** 0.0033 ETH (~$5.27)
- **Deadline:** Sunday, December 6, 2026, 11:59pm PST
- **Claims already in at build time (Dec 3, 2026):** 6

## Live site

- **Live URL:** https://ysf30.github.io/corruption-tracker/
- **Source (this repo):** https://github.com/Ysf30/corruption-tracker
- **Screenshot:** `screenshot-live.png` (full page, taken of the live site)
- **Dataset:** [`data.json`](data.json) — publicly downloadable from the live app (Download dataset button)

## Features

- **17 sourced entries** at launch (7 pardons & clemency, 3 crypto conflicts, 2 oversight removals, 1 foreign gift, 4 Justice Dept. interference)
- **Interactive US state tile map** — click a state to filter entries tied to it; "Federal / nationwide" chip for federal entries
- **Search + filters** — full-text search across titles, summaries, people, organizations; filter by category and status; sort newest/oldest
- **Status labels on every entry** — Documented fact / Court finding / Under litigation / Under inquiry / Allegation, with definitions on the page. Allegations are paired with the denial or official response where one exists.
- **Source links on every entry** — primary documents (White House, DOJ, court opinions, congressional record) and major-outlet reporting (AP, Reuters, NPR, CNN)
- **Downloadable dataset** — `data.json` ships in the repo and via the in-app download button
- **Methodology section** — inclusion criteria, attribution, and a repeatable process for adding entries

## Data collection methodology

1. **Scope:** Trump, his administration, and Republican officials; coverage from Jan 20, 2025 onward (the bounty brief).
2. **Inclusion rule:** an entry is added only when the event is documented by a primary document or reported by a major outlet or oversight body. No entry without a working source link.
3. **Verification:** dates, people, and dollar figures were checked against the cited source (e.g. $350M in $TRUMP trading fees per Senate findings; ~$661–680M Milton restitution per AP/House; $400M Qatar jet per Pentagon reporting).
4. **Status honesty:** allegation stays allegation until a court or official finding says otherwise. The tracker is a research index, not a verdict.

## Sources used per entry

AP, Reuters, NPR, CNN, Military.com, The Denver Post, plus primary documents from the White House, the Department of Justice, the U.S. District Court (SDNY), the Congressional Research Service, and the U.S. Senate. The project also credits the work of ProPublica, the Project On Government Oversight (POGO), Citizens for Responsibility and Ethics in Washington (CREW), and Heather Cox Richardson, as named in the bounty brief; per-entry citations link to the actual reporting used.

## Design choices

- Static HTML/CSS/JS only — no build step, no backend, no trackers.
- Data lives in `data.json` and is embedded in `index.html` at build time, so the page works even if the fetch fails; the downloadable `data.json` is the canonical dataset.
- Open Graph image `og.png` (1200×630) references poidh bounty #1577.
- A link back to the original poidh bounty is in the footer.

## How to update (repeatable process)

1. Find reporting from the outlets above.
2. Verify the date, people, and any dollar figure against the source.
3. Append one object to `data.json` with the same fields (`date, title, people, orgs, category, status, states, summary, sources`).
4. Label its status honestly; never add an entry without a source link.
5. Rebuild (the page embeds `data.json`) and push — the map, filters, stats, and download update together.

## Build notes

Built December 3, 2026. No wallet was connected and nothing was paid to build or deploy this — static hosting only (GitHub Pages).
