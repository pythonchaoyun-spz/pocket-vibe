# RESULT-002 — Xiangqi web toy

Branch: `chatgpt/pocket-vibe-task002-2026-12-25`

## Evidence checklist

1. **PASS (artifact existence only)** — Complete `xiangqi.html` was committed. The file was fetched back from the branch; 8,752 UTF-8 characters. This verifies retrieval and completeness as stored, not runtime behavior.
2. **PASS (source inspection)** — Visible version string is `Version 1.0.0`.
3. **PASS (source inspection)** — Initial-position construction creates 16 pieces per side (32 total), with Red at the bottom and `turn='red'`. Runtime rendering/interaction: **NOT_RUN**.
4. **NOT_RUN** — Horse leg-block rejection and legal horse move acceptance were not executed.
5. **NOT_RUN** — Cannon screen/no-screen cases were not executed.
6. **NOT_RUN** — Elephant river restriction and eye-block cases were not executed.
7. **NOT_RUN** — General/advisor palace-boundary cases were not executed.
8. **NOT_RUN** — Generals-facing move rejection was not executed.
9. **NOT_RUN** — Own-check rejection and visible message were not executed.
10. **NOT_RUN** — No browser console test, physical phone test, or airplane-mode test was run. The source contains no external script, stylesheet, font, or network dependency references by inspection; offline operation is **UNKNOWN** until opened and tested in airplane mode.

## Self-test output (verbatim)

NOT_RUN — No automated or manual self-test was executed in this run. No test output is available.

## Known limitations

- Runtime behavior and all move-rule assertions remain unverified.
- No physical Android/BOOX device validation was performed.
- The application implements ordinary Xiangqi move legality; repetition and perpetual-check rules are excluded as specified.
