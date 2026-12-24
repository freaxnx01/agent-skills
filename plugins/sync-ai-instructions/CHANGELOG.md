# Changelog

All notable changes to `sync-ai-instructions` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] — 2026-12-22

### Added

- **Path-scoped rules fan-out (Step 4b).** Sections that only matter for some files are
  authored once in `ai-instructions` under `.ai/rules/base/` and `.ai/rules/<stack>/`, and
  sync now installs them per agent:
  - `.claude/rules/<name>.md` with `paths:` frontmatter — Claude Code loads a rule only
    when it works with a matching file.
  - `.github/instructions/<name>.instructions.md` with `applyTo:` — the Copilot equivalent.
  - `opencode.json` — the entry `.claude/rules/*.md` is merged into `instructions`
    (the file is created when absent; other keys and entries are never reordered or
    dropped). opencode has no path scoping, so it loads the rules always — no token win,
    but no silent loss either.
  - `SKILL.md` — OpenClaw has no rules mechanism, so every installed rule body is appended
    under `## Path-scoped rules`, regenerated whole on each run.

  Only `base/` plus the chosen stack's folder is installed; a 404 on either folder means
  "no rules there", not an error. Generated files carry a marker comment and are cleaned up
  when their rule disappears upstream — files without the marker are the repo's own and are
  never touched, not even when one shares a generated rule's name: that rule is skipped
  and reported. The marker only counts as the first line after the frontmatter. A
  `jq`-unparseable (JSONC) `opencode.json`, or a repo with only `opencode.jsonc`, stops
  the run instead of being overwritten or duplicated.

  Design: [path-scoped rules](https://github.com/freaxnx01/agent-workflow/blob/main/docs/superpowers/specs/2026-10-23-path-scoped-rules-design.md).

## [0.3.0] — 2026-06-21

### Added

- **Seed shared config templates (Step 6).** Sync now also pulls config templates from `ai-instructions` into the target project:
  - **Polyglot pre-commit gate** (all repos): `templates/pre-commit/.pre-commit-config.yaml`, `.yamllint`, `.markdownlint-cli2.yaml` → repo root, so every repo runs the same `pre-commit` gate (actionlint, yamllint, shellcheck, ruff, markdownlint, hadolint, typos, gitleaks, hygiene) locally and in CI. Standard: `.ai/references/base/polyglot-lint.md`.
  - **.NET quality gates** (`dotnet-*` stacks): `templates/dotnet/Directory.Build.props`, `.editorconfig`, `CodeMetricsConfig.txt`, `stryker-config.json`, and `quality.yml` → repo root + `.github/workflows/`. Standard: `.ai/references/dotnet/quality-gates.md`.

  Existing copies are diffed, not clobbered; the step is skippable for repos that opt out.

## [0.2.1] — 2026-05-01

### Fixed

- The available-stacks listing (used in the no-argument flow and to validate `$ARGUMENTS`) now filters out directory entries and underscore-prefixed files. Previously, after the `ai-instructions` repo gained `.ai/stacks/_partials/` and `.ai/stacks/_layers/` for stack composition, those directories appeared in the list as if they were selectable stacks. The new `jq` filter keeps only `*.md` files whose names don't start with `_`, and strips the `.md` suffix so output is the bare stack name (e.g. `dotnet-webapi`).

## [0.2.0] — 2026-04-20

### Changed

- **Renamed from `init-instructions` to `sync-ai-instructions`.** The old name (`init-*`) implied "first-time only" (cf. `git init`, `npm init`), but this skill is idempotent and is meant to be re-run to keep a project's AI instruction files aligned with the source-of-truth template. `sync-*` better reflects the create-or-update semantics.
- **Moved from private `freaxnx01/claude-code-plugins` marketplace to new public `freaxnx01/agent-skills` marketplace.** The plugin only consumes the already-public `freaxnx01/ai-instructions` template repo, so nothing personal leaks by making it public. Teammates and the wider community can now install it without needing collaborator access to a private repo.

### Migration

If you had the old plugin installed:

```
/plugin uninstall init-instructions@freax-claude-code-plugins
/plugin marketplace add freaxnx01/agent-skills
/plugin install sync-ai-instructions@freax-agent-skills
/reload-plugins
```

The slash command trigger changes from `/init-instructions` → `/sync-ai-instructions`.

## [0.1.0] — 2026-04-19

### Added

- Initial release (as `init-instructions` in `freaxnx01/claude-code-plugins`). Promoted from `freaxnx01/ai-instructions` (`.claude/commands/init-instructions.md` + `.ai/skills/init-instructions.md`) into the marketplace as a standalone plugin. Pulls `base-instructions.md` + one `stacks/<stack>.md` overlay + shared `skills/*.md` from the source repo and assembles `CLAUDE.md`, `.github/copilot-instructions.md`, `SKILL.md` in the target project.

### Changed

- Target projects no longer receive a copy of `init-instructions.md` in `.claude/commands/` — the plugin is the single source of truth and is available globally once installed from the marketplace.

### Removed

- Original `.claude/commands/init-instructions.md` and `.ai/skills/init-instructions.md` deleted from `freaxnx01/ai-instructions`; that repo now only holds the base + stacks + shared skills that the plugin consumes.
- Stopped fetching `release-notes.md` into target projects. `release-notes` is its own plugin; target projects no longer need a local copy. `sync-ai-instructions` cleans up any stale `.ai/skills/release-notes.md` / `.claude/commands/release-notes.md` it finds on an update run.
