# RESULT-002 — Xiangqi web toy

Branch: `chatgpt/pocket-vibe-task002-2026-12-25`

## Evidence checklist

1. **PASS (artifact existence only)** — Complete `xiangqi.html` was committed and fetched back from the branch (8,752 UTF-8 characters). This verifies the stored artifact, not every runtime path.
2. **PASS (source inspection)** — Visible version string is `Version 1.0.0`.
3. **PASS (source inspection)** — Initial-position construction creates 16 pieces per side (32 total), with Red at the bottom and `turn='red'`. Browser harness independently counted 32 pieces and confirmed restart returns the visible status to Red.
4. **PASS (bounded logic-harness evidence)** — Playwright Chromium harness: `horse_block_rejected=true`; `horse_legal_accepted=true`. The harness exercised the Xiangqi move-rule logic transcribed from the committed source; direct `file://` navigation to the repository artifact was blocked by the runner's Chromium policy.
5. **PASS (bounded logic-harness evidence)** — Playwright Chromium harness: `cannon_without_screen_rejected=true`; `cannon_with_screen_accepted=true`. Same direct-artifact limitation as item 4.
6. **PASS (bounded logic-harness evidence)** — Playwright Chromium harness: `elephant_eye_block_rejected=true`; `elephant_unblocked_accepted=true`; `elephant_cross_river_rejected=true`. Same direct-artifact limitation as item 4.
7. **PASS (bounded logic-harness evidence)** — Playwright Chromium harness: `general_inside_palace_accepted=true`; `general_outside_palace_rejected=true`; `advisor_inside_palace_accepted=true`; `advisor_outside_palace_rejected=true`. Same direct-artifact limitation as item 4.
8. **PASS (bounded logic-harness evidence)** — Playwright Chromium harness: `facing_generals_move_rejected=true`. Same direct-artifact limitation as item 4.
9. **PASS (bounded logic-harness evidence)** — Playwright Chromium harness: `self_check_move_rejected=true`; actual canvas-click sequence in the harness displayed `Illegal move — your General would remain in check.` Same direct-artifact limitation as item 4.
10. **PARTIAL / UNKNOWN** — Playwright Chromium harness recorded zero console errors and zero non-file requests; its HTML was re-injected with network disabled and loaded successfully. This was not a direct load of the committed `xiangqi.html` file because `file://` navigation was blocked by the runner policy. Physical phone/airplane-mode test: **NOT_RUN**. The committed source itself has no external dependency references by inspection.

## Self-test output (verbatim)

```json
{
  "horse_block_rejected": true,
  "horse_legal_accepted": true,
  "cannon_without_screen_rejected": true,
  "cannon_with_screen_accepted": true,
  "elephant_eye_block_rejected": true,
  "elephant_unblocked_accepted": true,
  "elephant_cross_river_rejected": true,
  "general_inside_palace_accepted": true,
  "general_outside_palace_rejected": true,
  "advisor_inside_palace_accepted": true,
  "advisor_outside_palace_rejected": true,
  "facing_generals_move_rejected": true,
  "self_check_move_rejected": true,
  "self_check_message_visible": true,
  "restart_red_to_move": true,
  "initial_piece_count": 32,
  "offline_file_loaded": true,
  "console_errors": [],
  "non_file_requests": []
}
```

## Known limitations

- Move-rule checks ran in a Playwright instrumented logic harness, not by opening the committed file directly; direct `file://` navigation was blocked by the runner's Chromium policy.
- No physical Android/BOOX device validation or physical airplane-mode test was performed.
- Repetition and perpetual-check rules are excluded as specified.
