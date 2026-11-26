# Output notes — Closing (Xk8u5EuL)

Written 2026-11-26. Step: https://trello.com/c/VfTyxkNl

## What was done

Closing verification for the schedule and home-page change (commit d189e8f). No site file
was changed by this task; the closing commit adds only these notes and the hand-off for
the try gate.

## What was measured

- `python3 -m unittest discover -s deploy/tests` — `Ran 50 tests … OK`. Deploy tooling
  untouched by this step; the run confirms nothing regressed.
- Preview sweep: `deploy/preview.sh 8791`, all eight pages fetched over HTTP, each 200
  (index, schedule, results, postal, about, howto, host, highstart). Programmatic checks
  against the served content, with the `origin/main` versions as baseline:
  - `schedule.html`: the two `<h3>`s are `Upcoming Events` then `Completed Events`, and the
    eight `event-date` values read exactly
    December 5-6, 2026 · March 6-7, 2027 · June 12-13, 2027 · August 28-29, 2027
    (upcoming, soonest first) then
    August 29-30, 2026 · July 23-24, 2026 · June 13-14, 2026 · March 7-8, 2026
    (completed, most recent first) — the spec's first success criterion.
  - `schedule.html`: heading is the year-free `Contest Schedule`; the `href` set equals the
    old set plus exactly one new link, the F3XVault registration for event 4536 (OG 2027),
    appearing once, on the OG 2027 card, whose status is `Registration is Open`.
  - `index.html`: `href` set unchanged vs `origin/main`; all three 2027 dates present
    (March 6-7, June 12-13, August 28-29); the `2027 F3L Series Contests` card sits above
    the untouched `2026 F3L Series Contests` card.
- `python3 deploy/deploy.py` (dry run, local `d189e8f` vs `origin/gh-pages` `b35ad6e`):
  `Totals: 0 new, 2 changed, 29 unchanged, 0 remote-only; 18.9 KB to send` — the two
  changed files are exactly `index.html` and `schedule.html`, as the design expected.
  Live check: `Live: 2 files differ from the local tree: index.html, schedule.html` — the
  live site still carries the pre-step versions, i.e. nothing has been published.

## Notes for the try gate

- The only diffs against `origin/main` are the two site files; `results.html`,
  `postal.html`, `about.html`, `host.html`, `howto.html`, `highstart.html` and
  `styles.css` are untouched (also evidenced by the dry run's 29 unchanged).
- Publishing is the gate's, not the merge's: `deploy/deploy.py --upload` from this worktree
  publishes exactly the plan the dry run above printed, or from the clone after the merge
  if it is held back for a following step. Until then the live site keeps the old schedule.
- The `schedule.html` convention comment (above `Upcoming Events`) is the mechanism for the
  next season: move a flown contest's card to the top of Completed and swap the
  registration link for the results link.

## Sources read

- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-spec.md` (success criteria)
- `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-design.md` (verification and publish section)
- `schedule.html`, `index.html` (current state; baselines via `git show origin/main:`)
- `deploy/README.md` (dry run and publish usage)
