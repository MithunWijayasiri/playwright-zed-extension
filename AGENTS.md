# AGENTS.md

Snippets-only Zed extension for Playwright. No build, tests, lint, or CI — don't invent a build step.

## Gotchas

- Extension ID `playwright-snippets` — `snippets` segment required by Zed registry for snippets-only extensions. Don't drop it.
- `tasks/playwright.tasks.json` is a template only: extension doesn't load it; users copy it into their project's `.zed/tasks.json`.
- `snippets/typescript.json` and `snippets/javascript.json` are byte-identical on purpose (Zed matches snippet files by language name). Edit both identically.
- Tasks use `$ZED_FILENAME`, never `$ZED_RELATIVE_FILE`: Windows relative path has backslashes, Playwright treats positional args as regexes → `Error: No tests found`. Tradeoff: same-basename specs in other folders also run.
- Debug a task's file arg without launching browsers: `npx playwright test <arg> --list` in target project.
- Keep README's non-affiliation/trademark disclaimer and Apache-2.0 attribution to `microsoft/playwright-vscode`.

## Verify

- Parse check (only automated check):

  ```powershell
  python -c "import json,tomllib,pathlib; [json.loads(p.read_text()) for p in pathlib.Path('.').rglob('*.json')]; tomllib.loads(pathlib.Path('extension.toml').read_text()); print('OK')"
  ```

- Dev install: Zed → Extensions → Install Dev Extension → select repo root (folder with `extension.toml`).
- Installed copy under `%LOCALAPPDATA%\Zed\extensions\installed\<id>` is a snapshot → reinstall dev extension after edits.

## Git

- No direct commits to `main`; work on `feat/*` branches via PR. Conventional Commits.
