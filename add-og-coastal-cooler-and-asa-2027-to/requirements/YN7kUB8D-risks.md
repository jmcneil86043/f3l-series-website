# Risks — Add OG, coastal cooler, and ASA 2027 to website

Step: https://trello.com/c/VfTyxkNl   Written: 2026-11-26 by task YN7kUB8D
Design: `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-design.md`

## What breaks while this change is in flight
(none)

## What could go wrong with this change
- **A results, thread or registration link is lost or mangled while the completed cards are reordered** · likelihood low · impact medium · noticed by: the closing task's link-set comparison (old `href`s plus exactly one new) failing, or a pilot reporting a dead link · mitigation/rollback: restore the card from `git show main:schedule.html`; if already published, `git revert` and `deploy/deploy.py --upload`.
- **A 2027 date or place is wrong on the live site (Coastal Cooler venue is assumed, International venue is unstated)** · likelihood low · impact medium · noticed by: John at the review or try gate, or the host club · mitigation/rollback: one-line edit to the card and a new `--upload`; the review hand-off calls the assumptions out.
- **Unclosed or misnested `<div>` after moving card blocks breaks the schedule page layout** · likelihood low · impact low · noticed by: the preview at the try gate showing cards nested or the photo inside a card · mitigation/rollback: fix the markup before publishing; nothing is live until `--upload`.
- **The site is published from the worktree and the branch is then not merged, so `main` and the live site disagree** · likelihood low · impact low · noticed by: the next dry run from `main` showing `schedule.html` and `index.html` as changed · mitigation/rollback: merge the step branch and push; a dry run from `main` then reads "Nothing to do".
- **CVRC stays under Upcoming after December 6 because the move is manual** · likelihood medium · impact low · noticed by: a reader after the contest · mitigation/rollback: follow the HTML comment at the top of Upcoming Events — move the card to the top of Completed and swap in the results link.
