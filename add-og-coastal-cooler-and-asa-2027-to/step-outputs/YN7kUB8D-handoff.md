# Hand-off: review the design and plan for the 2027 contests and the schedule reorder

## Goal

Put the three 2027 contests on the website — Original Glider F3L (March 6–7), the Albuquerque Soaring Association's F3L International (June 12–13) and the 3rd Annual F3L Coastal Cooler (August 28–29) — and reorder the schedule page so upcoming events come first and completed ones sit below, most recent first.

## Current status

Spec, design and risks are written and committed on this branch. No site file has changed. The live site matches `main` (a deploy dry run today showed 0 changed files).

## What happened

Read the card, the ledger, Step 1's design and the current pages, and checked F3XVault. Two findings shaped the plan:

- The OG 2027 contest is already on the schedule (March 6–7, "Details Coming Soon"), and F3XVault now has it as event 4536 with registration open. So "add OG" becomes: mark it open and link the registration.
- F3XVault has no event yet for the 2027 International or Coastal Cooler, and no 2027 series. Those two cards say "Details Coming Soon" with no links, and the Results page is left alone.

The design: on `schedule.html`, the heading becomes "Contest Schedule"; Upcoming Events comes first (CVRC Dec 2026, OG, International, Coastal Cooler); Completed Events follows with today's four cards in reverse order (Coastal Cooler, Nationals, International, OG). On `index.html`, a new "2027 F3L Series Contests" card sits above the unchanged 2026 card. Ordering stays a hand edit, with an HTML comment telling the next editor the convention. Nothing stopped this task; it ends here because the next item is your review.

## Files & paths

| Path | What |
|---|---|
| `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-spec.md` | spec — scope, success criteria, assumptions |
| `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-design.md` | design — exact card content, order, verification, the two tasks |
| `add-og-coastal-cooler-and-asa-2027-to/requirements/YN7kUB8D-risks.md` | risks |
| `add-og-coastal-cooler-and-asa-2027-to/step-outputs/YN7kUB8D-output-notes.md` | what was read and measured |
| `add-og-coastal-cooler-and-asa-2027-to/step-outputs/YN7kUB8D-request.md` | the card as this task saw it |
| `schedule.html`, `index.html` | the two pages the plan edits |

## Pending checklist items

Requested from the runner, in this order after the design item:

1. `[needs-you] Review the design and plan` — this hand-off.
2. `Update schedule.html (upcoming events first, completed below newest-first, 2027 International and Coastal Cooler cards, OG 2027 registration link) and index.html (2027 contests card)` — 2 files, ~15 min.
3. `Closing: run deploy tests, preview sweep of every page with schedule order and link checks, deploy dry run (expect 2 changed files), output notes, commit` — ~10 min.
4. `[needs-you] Try the new functions yourself` — look at the preview; publishing with `deploy/deploy.py --upload` is offered there, not assumed.

## Open decisions

From the spec: no open questions. Assumptions taken: "OG" means the March 6–7, 2027 contest already listed; the Coastal Cooler is at Encinitas with the Torrey Pines Gulls again; the International is in Albuquerque with no venue named; completed events are moved by hand.

From the design's `## Open decisions`:

- **Home page shape.** A new "2027 F3L Series Contests" card above the unchanged 2026 card (eight contest cards on the home page). Alternative: one "Upcoming Contests" card (CVRC plus the three 2027 contests) and the four flown 2026 contests dropped from the home page.
- **Coastal Cooler and International wording.** Encinitas / Torrey Pines Gulls assumed for the Coastal Cooler; no venue on the International card.
- **OG 2027 location.** Site says Maricopa, AZ; F3XVault says Stanfield, AZ. Left as Maricopa.
- **Schedule heading.** "Contest Schedule" with no year, or "2026–2027 Contest Schedule".

Risks, in short (full list in the risks doc): a link could be lost while the completed cards are reordered (the closing task compares the link set before and after); a 2027 place could be wrong, since two are assumed; moved blocks could leave a misnested `<div>` (visible in the preview, before anything is published); publishing from the worktree without merging would leave `main` behind the live site; CVRC will sit under Upcoming after December 6 until someone moves it by hand.

## The ask

Read the design (about two pages) and decide whether the workers may build it as written. If you want any of the four open decisions to go the other way, or a venue corrected, say so.

## How to respond

Put feedback as a comment on the task card (https://trello.com/c/YN7kUB8D) before its `🤖 needs you` label is cleared. Clearing that label yourself is what moves the step on to the implementation task; reopening this session does not, and an assistant reading this hand-off never clears a label or checks a Tasks box. No comment means "build it as designed".
