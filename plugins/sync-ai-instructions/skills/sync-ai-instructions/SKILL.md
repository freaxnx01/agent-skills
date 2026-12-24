---
name: sync-ai-instructions
description: Assemble (or refresh) AI agent instruction files for the current project by pulling base + a chosen stack overlay from github.com/freaxnx01/ai-instructions. Idempotent — safe to run on a fresh project (first-time init) or on a project that already has the files (updates them). Writes CLAUDE.md, .github/copilot-instructions.md, SKILL.md, .ai/base-instructions.md, one file under .ai/stacks/, plus shared files under .ai/skills/ and .claude/commands/, and installs path-scoped rules as .claude/rules/, .github/instructions/ and an opencode.json instructions entry. Use when the user wants to bootstrap or refresh AI agent instructions in a project — triggers include "init AI instructions", "set up CLAUDE.md", "bootstrap copilot instructions", "sync ai-instructions", or running /sync-ai-instructions. Run from the target project's working directory, never from the ai-instructions source repo.
---

# Sync AI Instructions — Assemble (or refresh) AI agent files for this project

Pull the canonical AI agent instructions from `github.com/freaxnx01/ai-instructions` and assemble them into this project as `CLAUDE.md`, `.github/copilot-instructions.md`, `SKILL.md`, plus the shared skill files under `.ai/skills/`.

Idempotent: safe to run for first-time setup **or** to refresh an already-initialized project.

**Run this skill from the target project's working directory**, not from the `ai-instructions` repo itself.

**Target:** $ARGUMENTS  (optional: stack name, e.g. `dotnet`)

---

## Source repository layout

The source repository is `github.com/freaxnx01/ai-instructions`. Its shape:

```
.ai/
  base-instructions.md                    ← stack-agnostic
  stacks/
    <stack>.md                             ← one file per supported stack
  rules/
    base/<name>.md                         ← path-scoped rules, every stack
    <stack>/<name>.md                      ← path-scoped rules, that stack only
  skills/
    commit.md · push.md
```

A **rule** is a section that only matters for some files. It carries `name` (equal
to the filename stem) and a non-empty `globs` list in its frontmatter, and its body
is plain Markdown starting at a `##` heading:

```markdown
---
name: bash-conventions
globs: ["**/*.sh"]
---

## Bash Conventions
…
```

Not every stack has a rules folder, and an upstream without `.ai/rules/` at all is
valid — see Step 4b.

> The four-phase UI workflow (`/ui:brainstorm` → `/ui:flow` → `/ui:build` →
> `/ui:review`) is **no longer synced from here**. It ships from the global
> `agent-workflow` console, installed once into `~/.claude/commands/ui/`, and is
> available in every repo without a per-project sync.

A project consumes **base + exactly one stack overlay**. That is what keeps an agent's context clean: a Flutter project never sees .NET content, and vice versa.

---

## Steps

### Step 1 — Choose the stack

Resolve the stack in this order:

1. **If `$ARGUMENTS` names a stack**, use that. Verify it exists in the source repo (see available-stacks command below); stop if it doesn't.
2. **Otherwise, auto-detect from disk**: list `.ai/stacks/*.md` in the target project.
   - Exactly one file → use its basename (e.g. `dotnet.md` → `dotnet`) **silently**, as an update of an existing init.
   - Zero files → this is a first-time init; fall through to step 3.
   - More than one file → stop and ask the user to remove the stale ones. A project should carry exactly one stack overlay.
3. **Still nothing resolved** (first-time init, no argument): fetch the list of available stacks and ask the user which one to use.

Available-stacks command (use either). The filter excludes directories (`_partials/`, `_layers/`) and any underscore-prefixed entries — those are composition sources, not consumable overlays:
- `gh api repos/freaxnx01/ai-instructions/contents/.ai/stacks --jq '.[] | select(.type == "file" and (.name | endswith(".md")) and (.name | startswith("_") | not)) | .name | rtrimstr(".md")'`
- `curl -s https://api.github.com/repos/freaxnx01/ai-instructions/contents/.ai/stacks | jq -r '.[] | select(.type == "file" and (.name | endswith(".md")) and (.name | startswith("_") | not)) | .name | rtrimstr(".md")'`

