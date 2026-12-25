# TASK-001: Pocket Vibe Web V1

Read spec-v1.md first. Build exactly that scope, nothing more.

Your checklist:
1. Deliverable: one self-contained index.html at repo root. Zero external requests (no CDN, no fonts, no analytics). Works offline after load, phone-first layout.
2. Template picker: Coding / Research. Fill-in fields: goal, context, constraints, done-checks.
3. Generate one clean dispatch pack with one-tap copy. Evidence contract attached inside the pack, items numbered. Include this trailer verbatim in every generated pack:
CHECKLIST ONLY. If a finding is not explicitly listed on your checklist, do not evaluate it. Output one line per distinct finding, max 3 lines: `OUTSIDE_CHECKLIST: <fact/location, ≤ 12 words>` If more, add exactly one line: `OUTSIDE_CHECKLIST_REMAINDER: N` Then stop. No severity, no advice, no suggested fix, no extra sentences.
4. Return checker: paste AI reply, tick PASS/FAIL/NOT_RUN/UNKNOWN per evidence item. Default UNKNOWN. PASS means user saw evidence.
5. Evidence-only follow-up pack generator: only FAIL/NOT_RUN/UNKNOWN items, one-tap copy.
6. Autosave current task + short recent list in localStorage. Markdown export (copy/download).
7. Onboarding guide section inside the app: step-by-step first-setup guidance (create GitHub repo, authorise access, paste trigger), phone-friendly, batched one-time steps.
8. Visible version string in the UI.
9. RESULT.md with evidence: file list, how each checklist item was verified, verbatim self-test output if any, known limitations. No artifact, no PASS.

Do not touch: spec-v1.md, TASK-001.md, README.md.
Do not build: accounts, backend, API keys, direct AI calls, AI auto-judging, quota tracking, multi-agent room, custom templates, history search/folders/tags, ads, paywall.
Acceptance: open index.html on a phone browser, complete one Coding dispatch end-to-end (fill, copy pack, paste a sample reply, tick states, copy follow-up) with zero console errors and zero network requests after load.
Open a PR. Do not push to main. Do not merge.

Answers first, then any OUTSIDE_CHECKLIST lines.
CHECKLIST ONLY. If a finding is not explicitly listed on your checklist, do not evaluate it. Output one line per distinct finding, max 3 lines: `OUTSIDE_CHECKLIST: <fact/location, ≤ 12 words>` If more, add exactly one line: `OUTSIDE_CHECKLIST_REMAINDER: N` Then stop. No severity, no advice, no suggested fix, no extra sentences.
