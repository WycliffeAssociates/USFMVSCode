# Change Log
Change log for USFMVSCode

## [0.5.1]
- Diagnostics for invalid markers now report their source as `usfm`
  instead of `ex`.
- Linting moved to `eslint:recommended` + `@typescript-eslint/recommended`
  with zero warnings allowed; `npm test` now lints and builds before testing.
- Dependency updates: bumped serialize-javascript, fast-uri, cross-spawn,
  minimatch, @typescript-eslint, mocha, terser-webpack-plugin, js-yaml, and
  brace-expansion.

## [0.5.0]
- Fixed soft word wrap splitting nested character markers such as `\+add`
  across lines (a lone `\` at the end of one line and `+add` starting the next).
  USFM files now default `editor.wordWrapBreakBeforeCharacters` to VS Code's
  list minus `+` and `＋`. Added integration tests covering the wrap behaviour.

## [0.4.3]
- Dependency updates: bumped fast-uri and browserslist.
- Packaging: excluded `.claude/`, `.github/`, and other development-only files
  from the published extension.

## [0.4.2]
- Fixed the document outline and go-to-reference missing `\c` and `\v` markers
  that share a line with another marker (e.g. `\c 1 \v 1 ...` or a whole
  chapter on one line). Both features now scan every marker on a line, and
  go-to-reference puts the cursor on the marker itself rather than column 0.

## [0.4.1]
- Dependency updates: bumped fast-uri, brace-expansion, and js-yaml.

## [0.4.0]
- Added an automated test suite: unit tests for marker validation, the document
  outline, and reference navigation, plus VS Code integration smoke tests.
  Extracted the core logic into standalone modules to make it testable.
- Migrated linting from tslint to eslint.

## [0.0.1]
- Initial release

## [0.1.0]
- Added syntax checking

## [0.1.1]
- Added more markers to syntax checking

## [0.1.2]
- Added more markers to syntax checking