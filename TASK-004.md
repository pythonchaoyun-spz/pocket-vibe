# TASK-004: One-click preset packs (dogfood pain fix)

POCKET VIBE DISPATCH PACK (v1.0.0)
TASK TYPE: Coding

GOAL:
Add one-click preset packs to index.html so a phone user taps once and all fields fill; they only edit the goal line.

CONTEXT:
Repo: pythonchaoyun-spz/pocket-vibe. Edit index.html only. Bump version to v1.1.0.
Presets (tap loads goal/context/constraints/done-checks, all editable after load):
1. Small web game (tic-tac-toe example values)
2. Xiangqi-style board game (TASK-002 values)
3. Bug fix (goal placeholder, context: repo+file, constraints: minimal change, no refactor, done-checks: repro before, fix evidence, regression check, version bump)
4. Research question (Research template, source+quote+UNKNOWN done-checks)

CONSTRAINTS:
Zero external requests. Keep every existing feature working: dispatch pack copy, return checker, follow-up, autosave/recent, Markdown export, Setup guide. Do not touch spec-v1.md, TASK-*.md, tictactoe.html, xiangqi.html if present.

EVIDENCE CONTRACT (items numbered — no artifact, no PASS):
1. Diff touches index.html only, version v1.1.0 visible
2. Each preset tap fills all four fields, verbatim values listed
3. Fields remain editable after preset load, autosave still works
4. Dispatch pack generated from a preset is well-formed, trailer exact
5. Return checker and follow-up still work after preset load
6. Zero external requests, zero console errors on open
7. Phone layout: preset buttons tappable, no horizontal scroll

Delivery: PR with index.html change and RESULT-004.md (evidence per item, verbatim test output, limitations). Do not push to main. Do not merge.

Answers first, then any OUTSIDE_CHECKLIST lines.
CHECKLIST ONLY. If a finding is not explicitly listed on your checklist, do not evaluate it. Output one line per distinct finding, max 3 lines: `OUTSIDE_CHECKLIST: <fact/location, ≤ 12 words>` If more, add exactly one line: `OUTSIDE_CHECKLIST_REMAINDER: N` Then stop. No severity, no advice, no suggested fix, no extra sentences.
