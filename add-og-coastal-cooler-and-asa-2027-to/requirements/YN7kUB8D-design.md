# Design — Add OG, coastal cooler, and ASA 2027 to website

Step: https://trello.com/c/VfTyxkNl   Written: 2026-11-26 by task YN7kUB8D
Spec: `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-spec.md`
Ledger: `decisions/F3L-Series-Web-Site-decisions.md`

## Summary

Hand edits to two static pages, in the idiom Step 1 set (`.event-card` per contest, inline status line, no new CSS, no JavaScript):

1. `schedule.html`: reorder the events card to Upcoming then Completed, reverse the completed cards, add two 2027 cards, bring the OG 2027 card up to date, retitle the heading.
2. `index.html`: a new "2027 F3L Series Contests" card above the existing 2026 one.

Nothing else changes: `results.html`, `postal.html`, `styles.css`, `assets/`, `deploy/` are untouched.

## Facts gathered (2026-11-26)

| Contest | Dates | Source | State |
|---|---|---|---|
| Original Glider F3L 2027 | Mar 6–7, 2027 | already on `schedule.html`; F3XVault event 4536 ("OG F3L - 2027", PMGC gliderport, CD Edward LaCroix) | registration open, 9 pilots entered |
| ASA F3L International 2027 | Sat/Sun Jun 12–13, 2027 | step card | no F3XVault event or thread found |
| 3rd Annual F3L Coastal Cooler | Aug 28–29, 2027 | step card | no F3XVault event or thread found |

- F3XVault's F3L event search lists no 2027 event other than 4536, and no 2027 series (the newest is 438, "F3L Series of Contests 2026"). So the Results page has nothing to gain yet.
- CVRC (Dec 5–6, 2026; event 4516) is nine days out and still open for registration: it stays in Upcoming.
- The site is live on GitHub Pages; a `deploy/deploy.py` dry run today reports 0 new, 0 changed, 31 unchanged, and `Live: matches origin/gh-pages`. The plan for this step should therefore show exactly two changed files.
- `postal.html` already describes the schedule as "the 2026 and 2027 in-person contests"; no edit needed.
- No other page names a contest date (checked `about.html`, `host.html`, `howto.html`, `highstart.html`).

## schedule.html

The events card (`<div class="content-card">` holding the `<h2>`) is rewritten in this order. Every existing card is moved verbatim unless a change is named.

- **Heading** `2026 Contest Schedule` → `Contest Schedule`. Intro sentence kept. A year in the heading would be wrong again each season, and the two `<h3>`s already say what the reader needs.
- **`<h3>Upcoming Events</h3>`** first, soonest at the top, preceded by an HTML comment stating the convention for the next editor: `<!-- Upcoming: soonest first. When a contest is flown, move its card to the TOP of Completed Events (most recent first) and swap the registration link for the results link. -->`
  1. **CVRC F3L**, December 5-6, 2026 — unchanged.
  2. **Original Glider F3L**, March 6-7, 2027 — status `Details Coming Soon` → `Registration is Open`, plus `📝 Register on F3XVault` → `https://www.f3xvault.com/?action=event&function=event_view&event_id=4536`. Blurb, location (Maricopa, AZ) and club link unchanged. No thread link: none known.
  3. **F3L International** (new), `June 12-13, 2027` · `📍 Albuquerque, New Mexico` · club link `Albuquerque Soaring Association` → `http://www.soarabq.org/` (the same `http://` link as the 2026 card; that site's HTTPS is broken) · blurb: "The Albuquerque Soaring Association's 2027 F3L International, our premier summer event." · `Status: Details Coming Soon`. No venue named: the 2026 card's Balloon Fiesta Park is not confirmed for 2027.
  4. **3rd Annual F3L Coastal Cooler** (new), `August 28-29, 2027` · `📍 Encinitas, California` · club link `Torrey Pines Gulls` → `https://www.torreypinesgulls.org/` · blurb: "The third annual Coastal Cooler, with challenging flying at a coastal field and dynamic daily conditions." · `Status: Details Coming Soon`.
- **`<h3>Completed Events</h3>`** second, most recent at the top: Coastal Cooler (Aug 29-30, 2026), Nationals (Jul 23-24), International (Jun 13-14), Original Glider (Mar 7-8). The four cards are today's markup with only their order reversed; every results and thread link is carried over byte-for-byte.

New cards copy the markup of the existing OG 2027 card (date, title, location, club link, grey blurb paragraph, status paragraph with `<span style="color: #2b7de9;">`). Date strings use the page's existing `Month D-D, YYYY` form with a plain hyphen.

Left alone on this page: the Registration Information and Stay Updated cards, including the "RCGroups Thread for the 2026 series" line (no 2027 thread exists) and the page's pre-existing unclosed `<div>` in Registration Information (it renders as intended today; closing it would change the layout and is not this step's business).

