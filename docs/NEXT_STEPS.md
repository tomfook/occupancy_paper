# Seat Occupancy Optimization - Next Steps

Short list of open and deferred items. The research roadmap itself lives in [notes/NEXT_STEPS.md](../notes/NEXT_STEPS.md); do not duplicate it here.

## Open items

- Continue Part 0 of `notes/NEXT_STEPS.md`: fill the general four-parameter Expected Occupancy section (rest of Step 0.1), fix the state order (Step 0.3), add the automatic verification chunk (Step 0.4). Step 0.2 is done. (2026-12-13)
- Before designing Part A (optimal pre-sorting with $p_1>0$ and general $n$), check the literature: search "bin packing with discrete item sizes", "Next-Fit" and "Harmonic", and write the result in `PROJECT_SUMMARY.md` § Notes, where the correspondence is still marked as unconfirmed. Reason: the former Part 2 was settled by a short lower-bound argument of the bin-packing type, so the remaining question may also be known. Moved ahead of Part C in `notes/NEXT_STEPS.md`. (2026-12-13)
- Install `DiagrammeR`, render `occupancy.Rmd` in full, and change the edge label of Fig.1 from $x_i$ to $x_{i+1}$ to match the text. (2026-12-13)
- Slim down `CLAUDE.md` (over 400 lines; guideline is 200): move the detailed notation, structure and writing-style sections to a file under `docs/` and leave references. (2026-12-13)
- Report to the kaizen-cli repository: `kaizen-update-docs` Step 3 does not say whether the files of a separately selected item join the commit scope. What happened: `.gitignore`, chosen with "yes + item", was edited and left uncommitted, and a second instruction was needed. Not fixed by writing to knowledge/ (it is the wording of the procedure). Check first: a "commit if selected" column in the item table versus one sentence in the approval-scope rules. (2026-12-13)
- Report to the kaizen-cli repository: the `kaizen-committing-project` checklist cannot be used in a working tree with mode-only differences. What happened: `git status --short` listed 8 unchanged files as `M`, so neither "changes I do not recognize" nor "left after the commit" could be judged. The facts are in knowledge/ now; the procedure still has the gap. Check first: whether the conditional-checks table or `COMMIT_CASES.md` already has a section with this role. (2026-12-13)
- Report to the kaizen-cli repository: `kaizen-update-docs` Step 7 does not cover a skill already invoked in the same session. What happened: on the second run the commit skill was not invoked again and its text in context was followed. The condition in the procedure is too broad. Check first: whether "open `SKILL.md` with Read if already invoked" overlaps the second-run rule at the top of the command. (2026-12-13)
- Report to the kaizen-cli repository: `kaizen-init-project` does not say what to do when the answer language differs from the registry language. What happened: the approved Japanese Purpose was translated to English before writing. Check first: translate and confirm, or write the answer as given. (2026-12-13)

## Deferred

(None)
