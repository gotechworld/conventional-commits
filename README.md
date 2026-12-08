# Conventional Commits Cheat Sheet

A friendly, skimmable guide to writing commit messages that follow [Conventional Commits](https://www.conventionalcommits.org/) and map cleanly to [Semantic Versioning](https://semver.org/).

---

## Table of contents

- [The format](#the-format)
- [How commits map to SemVer](#how-commits-map-to-semver)
- [Quick-reference table](#quick-reference-table)
- [Commit types explained](#commit-types-explained)
- [Breaking changes](#breaking-changes)
- [Scopes](#scopes)
- [Release tooling](#release-tooling)
- [Custom types](#custom-types)
- [Rule of thumb](#rule-of-thumb)

---

## The format

```
type(optional scope)!: short description

[optional body]

[optional footer(s)]
```

- **type**: what kind of change this is (`feat`, `fix`, `docs`, …)
- **scope** *(optional)*: the part of the codebase it touches, e.g. `auth`, `parser`, `deps`
- **`!`** *(optional)*: marks a breaking change
- **description**: a short summary in the imperative mood ("add", not "added")
- **body** *(optional)*: more detail on the what and why
- **footers** *(optional)*: things like `BREAKING CHANGE: …` or `Refs: <sha>`

---

## How commits map to SemVer

The Conventional Commits spec itself only defines **two** types, plus a breaking-change marker. These are the only ones that bump the version:

| Commit | SemVer bump | Version example |
|---|---|---|
| `fix:` | **PATCH** | `1.4.2` → `1.4.3` |
| `feat:` | **MINOR** | `1.4.2` → `1.5.0` |
| `!` after the type, or a `BREAKING CHANGE:` footer | **MAJOR** | `1.4.2` → `2.0.0` |

All other types come from the **Angular convention**, popularized by [`@commitlint/config-conventional`](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional). The spec allows any type, and by default **none of the others bump the version**.

---

## Quick-reference table

| Type | Use it for | SemVer bump | Example |
|---|---|---|---|
| `feat` | A new feature for users | MINOR | `feat(auth): add Google login` |
| `fix` | A bug fix | PATCH | `fix(cart): correct total rounding` |
| `perf` | A speed or memory improvement | none, or PATCH by choice | `perf(api): cache user lookups` |
| `refactor` | Restructured code with no change in behavior | none | `refactor: extract date utils` |
| `style` | Formatting only, such as whitespace or lint fixes (not CSS) | none | `style: apply prettier` |
| `test` | Adding or fixing tests | none | `test(cart): cover empty cart` |
| `docs` | Documentation only | none | `docs: update install steps` |
| `build` | The build system or dependencies | none | `build(deps): bump axios to 1.7` |
| `ci` | CI pipelines and config | none | `ci: add Node 22 to matrix` |
| `chore` | Upkeep that doesn't touch src or tests | none | `chore: update .gitignore` |
| `revert` | Undoing an earlier commit | depends on what's reverted | `revert: feat(auth) add Google login` |
| any type + `!` or a `BREAKING CHANGE:` footer | A change that breaks the public API | **MAJOR** | `feat(api)!: remove v1 endpoints` |

---

## Commit types explained

### Version-bumping types

#### `feat` — new feature → MINOR
Something new that users of your library or app can use.
```
feat(auth): add Google login
```

#### `fix` — bug fix → PATCH
Corrects behavior that was wrong.
```
fix(cart): correct total rounding
```

### Housekeeping types (no bump by default)

#### `build`
Changes to the build system or dependencies: webpack, npm, Gradle, Dockerfile.
```
build(deps): bump axios to 1.7
```

#### `ci`
CI configuration and scripts: GitHub Actions, CircleCI.
```
ci: add Node 22 to matrix
```

#### `chore`
Upkeep that doesn't touch src or tests: `.gitignore`, tooling config, release housekeeping.
```
chore: update .gitignore
```

#### `docs`
Documentation only: README, code comments, the docs site.
```
docs: update install steps
```

#### `style`
Formatting with no change in meaning: whitespace, semicolons, linting fixes.
> ⚠️ This is **not** about CSS. Use `feat` or `fix` for visual changes users will see.
```
style: apply prettier
```

#### `refactor`
Restructures code without fixing a bug or adding a feature.
```
refactor: extract date utils
```

#### `perf`
A refactor that makes things faster or lighter. Some teams treat it as a **PATCH**.
```
perf(api): cache user lookups
```

#### `test`
Adds or fixes tests.
```
test(cart): cover empty cart
```

#### `revert`
Undoes an earlier commit, usually with `Refs: <sha>` in the footer. The bump depends on what's being reverted.
```
revert: feat(auth) add Google login

Refs: 3f2a9c1
```

---

## Breaking changes

**Any** type becomes a **MAJOR** bump when it carries a `!` or a `BREAKING CHANGE:` footer.

Using `!`:
```
refactor!: drop Node 18 support
```

Using a footer:
```
feat(api): remove v1 endpoints

BREAKING CHANGE: the /v1/* routes are gone. Migrate to /v2.
```

You can use both together. The `!` makes it visible in the one-line log, and the footer explains the migration.

---

## Scopes

An optional scope in parentheses narrows down what the commit touches:

```
fix(parser): handle empty input
build(deps): bump lodash to 4.17.21
```

> 💡 Dependabot uses `build(deps)` or `chore(deps)` for dependency updates.

Keep scopes short and consistent across the team (module names, package names or feature areas work well).

---

## Release tooling

Tools that read your commits to decide the next version and write the changelog:

- [semantic-release](https://github.com/semantic-release/semantic-release)
- [release-please](https://github.com/googleapis/release-please)
- [standard-version](https://github.com/conventional-changelog/standard-version)

By default these **leave the non-bump types out of the changelog** (`chore`, `ci`, `style`, …). You can configure them to include more sections or to make `perf` trigger a PATCH.

---

## Custom types

Teams sometimes add their own types, such as:

- `security:`
- `deps:`
- `i18n:`

That's allowed, as long as **your linter and your release tool know about them**. Otherwise commitlint will reject them, or your release tool will ignore them.

---

## Rule of thumb

> **"Would a consumer of my library notice this?"**

- ✅ **Yes** → use `feat`, `fix`, or mark it as breaking.
- 🧹 **No** → pick the housekeeping type that fits best (`refactor`, `docs`, `chore`, `ci`, `build`, `test`, `style`, `perf`).
