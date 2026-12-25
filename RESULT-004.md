# RESULT-004: One-click preset packs

Version string observed in the local file and headless open: `v1.1.0`.
No item below is marked PASS. Anything not executed is NOT_RUN. Automated output that the user has not confirmed is UNKNOWN.

## Evidence

1. **Diff touches index.html only, version v1.1.0 visible — UNKNOWN.**
   Code edit is `index.html` only (title, `#versionBadge`, `#footerVersion`, `APP_VERSION`). This delivery file `RESULT-004.md` is also added, so the PR diff is not index.html alone. Other existing repo files were not edited. `v1.0.0` leftover in `index.html`: false. `v1.1.0` occurrences in `index.html`: 4. Headless open read title `Pocket Vibe — v1.1.0`, badge `v1.1.0`, footer `v1.1.0`.

2. **Each preset tap fills all four fields, verbatim values listed — UNKNOWN.**
   Local Playwright click of each preset reported `fieldsMatch: true` and `templateMatch: true`. Verbatim field values read back from the page:

   Small web game (`#preset-webgame`, template Coding):
   - goal: `Build a tic-tac-toe web toy: two players on one phone, single HTML file.`
   - context: `Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in tictactoe.html. No computer opponent, no network.`
   - constraints: `Zero external requests. Do not touch index.html, spec-v1.md, TASK-001.md, TASK-002.md.`
   - done-checks:
```
Complete source file, no gaps
Visible version string
3x3 board, X moves first, turns alternate
Occupied cell tap rejected
Win line detected and announced, board locks
Draw detected and announced
Restart button resets board
Zero console errors on open, airplane mode works
```

   Xiangqi board (`#preset-xiangqi`, template Coding):
   - goal: `Build a Xiangqi web toy: two players on one phone, single HTML file.`
   - context: `Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in xiangqi.html. No computer opponent, no network.`
   - constraints: `Zero external requests. No CDN, no fonts, no analytics. Do not touch index.html, spec-v1.md, TASK-001.md. Repetition and perpetual-check rules excluded.`
   - done-checks:
```
Complete source file, no gaps
Visible version string
32 pieces correctly placed, Red moves first
Horse leg-block rejected, legal horse move accepted
Cannon without screen rejected, with screen captures
Elephant cannot cross river, eye-block rejected
General/advisor cannot leave palace
Generals-facing move rejected
Illegal move into own check rejected with message shown
Zero console errors on open, airplane mode works
```

   Bug fix (`#preset-bugfix`, template Coding). Goal is a placeholder line. Context is repo + file. Constraints are minimal change, no refactor. Done-checks are the four named checks:
   - goal: `[Edit this goal line]`
   - context: `Repo: owner/repo. File: path/to/file.`
   - constraints: `Minimal change, no refactor.`
   - done-checks:
```
repro before
fix evidence
regression check
version bump
```

   Research question (`#preset-research`, template Research). Done-checks are source, quote, and UNKNOWN:
   - goal: `[Edit this goal line]`
   - context: `Question scope and which sources count.`
   - constraints: `Cite a source and a quote. Unverified points stay UNKNOWN.`
   - done-checks:
```
source
quote
UNKNOWN
```

3. **Fields remain editable after preset load, autosave still works — UNKNOWN.**
   After the bug-fix preset, `#field-goal` `disabled` was false and `readOnly` was false. Filling the goal with `Fix the off-by-one in score update.` left context, constraints, and done-checks unchanged. `saveStatus` stayed an autosave line. `localStorage` key `pv_current_v1` stored the edited goal and the preset context. See `afterEdit` in the verbatim output.

4. **Dispatch pack generated from a preset is well-formed, trailer exact — UNKNOWN.**
   After the edited bug-fix preset, `#dispatch-output` started with `POCKET VIBE DISPATCH PACK (v1.1.0)`, `TASK TYPE: Coding`, the edited goal, the preset context and constraints, and numbered evidence lines. `packHasTrailer` was true (`#dispatch-output` ended with the required trailer). Each preset's `trailerExact` was true and `versionInPack` was true. Research preset task type line was `TASK TYPE: Research`. Clipboard tap on Copy Dispatch Pack: NOT_RUN.

5. **Return checker and follow-up still work after preset load — UNKNOWN.**
   On the Check tab after the edited bug-fix preset, item titles were `1. repro before`, `2. fix evidence`, `3. regression check`, `4. version bump`. Reply field accepted `Sample reply: looked at the diff.` Item 1 set to FAIL, item 2 set to NOT_RUN, item 3 left UNKNOWN, item 4 set with the PASS control. Follow-up text omitted item 4 and kept the other three with the exact trailer (quoted in verbatim output). Save to Recent then showed goal `Fix the off-by-one in score update.` Markdown download included the v1.1.0 dispatch pack, that goal, and the trailer (`markdownHasDispatch`, `markdownHasGoal`, `markdownHasTrailer` true). Setup tab rendered 5 `.step-item` rows. Copy Follow-up Pack clipboard tap: NOT_RUN.