**Ordering stays manual.** A script that sorts cards by date and moves them on the day was considered and declined: the page has no JavaScript today, the move also needs a human edit (registration link → results link, a blurb in the past tense), and there are about five contests a year. The HTML comment above is the whole mechanism.

## index.html

Insert a new `.content-card` immediately before the "2026 F3L Series Contests" card:

- `<h2>2027 F3L Series Contests</h2>`
- three `.event-card`s in the home page's short form (date, title, location without the pin, club link; no blurb or status): Original Glider F3L · March 6-7, 2027 · Maricopa, AZ · Phoenix Model Glider Club; F3L International · June 12-13, 2027 · Albuquerque, New Mexico · Albuquerque Soaring Association; 3rd Annual F3L Coastal Cooler · August 28-29, 2027 · Encinitas, California · Torrey Pines Gulls.
- the same `View Full Schedule` button as the 2026 card.

The 2026 card is left exactly as it is, button included. Step 1 kept 2027 off the home page because the only list there was titled 2026; a second, year-titled card removes that objection and puts what is coming above what has been flown, matching the schedule page.

## Verification and publish

- `python3 -m unittest discover -s deploy/tests` — 50 tests, tooling untouched, confirms nothing regressed.
- `deploy/preview.sh <port>` and fetch all eight pages for HTTP 200; on `schedule.html` check programmatically that the `event-date` values appear in the order given in the spec's first success criterion, and that the set of `href`s on the page equals the old set plus the one new F3XVault link (event 4536). On `index.html`, the old `href` set is unchanged and three 2027 dates are present.
- `deploy/deploy.py` dry run: expected plan is **2 changed** (`index.html`, `schedule.html`), 29 unchanged, 0 new, 0 remote-only. Record the output in the closing task's notes.
- Publish is John's, at the try gate, and only if he wants it then: `deploy/deploy.py --upload` from the worktree after looking at the preview, or from the clone after the merge. Either way the live check at the end of the dry run says whether the site matches.

## Files

| Path | Status | Change |
|---|---|---|
| `schedule.html` | edit | heading, Upcoming before Completed, completed reversed, two new 2027 cards, OG 2027 registration |
| `index.html` | edit | new 2027 contests card above the 2026 one |

## Implementation tasks

1. **Schedule and home page content** — `schedule.html` and `index.html` per the two sections above; check both in the preview; commit. Size: 2 files, ~15 min.
2. **Closing** — deploy unit tests, preview sweep of all eight pages with the order and link-set checks, deploy dry run (expect exactly 2 changed), output notes, the hand-off for the try gate, commit. No ledger entry is owed: the step settles nothing future work must not reopen. Size: 0 site files, ~10 min.

Checklist names as they should appear on the step card, after this task's item:

1. `[needs-you] Review the design and plan`
2. `Update schedule.html (upcoming events first, completed below newest-first, 2027 International and Coastal Cooler cards, OG 2027 registration link) and index.html (2027 contests card)`
3. `Closing: run deploy tests, preview sweep of every page with schedule order and link checks, deploy dry run (expect 2 changed files), output notes, commit`
4. `[needs-you] Try the new functions yourself`

The project ships no `mcp_server.py`, so the try item keeps its bare name.

## Runner impact

(none — no task touches task-dispatcher, trello-automation or any MCP server; only two site HTML files.)

## Open decisions

- **Home page shape.** The design adds a "2027 F3L Series Contests" card above the unchanged 2026 card (nothing removed; eight contest cards on the home page). The alternative is one "Upcoming Contests" card — CVRC plus the three 2027 contests — with the four flown 2026 contests dropped from the home page and left to the schedule. Say which in the review; it changes only `index.html` in task 1.
- **Coastal Cooler and International wording.** Location for the Coastal Cooler is assumed to be Encinitas with the Torrey Pines Gulls again, and the International card names no venue. Correct either in the review comment.
- **OG 2027 location.** The site says Maricopa, AZ (as it did for 2026); F3XVault lists the PMGC gliderport under Stanfield, AZ. Left as Maricopa unless you say otherwise.
- **Schedule heading.** "Contest Schedule" with no year. "2026–2027 Contest Schedule" is the alternative if you want the years visible.
