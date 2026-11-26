# Output notes — Design the approach and write the implementation plan (YN7kUB8D)

Written 2026-11-26. Step: https://trello.com/c/VfTyxkNl

## What was produced

- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-spec.md` — no material open questions; four assumptions.
- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-design.md` — two files to edit, two implementation tasks, four open "how" decisions for the review.
- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-risks.md`
- `add-og-coastal-cooler-and-asa-2027-to/step-outputs/YN7kUB8D-request.md` — the card as launched.
- `add-og-coastal-cooler-and-asa-2027-to/step-outputs/YN7kUB8D-handoff.md` — for the review gate.

No site file was changed by this task.

## What was measured

- `python3 deploy/deploy.py` (dry run, this worktree): `Totals: 0 new, 0 changed, 31 unchanged, 0 remote-only; 0 B to send` and `Live: matches origin/gh-pages`. The site is live on Pages and equals this branch's starting point.
- F3XVault event list filtered on "F3L": the only 2027 event is 4536, "OG F3L - 2027", 2027-03-06 to 2027-03-07, PMGC gliderport (Stanfield, AZ), CD Edward LaCroix, Phoenix Model Glider Club, registration open, 9 pilots. No event for the 2027 International or Coastal Cooler.
- F3XVault series list filtered on "F3L": no 2027 series (438 is 2026; 475 is the postal).
- No RCGroups thread was looked up for the 2027 contests (the forum is JavaScript-gated from worker machines, per Step 1's notes); the design adds no thread links.

## Things the implementer should know

- `schedule.html` has a pre-existing unclosed `<div class="content-card">` in Registration Information. Leave it; the design says why.
- The card title's "OG" has no date on the card. The existing March 6-7, 2027 card and F3XVault agree, so the OG change is only status + registration link.

## Sources read

- `step-1-schedule-updates-cvrc-dec-5-6/requirements/gqaNXa1D-design.md` (the idiom this step follows)
- `schedule.html`, `index.html`, `results.html`, `README.txt`, `styles.css` (event rules only, by grep)
- `about.html`, `host.html`, `howto.html`, `highstart.html`, `postal.html` (grep for contest names and years only)
- `decisions/F3L-Series-Web-Site-decisions.md`
- `deploy/README.md` (first 120 lines)
- `migrate-www-f3lcontestseries-org-to-github-pages/step-outputs/ffsosn1p-handoff.md` and `TrT2UGML-handoff.md` (first 60–80 lines each, for the hand-off shape and the publish flow)
- `.claude/settings.json`

Deliberately skipped: the Step 0 and Pages-migration specs, designs and risks, and the `select-web-hosting` outputs — they concern the deploy tooling and hosting, which this step uses unchanged (`deploy/README.md` covers the usage). Step 1's spec, risks and output notes — its design carries everything relevant to the page idiom.