If the user (or `$ARGUMENTS`) names a stack that does not exist in the source repo, stop and tell them — do not silently fall back. Offer: "Create `stacks/<name>.md` in the ai-instructions repo first, then re-run."

When resolving by auto-detect, confirm in the report which stack was picked and from where (e.g. "detected `dotnet` from `.ai/stacks/dotnet.md`"), so the user can correct if it's wrong.

### Step 2 — Fetch the raw files

For the chosen stack `<name>`, fetch these raw files from `main`:

- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/.ai/base-instructions.md`
- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/.ai/stacks/<name>.md`
- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/.ai/skills/commit.md`
- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/.ai/skills/push.md`

Use `curl -sSfL -o <path> <url>` or WebFetch.

Then list the **path-scoped rules** to install — the `base/` folder plus the chosen
stack's folder, and nothing else:

```bash
gh api repos/freaxnx01/ai-instructions/contents/.ai/rules/base \
  --jq '.[] | select(.type == "file" and (.name | endswith(".md"))) | .name'
gh api repos/freaxnx01/ai-instructions/contents/.ai/rules/<name> \
  --jq '.[] | select(.type == "file" and (.name | endswith(".md"))) | .name'
```

A **404 on either folder means "no rules there"**, not an error — most stacks have no
rules folder, and an upstream with no `.ai/rules/` at all 404s on both. Carry on with
whatever the other folder returned (possibly nothing, in which case Step 4b installs
nothing and only does its stale cleanup). Any other failure (network, 403, 5xx) still
stops the run, per the Rules section.

Fetch each listed rule as raw:

- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/.ai/rules/base/<name>.md`
- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/.ai/rules/<stack>/<name>.md`

Remember which folder (`base` or `<stack>`) each rule came from — the generated marker
records it.

The `ui-*` skills are **not** fetched: the four UI-phase commands
(`/ui:brainstorm`, `/ui:flow`, `/ui:build`, `/ui:review`) now ship from the
global operator console (`agent-workflow`) into `~/.claude/commands/ui/` and
were removed from `ai-instructions/.ai/skills/` on 2026-07-22. Fetching them
404s. See Step 3 for removing stale per-project copies.

### Step 3 — Write files into the target project

Create these files in the current working directory (the target project):

```
.ai/
  base-instructions.md                    ← copy of fetched base
  stacks/
    <stack>.md                             ← only the chosen stack
  skills/
    commit.md push.md

.claude/
  commands/
    commit.md push.md
  rules/
    <name>.md                              ← one per installed rule (see Step 4b)

.github/
  instructions/
    <name>.instructions.md                 ← one per installed rule (see Step 4b)

opencode.json                             ← gains a ".claude/rules/*.md" instructions entry

CLAUDE.md                                 ← assembled: base + stacks/<stack>.md (see Step 4)
.github/copilot-instructions.md           ← same assembled content, tool-specific framing
SKILL.md                                  ← same assembled content + rules appendix, OpenClaw framing
```

The target project gets exactly **one stack** under `.ai/stacks/`. That is the whole point — no other stacks land on disk, so they never enter any agent's context.

Note: `/sync-ai-instructions` and `/release-notes` are **no longer** copied into the target project's `.claude/commands/` or `.ai/skills/`. They live as standalone plugins in the marketplace and are available globally once installed. Remove any stale `.claude/commands/init-instructions.md`, `.claude/commands/sync-ai-instructions.md`, `.claude/commands/release-notes.md`, `.ai/skills/init-instructions.md`, `.ai/skills/sync-ai-instructions.md`, or `.ai/skills/release-notes.md` you find during an update run.

