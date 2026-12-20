# `git-delivery`

A unified 3-skill repository for backlog-linked feature documentation (`M#-F#`), repository-abbreviated Conventional Commits (`[<ABBR>-M#-F#]`), and evidence-based GitHub PR & release delivery (`feature -> development -> staging -> main/master`).

Designed as the downstream companion to `/plan` -> `/implement`: once implementation and local verification finish on an unstaged feature branch, `git-delivery` handles backlog indexing, gated commits, and PR/release delivery without sacrificing human control or traceability.

```text
/plan  ──►  /implement (unstaged on feat/*)
                 │
                 ▼
         [ backlog-specs ]   Index feature as [<ABBR>-M#-F#] -> links to module/feature docs
                 │
                 ▼
         [ git-commits ]     Draft & gate commit: feat(scope): <summary> [<ABBR>-M#-F#]
                 │
                 ▼
         [ github-pr ]       Evidence-based PR -> development -> staging -> main/master
```

## Included Skills

| Skill | Responsibility | Key Outputs |
| :--- | :--- | :--- |
| **`backlog-specs`** | Scaffolds, links, and audits `docs/backlogs/` so every `[<ABBR>-M#-F#]` code points directly to its module `README.md` and feature spec `.md`. | `docs/backlogs/COMMIT_REFERENCE.md`, `module-<n>-<slug>/README.md`, `<feature_slug>.md` |
| **`git-commits`** | Resolves a repository abbreviation (e.g., `TRACE` -> `TRC`), maps `git diff` to `[<ABBR>-M#-F#]`, drafts Conventional Commits, and requires explicit user confirmation before committing. | `<type>(<scope>): <summary> [<ABBR>-M#-F#]` |
| **`github-pr`** | Manages branching, direct pushes (on request), evidence-based PR drafting, locked PR body contracts, PowerShell/UTF-8 safety, and cloud-ref release promotions. | `.artifacts/tmp/pull-request/<repo>/YYYY_MM_DD_HHMMSS.md` + GitHub PR |

## Installation

### Via `skills` CLI
```bash
npx skills add Oeubx/git-delivery
```

### Antigravity Workspace or Global Discovery
- **Workspace-scoped:** Copy `skills/backlog-specs`, `skills/git-commits`, and `skills/github-pr` into `<your-repo>/.agents/skills/`.
- **Global / Plugin:** Link or install this repository as an Antigravity plugin (using root `plugin.json`) or junction the three skill folders into `%USERPROFILE%\.gemini\config\skills\`. See [docs/SETUP.md](docs/SETUP.md) for platform-specific instructions.

## Phase 0: Per-Project Configuration (`DEFAULT` -> Timestamp)

On first run in any repository, `git-delivery` resolves configuration in two tiers:
1. `<project-root>/.agents/git-delivery.config.json` (workspace override)
2. `config/git-delivery.default.json` (shipped default with `"last_updated": "DEFAULT"`)

When `"last_updated": "DEFAULT"` is detected, the agent pauses once to confirm:
- **Repository Abbreviation** (auto-suggested from the repo name, e.g., `TRACE_Backend` -> `TRC`)
- **Unified PR Prefix** (`None` by default)
- **Commit Subject Tense** (`imperative` or `past-tense`)
- **Branching Model** (`gitflow-3tier` or `simple-main`)

Confirmed preferences are saved to `.agents/git-delivery.config.json` with a local timestamp (`YYYY-MM-DD HH:mm:ss ±HH:mm`). Subsequent runs print a compact one-line status banner and proceed without blocking.

## Example `AGENTS.md` Snippet

Add this to any target repository's `AGENTS.md` for zero-friction onboarding:

```markdown
## Git Delivery Workflow
- Use `backlog-specs` to keep `docs/backlogs/COMMIT_REFERENCE.md` and feature specs synchronized.
- Use `git-commits` for all commits (`<type>(<scope>): <summary> [<ABBR>-M#-F#]`). Never commit without explicit user confirmation.
- Use `github-pr` for feature PRs and release promotions (`development -> staging -> main/master`).
```

## Documentation

- [Setup & Distribution Guide](docs/SETUP.md)
- [End-User Usage Manual](docs/USAGE.md)
- [MIT License](LICENSE)
