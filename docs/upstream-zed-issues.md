# Upstream Zed issues

VS Code Playwright features blocked on Zed extension API primitives. Concerns reported 2026-12-21 as comments, not new issues — existing threads already cover each primitive. Account: `MithunWijayasiri`.

## Issues

| Issue | API gap | Playwright need | Comment |
| --- | --- | --- | --- |
| [#18043 Command palette/projects/text buffer extension API](https://github.com/zed-industries/zed/issues/18043) | No registered palette command; no read of active buffer/cursor/selection; no buffer edits; no long-lived external process tied to command lifecycle | **Record at cursor**: cursor inside test → command → interact in Codegen browser → generated actions inserted at cursor, streaming as recorded | [Comment](https://github.com/zed-industries/zed/issues/18043#issuecomment-7905726843) |
| [#5242 Test runner integration](https://github.com/zed-industries/zed/issues/5242) | No test provider API: discovery, tree, gutter run, run profiles, per-test results | Port VS Code Test Explorer: file → describe → test tree, run single/group, selectable browser project, pass/fail + duration linked to output. Discovery data exists via `playwright test --list` | [Comment](https://github.com/zed-industries/zed/issues/5242#issuecomment-7905835067) |
| [#21208 Webview via Extensions](https://github.com/zed-industries/zed/issues/21208) | No webview/custom panel for extensions; no two-way UI ↔ extension messaging; cannot host UI served by local external process | Playwright sidebar (project checkboxes, show-browser/trace toggles, Record/Pick locator actions), pick-locator result returned to extension, embedded Inspector/Trace Viewer | [Comment](https://github.com/zed-industries/zed/issues/21208#issuecomment-7905835808) |

## Current state

- Status at report date: all three open.
- Extension ships snippets + tasks only; tests and Codegen run as external `task: spawn` terminal processes.
- No in-editor Test Explorer, sidebar, or record-at-cursor until primitives land.
- Re-check issue state before planning dependent features. Add updates as comments on existing threads — do not file duplicates.
