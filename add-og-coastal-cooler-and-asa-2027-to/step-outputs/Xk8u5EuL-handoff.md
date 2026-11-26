# Hand-off: try the new 2027 schedule and home page, and publish if you're happy with it

## Goal

A visitor to www.f3lcontestseries.org sees the 2027 season taking shape: the schedule page
leads with upcoming contests (soonest first) and lists the flown ones below (newest first),
carrying the Albuquerque Soaring Association's F3L International (June 12-13, 2027) and the
3rd Annual F3L Coastal Cooler (August 28-29, 2027), with the Original Glider F3L 2027
(March 6-7) now showing open registration; the home page gains a 2027 contests card above
the 2026 one.

## Current status

Implementation and closing verification are done on branch
`step/VfTyxkNl-add-og-coastal-cooler-and-asa-2027-to` (site change d189e8f; closing commit
adds the notes and this hand-off). All closing checks pass: 50/50 deploy tests, preview
sweep of all eight pages green (schedule order exactly per the spec, schedule link set =
old set + the one new F3XVault registration link, home page links unchanged with all three
2027 dates), and the deploy dry run reports exactly the expected 2 changed files
(`index.html`, `schedule.html`). Nothing has been published: the live site still carries
the old schedule.

## What happened

- Task 3 landed `schedule.html` (heading, Upcoming-then-Completed order, completed cards
  reversed, two new 2027 cards, OG 2027 registration open with the F3XVault event 4536
  link) and `index.html` (new 2027 contests card above the untouched 2026 card).
- This closing task ran `python3 -m unittest discover -s deploy/tests` (50 OK), served the
  checkout with `deploy/preview.sh` and checked every page over HTTP (all 200) plus the
  schedule order, link sets and home-page dates programmatically, and ran
  `deploy/deploy.py` dry run: `Totals: 0 new, 2 changed, 29 unchanged, 0 remote-only;
  18.9 KB to send`, changed = `index.html` and `schedule.html`. Live check says the two
  live files differ from this tree, i.e. the pre-step versions are still up.
- Details and the exact measured values: `add-og-coastal-cooler-and-asa-2027-to/step-outputs/Xk8u5EuL-output-notes.md`.

## Files & paths

- `schedule.html` — the only schedule change (order, two new cards, OG 2027 registration, year-free heading)
- `index.html` — new `2027 F3L Series Contests` card above the unchanged 2026 card
- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-spec.md` — what the step delivers
- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-design.md` — how it was built
- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-risks.md`
- `add-og-coastal-cooler-and-asa-2027-to/step-outputs/Xk8u5EuL-output-notes.md` — measured values for this closing

## Pending checklist items

- `[needs-you] Try the new functions yourself` (this gate)

## Open decisions

(none — the design's four open "how" decisions were settled at the design review and the
implementation follows them: separate year-titled home-page cards, Coastal Cooler at
Encinitas with the Torrey Pines Gulls, OG 2027 in Maricopa AZ, year-free `Contest
Schedule` heading. If any wording is wrong — a venue, a date, a club — that is a comment
for this gate, not a new design question.)

## The ask

Look at the new pages and clear the gate when they're right. Concretely: run
`deploy/preview.sh` from this worktree and open
http://127.0.0.1:8080/schedule.html and http://127.0.0.1:8080/ — check the order
(upcoming soonest-first, completed below newest-first), the two new 2027 cards, the OG
2027 open-registration link, and the home page's 2027 card. Then decide on publishing:
`deploy/deploy.py --upload` from this worktree publishes exactly what the dry run listed
(the two changed files to `gh-pages`; the live check confirms the Pages build a minute or
two later). You may hold it instead — it can be published from the clone after the merge,
or at a following step; nothing on the live site changes until someone runs it.

## How to respond

Feedback goes as a comment on the task card (Closing,
https://trello.com/c/Xk8u5EuL) before its label is cleared, and you clearing the
`🤖 needs you` label yourself is what moves the step. On the step's last checklist item
that marks the whole step done in Trello. An assistant reading this hand-off never clears
a label or checks a Tasks box, and never publishes without your say-so.