6. **Zero external requests, zero console errors on open — UNKNOWN.**
   Static scan of `index.html`: `external_urls: []`, `external_tags: []`. Headless Chromium `file://` open: `consoleErrors: []`, `pageErrors: []`, `requests: ["file:///tmp/pocket-vibe/index.html"]`. `node --check` on the extracted script exited 0. Airplane mode on a physical device: NOT_RUN.

7. **Phone layout: preset buttons tappable, no horizontal scroll — UNKNOWN.**
   Emulated viewports only (not a physical phone). 390x844: `scrollWidth` 390, `clientWidth` 390, `horizontalOverflow` false; four preset buttons height 46, widths 162, right edges 191 and 361 (inside 390). 320x568: `scrollWidth` 320, `clientWidth` 320, `horizontalOverflow` false; button heights 54, right edges 156 and 291 (inside 320). Physical phone: NOT_RUN.

## Verbatim self-test output

`node --check` on the script extracted from `index.html`:
```text
NODE_CHECK:0
```

Playwright Chromium headless, local `file://`, script `/tmp/pocket-vibe/selftest.mjs`, exit 0. Full JSON:
```json
{
  "static": {
    "external_urls": [],
    "external_tags": [],
    "bytes": 37958,
    "version_count": 4,
    "leftover_v1_0_0": false
  },
  "openSnap": {
    "title": "Pocket Vibe — v1.1.0",
    "badge": "v1.1.0",
    "footer": "v1.1.0",
    "ids": [
      {
        "id": "tpl-coding",
        "present": true
      },
      {
        "id": "tpl-research",
        "present": true
      },
      {
        "id": "field-goal",
        "present": true
      },
      {
        "id": "field-context",
        "present": true
      },
      {
        "id": "field-constraints",
        "present": true
      },
      {
        "id": "field-done",
        "present": true
      },
      {
        "id": "btn-gen-pack",
        "present": true
      },
      {
        "id": "btn-copy-pack",
        "present": true
      },
      {
        "id": "btn-save-recent",
        "present": true
      },
      {
        "id": "btn-new-task",
        "present": true
      },
      {
        "id": "btn-copy-md",
        "present": true
      },
      {
        "id": "btn-download-md",
        "present": true
      },
      {
        "id": "btn-copy-followup",
        "present": true
      },
      {
        "id": "field-reply",
        "present": true
      },
      {
        "id": "tab-setup",
        "present": true
      },
      {
        "id": "setup-steps",
        "present": true
      },
      {
        "id": "preset-webgame",
        "present": true
      },
      {
        "id": "preset-xiangqi",
        "present": true
      },
      {
        "id": "preset-bugfix",
        "present": true
      },
      {
        "id": "preset-research",
        "present": true
      }
    ]
  },
  "presetResults": {
    "webgame": {
      "fieldsMatch": true,
      "goal": "Build a tic-tac-toe web toy: two players on one phone, single HTML file.",
      "context": "Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in tictactoe.html. No computer opponent, no network.",
      "constraints": "Zero external requests. Do not touch index.html, spec-v1.md, TASK-001.md, TASK-002.md.",
      "done": "Complete source file, no gaps\nVisible version string\n3x3 board, X moves first, turns alternate\nOccupied cell tap rejected\nWin line detected and announced, board locks\nDraw detected and announced\nRestart button resets board\nZero console errors on open, airplane mode works",
      "template": "Coding",
      "templateMatch": true,
      "editableFlags": {
        "disabled": false,
        "readOnly": false
      },
      "saveStatus": "Autosaved locally · 8:16:58 AM",
      "storedGoal": "Build a tic-tac-toe web toy: two players on one phone, single HTML file.",
      "storedMatch": true,
      "packStarts": [
        "POCKET VIBE DISPATCH PACK (v1.1.0)",
        "TASK TYPE: Coding",
        "",
        "GOAL:",
        "Build a tic-tac-toe web toy: two players on one phone, single HTML file.",
        "",
        "CONTEXT:",
        "Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in tictactoe.html. No computer opponent, no network.",
        "",
        "CONSTRAINTS:",
        "Zero external requests. Do not touch index.html, spec-v1.md, TASK-001.md, TASK-002.md.",
        ""
      ],
      "trailerExact": true,
      "versionInPack": true,
      "taskTypeLine": "TASK TYPE: Coding"
    },
    "xiangqi": {
      "fieldsMatch": true,
      "goal": "Build a Xiangqi web toy: two players on one phone, single HTML file.",
      "context": "Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in xiangqi.html. No computer opponent, no network.",
      "constraints": "Zero external requests. No CDN, no fonts, no analytics. Do not touch index.html, spec-v1.md, TASK-001.md. Repetition and perpetual-check rules excluded.",
      "done": "Complete source file, no gaps\nVisible version string\n32 pieces correctly placed, Red moves first\nHorse leg-block rejected, legal horse move accepted\nCannon without screen rejected, with screen captures\nElephant cannot cross river, eye-block rejected\nGeneral/advisor cannot leave palace\nGenerals-facing move rejected\nIllegal move into own check rejected with message shown\nZero console errors on open, airplane mode works",
      "template": "Coding",
      "templateMatch": true,
      "editableFlags": {
        "disabled": false,
        "readOnly": false
      },
      "saveStatus": "Autosaved locally · 8:16:58 AM",
      "storedGoal": "Build a Xiangqi web toy: two players on one phone, single HTML file.",
      "storedMatch": true,
      "packStarts": [
        "POCKET VIBE DISPATCH PACK (v1.1.0)",
        "TASK TYPE: Coding",
        "",
        "GOAL:",
        "Build a Xiangqi web toy: two players on one phone, single HTML file.",
        "",
        "CONTEXT:",
        "Repo: pythonchaoyun-spz/pocket-vibe. Deliverable goes in xiangqi.html. No computer opponent, no network.",
        "",
        "CONSTRAINTS:",
        "Zero external requests. No CDN, no fonts, no analytics. Do not touch index.html, spec-v1.md, TASK-001.md. Repetition and perpetual-check rules excluded.",
        ""
      ],
      "trailerExact": true,
      "versionInPack": true,
      "taskTypeLine": "TASK TYPE: Coding"
    },
    "bugfix": {
      "fieldsMatch": true,
      "goal": "[Edit this goal line]",
      "context": "Repo: owner/repo. File: path/to/file.",
      "constraints": "Minimal change, no refactor.",
      "done": "repro before\nfix evidence\nregression check\nversion bump",
      "template": "Coding",
      "templateMatch": true,
      "editableFlags": {
        "disabled": false,
        "readOnly": false
      },
      "saveStatus": "Autosaved locally · 8:16:58 AM",
      "storedGoal": "[Edit this goal line]",
      "storedMatch": true,
      "packStarts": [
        "POCKET VIBE DISPATCH PACK (v1.1.0)",
        "TASK TYPE: Coding",
        "",
        "GOAL:",
        "[Edit this goal line]",
        "",
        "CONTEXT:",
        "Repo: owner/repo. File: path/to/file.",
        "",
        "CONSTRAINTS:",
        "Minimal change, no refactor.",
        ""
      ],
      "trailerExact": true,
      "versionInPack": true,
      "taskTypeLine": "TASK TYPE: Coding"
    },
    "research": {
      "fieldsMatch": true,
      "goal": "[Edit this goal line]",
      "context": "Question scope and which sources count.",
      "constraints": "Cite a source and a quote. Unverified points stay UNKNOWN.",
      "done": "source\nquote\nUNKNOWN",
      "template": "Research",
      "templateMatch": true,
      "editableFlags": {
        "disabled": false,
        "readOnly": false
      },
      "saveStatus": "Autosaved locally · 8:16:58 AM",
      "storedGoal": "[Edit this goal line]",
      "storedMatch": true,
      "packStarts": [
        "POCKET VIBE DISPATCH PACK (v1.1.0)",
        "TASK TYPE: Research",
        "",
        "GOAL:",
        "[Edit this goal line]",
        "",
        "CONTEXT:",
        "Question scope and which sources count.",
        "",
        "CONSTRAINTS:",
        "Cite a source and a quote. Unverified points stay UNKNOWN.",
        ""
      ],
      "trailerExact": true,
      "versionInPack": true,
      "taskTypeLine": "TASK TYPE: Research"
    }
  },
  "afterEdit": {
    "goal": "Fix the off-by-one in score update.",
    "context": "Repo: owner/repo. File: path/to/file.",
    "constraints": "Minimal change, no refactor.",
    "done": "repro before\nfix evidence\nregression check\nversion bump",
    "saveStatus": "Autosaved locally · 8:16:58 AM",
    "storedGoal": "Fix the off-by-one in score update.",
    "storedContext": "Repo: owner/repo. File: path/to/file."
  },
  "packHasTrailer": true,
  "packHead": [
    "POCKET VIBE DISPATCH PACK (v1.1.0)",
    "TASK TYPE: Coding",
    "",
    "GOAL:",
    "Fix the off-by-one in score update.",
    "",
    "CONTEXT:",
    "Repo: owner/repo. File: path/to/file.",
    "",
    "CONSTRAINTS:",
    "Minimal change, no refactor.",
    "",
    "EVIDENCE CONTRACT (items numbered — no artifact, no PASS):",
    "1. repro before",
    "2. fix evidence",
    "3. regression check"
  ],
  "checkSnap": {
    "titles": [
      "1. repro before",
      "2. fix evidence",
      "3. regression check",
      "4. version bump"
    ],
    "followup": "POCKET VIBE EVIDENCE-ONLY FOLLOW-UP (v1.1.0)\nTASK TYPE: Coding\nGOAL: Fix the off-by-one in score update.\n\nResolve ONLY the items below. Provide direct evidence/artifact for each:\n\n1. [FAIL] repro before\n2. [NOT_RUN] fix evidence\n3. [UNKNOWN] regression check\n\nCHECKLIST ONLY. If a finding is not explicitly listed on your checklist, do not evaluate it. Output one line per distinct finding, max 3 lines: `OUTSIDE_CHECKLIST: <fact/location, ≤ 12 words>` If more, add exactly one line: `OUTSIDE_CHECKLIST_REMAINDER: N` Then stop. No severity, no advice, no suggested fix, no extra sentences.",
    "reply": "Sample reply: looked at the diff."
  },
  "recentSnap": {
    "goals": [
      "Fix the off-by-one in score update."
    ],
    "mdButtons": {
      "copy": true,
      "download": true
    }
  },
  "markdownHasDispatch": true,
  "markdownHasGoal": true,
  "markdownHasTrailer": true,
  "setupCount": 5,
  "layouts": [
    {
      "size": {
        "width": 390,
        "height": 844
      },
      "metrics": {
        "clientWidth": 390,
        "scrollWidth": 390,
        "innerWidth": 390,
        "buttons": [
          {
            "id": "preset-webgame",
            "text": "Small web game",
            "width": 162,
            "height": 46,
            "left": 29,
            "right": 191,
            "top": 252.77
          },
          {
            "id": "preset-xiangqi",
            "text": "Xiangqi board",
            "width": 162,
            "height": 46,
            "left": 199,
            "right": 361,
            "top": 252.77
          },
          {
            "id": "preset-bugfix",
            "text": "Bug fix",
            "width": 162,
            "height": 46,
            "left": 29,
            "right": 191,
            "top": 306.77
          },
          {
            "id": "preset-research",
            "text": "Research question",
            "width": 162,
            "height": 46,
            "left": 199,
            "right": 361,
            "top": 306.77
          }
        ]
      },
      "horizontalOverflow": false
    },
    {
      "size": {
        "width": 320,
        "height": 568
      },
      "metrics": {
        "clientWidth": 320,
        "scrollWidth": 320,
        "innerWidth": 320,
        "buttons": [
          {
            "id": "preset-webgame",
            "text": "Small web game",
            "width": 127,
            "height": 54,
            "left": 29,
            "right": 156,
            "top": 273.16
          },
          {
            "id": "preset-xiangqi",
            "text": "Xiangqi board",
            "width": 127,
            "height": 54,
            "left": 164,
            "right": 291,
            "top": 273.16
          },
          {
            "id": "preset-bugfix",
            "text": "Bug fix",
            "width": 127,
            "height": 54,
            "left": 29,
            "right": 156,
            "top": 335.16
          },
          {
            "id": "preset-research",
            "text": "Research question",
            "width": 127,
            "height": 54,
            "left": 164,
            "right": 291,
            "top": 335.16
          }
        ]
      },
      "horizontalOverflow": false
    }
  ],
  "consoleErrors": [],
  "pageErrors": [],
  "requests": [
    "file:///tmp/pocket-vibe/index.html"
  ]
}
```

## Limitations

- Headless Chromium, not a physical phone. Airplane mode: NOT_RUN. Physical-phone layout: NOT_RUN.
- Copy Dispatch Pack and Copy Follow-up Pack clipboard calls: NOT_RUN. Pack and follow-up text were read from the page.
- Bug-fix and research goals use the placeholder `[Edit this goal line]` because TASK-004 named a goal placeholder rather than a full sentence. Context, constraints, and done-checks for those two presets are the strings listed above.
- `RESULT-004.md` is included because delivery requires it. The code change file is `index.html` only.
- No item is marked PASS.
