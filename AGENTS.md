# Pyy agent instructions

This repository contains an Excel-integrated portfolio optimizer and historical
research. `src/portfolio_optimizer.py` is the current implementation.
`docs/history/` records experiments, not current operating instructions.

Complete requested changes, validate affected behavior and deliver the scoped
diff. Reuse the user's existing authorization and choose reasonable reversible
implementation defaults. Resolve an ordinary tool/dependency problem directly;
ask only for a missing workbook-specific fact that determines correctness.

Read the actual input/output ranges, header mapping, units, objective and
constraints before changing optimizer behavior. Preserve workbook formulas and
unrelated sheets. Use a task copy for experimental runs and verify which workbook
and rows received output. Missing input or a failed solve is not a valid zero
allocation; distinguish optimal, feasible, infeasible and unknown outcomes.

For instruction-only edits, check paths and diff consistency. For Python changes,
compile the module and run focused tests for the changed calculation/constraint.
Run Excel integration checks only with the required desktop runtime and an
appropriate workbook; if unavailable, complete independent model checks and
state that limit. A solver return alone does not prove workbook writeback or
financial correctness.

Keep reusable code in `src/` and dated experiments in `docs/history/`.
Review and commit/push completed repository changes under the active request,
preserving unrelated user work. Report what changed, relevant validation and
the usable result; do not finish with an offer to implement the requested fix.