The four-phase UI workflow moved to the global `agent-workflow` console. Remove any stale per-project copies during an update run: `.ai/skills/ui-brainstorm.md`, `.ai/skills/ui-flow.md`, `.ai/skills/ui-build.md`, `.ai/skills/ui-review.md`, and the matching `.claude/commands/ui-*.md`. The workflow is now invoked as `/ui:brainstorm` … `/ui:review` from `~/.claude/commands/ui/`.

### Step 4 — Assemble CLAUDE.md / copilot / SKILL

Each of these three files is the concatenation of:

1. A short tool-specific header (see below)
2. The full contents of `base-instructions.md`
3. The full contents of `stacks/<stack>.md`

Headers:

- **`CLAUDE.md`**
  ```markdown
  [//]: # (Source of truth: .ai/base-instructions.md + .ai/stacks/<stack>.md — update those, then regenerate this file by re-running /sync-ai-instructions)

  # CLAUDE.md

  Agent context for Claude Code. Read this before taking any action in this repository.
  ```

- **`.github/copilot-instructions.md`**
  ```markdown
  [//]: # (Source of truth: .ai/base-instructions.md + .ai/stacks/<stack>.md — update those, then regenerate by re-running /sync-ai-instructions)

  # GitHub Copilot Instructions

  Follow all conventions below when generating or completing code.
  ```

- **`SKILL.md`**
  ```markdown
  [//]: # (Source of truth: .ai/base-instructions.md + .ai/stacks/<stack>.md — update those, then regenerate by re-running /sync-ai-instructions)

  # SKILL.md — OpenClaw Agent Skill

  This skill configures OpenClaw for this project.
  ```

`SKILL.md` gets one more section appended in Step 4b.

### Step 4b — Install path-scoped rules

A rule's body only matters for some files, so instead of landing in the always-loaded
`CLAUDE.md` it is installed per agent in whatever path-scoped mechanism that agent has:

| Agent | Mechanism | Scoped? |
|---|---|---|
| Claude Code | `.claude/rules/<name>.md`, `paths:` frontmatter | yes |
| GitHub Copilot | `.github/instructions/<name>.instructions.md`, `applyTo:` | yes |
| opencode | `opencode.json` → `instructions` entry `.claude/rules/*.md` | no — always loaded |
| OpenClaw | `SKILL.md` appendix | no — always loaded |

opencode and OpenClaw get the content unscoped. That buys them no tokens, but it means
moving a section into a rule never silently **removes** it from those agents.

The **installed set** is the rules fetched in Step 2 — `base/*` plus the chosen stack's
folder, nothing else. If the set is empty, skip to the stale cleanup below.

#### Per rule: two generated files

Read `name` and `globs` from the rule's frontmatter, then write both outputs with the
body verbatim. The first line after the frontmatter is always the generated marker:

```text
<!-- generated by sync-ai-instructions from ai-instructions/.ai/rules/<folder>/<name>.md — do not edit, re-run /sync-ai-instructions -->
```

`<folder>` is `base` or the stack name — whichever folder the rule was fetched from.

1. **`.claude/rules/<name>.md`** — `paths:` as a YAML list of the source `globs`.
2. **`.github/instructions/<name>.instructions.md`** — `applyTo:` as the globs joined by
   `,` with **no spaces** (e.g. `globs: [".github/workflows/**", ".github/actions/**"]`
   → `applyTo: ".github/workflows/**,.github/actions/**"`).

Worked example — `ci/bash-conventions.md` with `globs: ["**/*.sh"]`.

`.claude/rules/bash-conventions.md`:

```markdown
---
paths:
  - "**/*.sh"
---
<!-- generated by sync-ai-instructions from ai-instructions/.ai/rules/ci/bash-conventions.md — do not edit, re-run /sync-ai-instructions -->

## Bash Conventions
```

`.github/instructions/bash-conventions.instructions.md`:

```markdown
---
applyTo: "**/*.sh"
---
<!-- generated by sync-ai-instructions from ai-instructions/.ai/rules/ci/bash-conventions.md — do not edit, re-run /sync-ai-instructions -->

## Bash Conventions
```

Before writing a target path, check what is already there:

