# Playwright for Zed (Unofficial)

Unofficial Zed editor extension providing Playwright snippets and task
templates. Not affiliated with or endorsed by Microsoft or the Playwright
project. Inspired by the open-source VS Code extension
[microsoft/playwright-vscode](https://github.com/microsoft/playwright-vscode)
(Apache-2.0).

## What's included

- **Snippets** (`pwtest`, `pwdescribe`, `pwgoto`, `pwclick`, `pwfill`,
  `pwvisible`, `pwtitle`, `pwurl`) for TypeScript and JavaScript files.
- **Task templates** in `tasks/playwright.tasks.json` — copy them into your
  project's `.zed/tasks.json` to run Playwright from Zed's task runner
  (`task: spawn`).

## Install as a dev extension

1. Open Zed → Extensions page → **Install Dev Extension**, or run
   `zed: install dev extension`.
2. Select this folder (`playwright-zed-extension`).

## Use the tasks

Copy `tasks/playwright.tasks.json` contents into your Playwright project's
`.zed/tasks.json`, then run `task: spawn` and pick e.g.
`playwright: test current file`. Requires `npx` / Node and an installed
`@playwright/test` in that project.

## Limitations

Zed's extension API currently has no Test Explorer or webview panels, so
this extension cannot offer the VS Code extension's test tree, record-at-cursor,
or pick-locator UI. See <https://zed.dev/docs/extensions/developing-extensions>.

## License

MIT for this extension's own files. "Playwright" is a trademark of its
respective owners; this project claims no rights in it.
