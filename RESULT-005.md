# RESULT-005 — Xiangqi fix batch

Branch: `chatgpt/pocket-vibe-task005-2026-12-25`
Base: `main`
Implementation file: `xiangqi.html` (version 1.1.0)
Test environment: Box Linux, Node v24.21.0, Playwright Chromium headless, injected test instrumentation around the fetched branch HTML. This is not a physical Android/BOOX test.

## 1. Palace diagonals

**PASS (source inspection).** The two diagonal pairs are drawn between palace corners (rows 0–2 and 7–9), columns 3–5. They no longer extend across the river.

**Screenshot evidence:** Playwright captures were generated at `/workspace/pocket-vibe-test/initial.png` and `/workspace/pocket-vibe-test/selected.png` in the Box workspace. They are not committed/attached to this PR; visual screenshot review is therefore **NOT_RUN**.

## 2. Table mode

**PASS (bounded Playwright interaction).** Table mode control toggles `aria-pressed` from false to true; black-piece glyph rendering applies a 180-degree canvas rotation while table mode is enabled. Flip board control remains present and clickable. Physical flat-table/face-to-face validation: **NOT_RUN**.

## 3. Turn status and error clearing

**PASS (source inspection only).** Status updates are prefixed with the current side to move; illegal-move feedback is written after the turn prefix. A subsequent board tap calls `setTurnStatus()` before processing the tap, clearing the prior error. Full browser interaction assertion for the visible illegal-move lifecycle: **NOT_RUN**.

## 4. Checkmate, stalemate, lock, restart

**PARTIAL / NOT_RUN.** The implementation checks whether the next side has any legal move and ends the game with a win announcement, distinguishing checkmate from stalemate. Board input returns immediately when `gameOver` is true, and Restart resets game state. The Playwright run only verified a constructed position with no legal move; it did not execute a complete legal move sequence that triggers and visibly asserts both checkmate and stalemate announcements. Full end-to-end checkmate/stalemate, lock, and restart assertions: **NOT_RUN**.

Verbatim self-test output for the limited endgame probe:
```json
{
  "blackHasMove": false,
  "redHasMove": true
}
```

## 5. Legal-move dots and capture distinction

**PARTIAL.** Source inspection confirms selection draws legal destination dots, and capture destinations use a larger red dot while quiet destinations use a smaller green dot. A screenshot was generated at `/workspace/pocket-vibe-test/selected.png`, but the image was not attached to the PR and the rendered dot/capture distinction was not visually inspected. Screenshot verification: **NOT_RUN**.

## 6. Existing Xiangqi rules

**PARTIAL (bounded logic-harness assertions).** The harness directly exercised pseudo-move generation for horse-leg blocking, cannon capture with one screen, and elephant river restriction. The remaining requested cases (elephant eye, palace boundaries, generals facing, and own-check rejection) were not run in this TASK-005 test harness.

Verbatim self-test output:
```json
{
  "horseBlocked": true,
  "cannonOneScreen": true,
  "elephantRiver": true
}
```

## 7. Console errors and external requests

**PASS (bounded Playwright run).** No console errors and no external requests were observed during the loaded-page interaction/test run.

Verbatim self-test output:
```json
{
  "consoleErrors": [],
  "externalRequests": []
}
```

## Additional initial/runtime observations

Verbatim selected run output:
```json
{
  "initial": {
    "status": "Red to move.",
    "version": "Version 1.1.0"
  },
  "tableModePressed": "true",
  "selectionCellPresent": true
}
```

Limitations: Headless Chromium with reconstructed/instrumented HTML was used; no physical Android/BOOX device test, no screenshot visual review, and no complete end-to-end game-sequence test were performed. The screenshots remain in the Box workspace only and are not PR artifacts.