- **Nothing there** → write it.
- **A generated file** (marker present, see below) with different content → **show the
  diff before overwriting**, the same rule this skill applies to `CLAUDE.md`.
- **A file without the marker** → it is the repo's own hand-written rule that happens
  to share the name. **Never overwrite it**, not even in bulk mode: skip that rule, list
  it in the report as `skipped (hand-written file at <path>)`, and ask the user whether
  to rename their file or leave the upstream rule out.

"Marker present" means the marker comment is the **first line after the frontmatter**,
not anywhere in the file. A hand-written rule that quotes the marker, e.g. in a code
block documenting this convention, does not count as generated.

#### `opencode.json`

opencode does not read `.claude/rules/`, so it needs the glob in its `instructions`
array. Ensure the file contains the literal entry `.claude/rules/*.md`:

- **Only `opencode.jsonc` exists** → don't create a second config next to it. Stop,
  report it, and tell the user to add `".claude/rules/*.md"` to `instructions` in
  their `opencode.jsonc` by hand.
- **Absent** (neither file) → create it (`instructions` expanded, matching `jq`'s own output so a later
  append produces a minimal diff):

  ```json
  {
    "$schema": "https://opencode.ai/config.json",
    "instructions": [
      ".claude/rules/*.md"
    ]
  }
  ```

- **Present** → parse it with `jq .` first. **If parsing fails, stop and ask the
  user** — a hand-maintained `opencode.json` may be JSONC (comments, trailing commas),
  which `jq` cannot read, and overwriting it would destroy their config. Report it and
  tell them to add `".claude/rules/*.md"` to `instructions` by hand.

- **Parses** → check for the entry first and **write the file back only when the entry is
  actually missing**. Never reorder or drop other keys or other `instructions` entries:

  ```bash
  if jq -e '(.instructions // []) | index(".claude/rules/*.md")' opencode.json >/dev/null; then
    : # already there — unchanged, do not rewrite the file
  else
    jq '.instructions = ((.instructions // []) + [".claude/rules/*.md"])' \
      opencode.json > opencode.json.tmp && mv opencode.json.tmp opencode.json
  fi
  ```

  The guard matters: **a `jq` round-trip reformats the whole file** even when the filter
  changes nothing (`"instructions": ["x"]` becomes a three-line expanded array, 4-space
  indent becomes 2, tabs become spaces). Rewriting unconditionally would break the
  empty-diff-on-re-run guarantee and churn a repo's hand-formatted config.

Record which of **created / updated / unchanged** happened, for the Step 7 report.

Do this once per run, whenever the installed set is non-empty — including when every
rule was already up to date. Leave `opencode.json` alone when the set is empty: the
glob still covers any hand-written rules.

#### `SKILL.md` appendix

OpenClaw has no rules mechanism, so append every installed rule body to the `SKILL.md`
assembled in Step 4, in **name order**, under a single `## Path-scoped rules` heading,
each body preceded by `### <name> (applies to <globs>)` — globs comma-separated:

```markdown
## Path-scoped rules

### bash-conventions (applies to **/*.sh)

## Bash Conventions
…
```

The body goes in **verbatim**, keeping its own `##` heading — so the appendix nests an
h2 under the `### <name>` h3, as in the example above. That is intended; do not demote
the body's headings to tidy it up, or the rule text stops matching its source.

Because Step 4 rebuilds `SKILL.md` from the fetched sources every run, this appendix is
written fresh each time — a re-run cannot duplicate it. Omit the heading entirely when
no rules are installed.

#### Stale cleanup

Delete generated files whose rule is no longer in the installed set — a rule removed
upstream, or one that moved out of `base/` or the chosen stack's folder. Walk
`.claude/rules/*.md` and `.github/instructions/*.instructions.md`; for each file:

- Marker present (first line after the frontmatter, as defined above) **and** its
  rule name not in the installed set → delete it.
- **Marker absent → never touch it.** That is the repo's own hand-written rule
  (`.claude/rules/local.md` and the like), and it survives every run untouched.

Deleting a rule does not touch `opencode.json`: the glob still covers the rules that
remain, and hand-written ones.

