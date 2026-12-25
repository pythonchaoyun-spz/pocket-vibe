# TASK-005 — Xiangqi fix batch (via Pocket Vibe cycle 2)

Goal: Fix xiangqi.html from device feedback. Bump version to 1.1.0.
Context: Repo pythonchaoyun-spz/pocket-vibe. Edit xiangqi.html only, add RESULT-005.md.
Constraints: Zero external requests. Do not touch index.html, tictactoe.html, spec/TASK files. Keep Flip board button.

Your checklist:
1. Palace diagonals drawn only inside palace (3x3), not extending to river. Screenshot evidence.
2. Table mode toggle option: when on, black pieces rotated 180 degrees for face-to-face play, phone flat on table, no passing. Flip board kept.
3. Status bar always shows whose turn (Red/Black to move), including after illegal move. Error message clears on next tap.
4. Checkmate and stalemate detection: announce winner, lock board, restart works. Verbatim self-test output.
5. Tapping a piece shows legal-move dots; capture moves marked differently. Screenshot evidence.
6. Existing rules still pass: horse leg, cannon screen, elephant river/eye, palace, generals facing, own-check rejection. Verbatim output.
7. Zero console errors, zero external requests. NOT_RUN/UNKNOWN honest, no fake PASS.

Delivery: branch + PR to main, do not push main, do not merge.

CHECKLIST ONLY. If a finding is not explicitly listed on your checklist, do not evaluate it. Output one line per distinct finding, max 3 lines: `OUTSIDE_CHECKLIST: <fact/location, ≤ 12 words>` If more, add exactly one line: `OUTSIDE_CHECKLIST_REMAINDER: N` Then stop. No severity, no advice, no suggested fix, no extra sentences.
