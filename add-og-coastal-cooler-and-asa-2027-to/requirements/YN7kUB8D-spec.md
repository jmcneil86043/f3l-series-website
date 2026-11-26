# Spec — Add OG, coastal cooler, and ASA 2027 to website

Step: https://trello.com/c/VfTyxkNl   Written: 2026-11-26 by task YN7kUB8D
Derived from: the step card description (`add-og-coastal-cooler-and-asa-2027-to/step-outputs/YN7kUB8D-request.md`), `decisions/F3L-Series-Web-Site-decisions.md`, `step-1-schedule-updates-cvrc-dec-5-6/requirements/gqaNXa1D-design.md`, the live pages `schedule.html` and `index.html`, F3XVault event 4536

## What this step delivers
A visitor to www.f3lcontestseries.org sees the 2027 season taking shape: the Original Glider F3L (March 6–7), the Albuquerque Soaring Association's F3L International (June 12–13) and the 3rd Annual F3L Coastal Cooler (August 28–29) are listed wherever the site lists contests, and the schedule page leads with what is still to come, with finished contests below it, newest first.

## In scope
- The three 2027 contests on the schedule page and on the home page's contest list.
- The OG 2027 entry, already on the schedule, brought up to date: its registration is open.
- Schedule page order: upcoming events first (soonest first), completed events below (most recent first).
- The schedule page's heading and intro, which today say "2026" only.

## Out of scope
- A 2027 tab on the Results page — no 2027 series exists on F3XVault yet.
- Contest threads, registration links, venues or entry details for the International and the Coastal Cooler — none are published yet.
- Moving CVRC (Dec 5–6, 2026) to completed; it has not been flown.
- The Postal page, navigation, styling, the deploy tooling, and the footer's copyright year.
- Publishing: offered to John at the end, not assumed.

## Success criteria
- The schedule page shows, top to bottom: Upcoming — CVRC Dec 2026, OG Mar 2027, International Jun 2027, Coastal Cooler Aug 2027; then Completed — Coastal Cooler, Nationals, International, OG (all 2026), in that order.
- The 2027 International reads June 12–13, 2027 with the Albuquerque Soaring Association; the Coastal Cooler reads "3rd Annual", August 28–29, 2027.
- The OG 2027 entry says registration is open and links to its F3XVault page.
- The home page lists the three 2027 contests.
- Every existing results, thread and registration link still works; nothing else on the site changed.

## Constraints from the ledger
- "**2026-10-15 · www.f3lcontestseries.org moves to GitHub Pages from this repo … published from a `gh-pages` branch built by `is_deploy_path()`, never from the root of `main`**" — `decisions/F3L-Series-Web-Site-decisions.md` § Repo and runtime. Publishing is `deploy/deploy.py --upload`, not the merge.

## Assumptions
- **"OG" in the card title means the 2027 Original Glider F3L, March 6–7.** The card gives it no date; the site already lists March 6–7, 2027 and F3XVault event 4536 agrees. Not material: the card exists already, it only gains a registration link.
- **The 2027 Coastal Cooler is again at Encinitas with the Torrey Pines Gulls**, and the International is again in Albuquerque, with no venue named. Not material: one line of text each, corrected in review.
- **"Completed" is decided by hand, as today.** CVRC moves when someone next edits the page. Not material: the site has no build step and five such moves a year.
- **The home page keeps its 2026 list and gains a 2027 one.** Not material to the "what" — both lists are wanted somewhere; how they sit on the page is in the design's open decisions.

## Open questions (what)
(none)