### Step 5 — Add the `[Unreleased]` scaffolding if missing

If the target project has no `CHANGELOG.md`, create one with the Keep a Changelog header and an empty `[Unreleased]` section. If it has no `cliff.toml`, suggest running `git cliff --init` separately.

### Step 6 — Seed the polyglot lint config (pre-commit)

The `ai-instructions` repo carries a stack-agnostic **polyglot lint gate** under
`templates/pre-commit/` (a single `pre-commit` config covering YAML, shell,
Markdown, JSON, Dockerfiles and Python). Seed it into the target project root so
every repo lints the same way locally and in CI.

Fetch and write these to the **repo root** (do not overwrite existing copies
without showing a diff first):

- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/templates/pre-commit/.pre-commit-config.yaml` → `.pre-commit-config.yaml`
- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/templates/pre-commit/.yamllint` → `.yamllint`
- `https://raw.githubusercontent.com/freaxnx01/ai-instructions/main/templates/pre-commit/.markdownlint-cli2.yaml` → `.markdownlint-cli2.yaml`

The standard (each hook, the Docker caveat, the CI invocation) is documented in
`.ai/references/base/polyglot-lint.md`. Tell the user to run
`pre-commit install` once and `pre-commit run --all-files` to adopt it; if a
project already has these files, show a diff rather than clobbering local tuning.
This step is skippable on request (e.g. a repo that deliberately opts out).

**For .NET projects** (the chosen stack from Step 1 is a `dotnet-*` stack), also
seed the .NET quality-gate config from `templates/dotnet/` so the project gets
the complexity / coupling / method-length / mutation gates:

- `.../templates/dotnet/Directory.Build.props` → `Directory.Build.props`
- `.../templates/dotnet/.editorconfig` → `.editorconfig` (merge if one exists)
- `.../templates/dotnet/CodeMetricsConfig.txt` → `CodeMetricsConfig.txt`
- `.../templates/dotnet/stryker-config.json` → `stryker-config.json`
- `.../templates/dotnet/quality.yml` → `.github/workflows/quality.yml`

The threshold values are the single source of truth in those files; the standard
and the "what lives where" map are in `.ai/references/dotnet/quality-gates.md`.
Tell the user to fill `solution`/`test-project` in `quality.yml`, and that
existing codebases adopt the strict thresholds incrementally (see the doc).
Legacy .NET Framework 4.8 trees opt out via `<QualityGatesOptOut>true</...>`.

### Step 7 — Report

Print a summary of files written, the stack chosen, and the commit SHA of `ai-instructions` that was fetched (from `gh api repos/freaxnx01/ai-instructions/commits/main --jq .sha`). The user will commit the changes themselves — do not commit automatically.

Include a line for the path-scoped rules from Step 4b:

```text
rules installed: <names>, removed: <names>, opencode.json: created|updated|unchanged
```

Use `none` for an empty list, so a rules-free stack still reports what happened.

---

## Rules

- Never fetch and write a stack the user didn't confirm
- Never write files outside the current working directory
- Never overwrite `CLAUDE.md` / `copilot-instructions.md` / `SKILL.md` without showing a diff first if they already exist
- Never delete a `.claude/rules/` or `.github/instructions/` file that lacks the generated marker — it is hand-written
- Never overwrite an `opencode.json` that `jq` cannot parse — stop and ask
- If the fetch fails (network, missing stack), stop and report — do not fall back to stale local copies
- A 404 on `.ai/rules/base` or `.ai/rules/<stack>` is **not** a fetch failure — it means that folder has no rules
- Do not commit the changes — leave that to the user, **unless** this is an
  explicit bulk run across many repos, where the user has approved
  commit-and-push per repo up front

---

If you run into blockers, find a solution and update this skill for the future.
A 404 on a fetched file usually means the upstream `ai-instructions` layout
moved — check the current tree
(`gh api repos/freaxnx01/ai-instructions/git/trees/main?recursive=1`) and fix
the Step 2 list here rather than working around it inline.
