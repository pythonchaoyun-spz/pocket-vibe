# TASK-002: Xiangqi web toy (Pocket Vibe test case)

POCKET VIBE DISPATCH PACK (v1.0.0)
TASK TYPE: Coding

GOAL:
Build a Xiangqi web toy: two players on one phone, single HTML file.

CONTEXT:
Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in xiangqi.html. No computer opponent, no network.

CONSTRAINTS:
Zero external requests. No CDN, no fonts, no analytics. Do not touch index.html, spec-v1.md, TASK-001.md. Repetition and perpetual-check rules excluded.

EVIDENCE CONTRACT (items numbered — no artifact, no PASS):
1. Complete source file, no gaps
2. Visible version string
3. 32 pieces correctly placed, Red moves first
4. Horse leg-block rejected, legal horse move accepted
5. Cannon without screen rejected, with screen captures
6. Elephant cannot cross river, eye-block rejected
7. General/advisor cannot leave palace
8. Generals-facing move rejected
9. Illegal move into own check rejected with message shown
10. Zero console errors on open, airplane mode works

Delivery: add xiangqi.html and RESULT-002.md (evidence per item above, verbatim self-test output, known limitations). Open a PR. Do not push to main. Do not merge.
Acceptance: open xiangqi.html on a phone, play legal moves for both sides, every illegal case above is rejected, zero console errors.

Answers first, then any OUTSIDE_CHECKLIST lines.
CHECKLIST ONLY. If a finding is not explicitly listed on your checklist, do not evaluate it. Output one line per distinct finding, max 3 lines: `OUTSIDE_CHECKLIST: <fact/location, ≤ 12 words>` If more, add exactly one line: `OUTSIDE_CHECKLIST_REMAINDER: N` Then stop. No severity, no advice, no suggested fix, no extra sentences.
