# metalsmith-menu-plus - Development Context

This file gives Claude operational context for working in this plugin. Plugin
behavior is documented in [README.md](README.md) and the architecture
rationale in [docs/THEORY.md](docs/THEORY.md) — don't duplicate them here.

## Project Overview

Builds a hierarchical navigation tree from the HTML files in a Metalsmith
build and writes it to `metalsmith.metadata()[metadataKey]`. It also writes
`urlPath`, `navigation.path` and `navigation.breadcrumbs` onto every HTML
file. It supports permalink-style and file-style URLs, ordering through
frontmatter or the `navIndex` option, exclusion patterns, and a `rootPath`
that limits the menu to one section. `src/processors/` holds the tree
builder and the breadcrumb generator; `src/utils/` holds all URL computation
and the exclusion rules.

The plugin is synchronous and takes `(files, metalsmith)` without a `done`
callback. It only considers `.html` files, so it must run after Markdown
conversion.

ESM-only Metalsmith plugin, published directly from `src/` (no build step),
targeting Node.js 22+. CommonJS consumers on Node 22.12 or newer can still
load it; the plugin arrives as the `default` property. It has no runtime
dependencies.

## MCP Server Integration (CRITICAL)

**IMPORTANT**: This plugin was created with `metalsmith-plugin-mcp-server`.
When working on this plugin, AI assistants (Claude) MUST use the MCP server
tools rather than improvising equivalents.

### Essential MCP Commands

```bash
list-templates                          # See what's available
get-template plugin/CLAUDE.md           # Retrieve exact template content
get-template configs/biome.json
get-template configs/release-it.json
validate .                              # Plugin validation + recommendations
diff-template .                         # Drift check vs current scaffold
configs .                               # Generate config files
show-template release-it                # Reference config templates
update-deps .                           # Dependency update
```

### CRITICAL RULES for AI Assistants

1. **Use MCP server templates verbatim** — never paraphrase or "simplify"
2. **Run `list-templates` before guessing** at template names
3. **When `validate` produces a recommendation, copy it exactly** — including
   the exact command suggested
4. **Ask the user** before modifying `.release-it.json`, `package.json`,
   `biome.json`, or any other `.json` / `.yml` / `.config.js` file
5. **Never set `npm.publish` to `true`** in `.release-it.json` — releases
   here are deliberately manual

## Plugin Development Rules

### Use Metalsmith's native methods

Prefer the methods Metalsmith provides on the instance over external
packages:

```javascript
// ❌                                    // ✅
require('debug')('metalsmith-menu-plus') metalsmith.debug('metalsmith-menu-plus')
require('minimatch')(file, pattern)      metalsmith.match(pattern, file)
process.env.NODE_ENV                     metalsmith.env('NODE_ENV')
path.join(dir, file)                     metalsmith.path(file)
```

### Never mock Metalsmith in tests

Use a real `Metalsmith` instance against a fixture directory. Mocking
`metalsmith()`, `metalsmith.match`, `metalsmith.debug`, `metalsmith.env`,
`metalsmith.path`, or plugin invocation has repeatedly hidden integration
bugs that only surfaced in production. The tests here run
`Metalsmith(fixture(...)).use(plugin).process()` and read the result from
`ms.metadata()`.

### Metalsmith goes in devDependencies, never peerDependencies

The plugin code never imports Metalsmith — it receives the instance as a
parameter. As of December 2026 `package.json` still lists metalsmith under
`peerDependencies` as well; that is a known gap to close with the user's
approval, not a pattern to copy.

### URL computation lives in one place

Every URL the plugin produces comes from `src/utils/paths.js`. A section's
path is `/blog/` with permalinks and `/blog/index.html` without. Any code
that compares a configured path with a navigation item's path has to allow
for both forms; `rootPath` matching broke on exactly this.

## Pre-commit workflow

```bash
npm run lint       # Biome: lint + format with autofix
npm run format     # Format only
npm test           # node:test runner against src/
```

If any step fails, fix the underlying issue and re-run. Don't skip hooks.

## Release commands

```bash
npm run release:patch   # Bug fix (1.2.3 → 1.2.4)
npm run release:minor   # New feature (1.2.3 → 1.3.0)
npm run release:major   # Breaking change (1.2.3 → 2.0.0)
```

Releases use `./scripts/release.sh` (GitHub token via `gh auth token`); npm
publishing is intentionally manual.

## Before releasing: re-read the user-facing docs

Before any `npm run release:*`, read [README.md](README.md) and
[docs/THEORY.md](docs/THEORY.md) end-to-end and fix drift from `src/` — the
options table, the shape of a navigation item, and the examples. If a release
has no user-visible surface, say so rather than inventing drift.

## File organization

```
/
├── src/
│   ├── index.js              # Entry — validate options, build, write metadata
│   ├── processors/           # navigation (tree, sorting), breadcrumbs
│   └── utils/                # paths (all URL computation), exclusions
├── test/
│   ├── index.js              # node:test against src/, real Metalsmith
│   └── fixtures/
├── docs/
│   └── THEORY.md
└── .github/
    ├── workflows/            # test.yml, test-matrix.yml, claude-code.yml
    └── dependabot.yml
```

The test file is `test/index.js`, not `test/index.test.js`, and the `test`
script names it directly. A stale `.c8rc.json` from the c8 era is still in the
repository root and is read by nothing.

## Tooling

- **Biome** for lint + format (single tool, single config: `biome.json`)
- **node:test** + `node:assert` for testing; native coverage
- **Node >= 22** required

## When validation flags something

`validate` returns `failed` (must-fix), `warnings`, and `recommendations`.
Implement recommendations as written. Run `validate .` and copy the suggested
fixes.
