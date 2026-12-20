# Skill Usage Manual

This manual provides ready-to-use prompts and workflows for `backlog-specs`, `git-commits`, and `github-pr`.

## 1. First-Run Configuration (Phase 0)

The first time you invoke any of the three skills in a repository, the agent detects `"last_updated": "DEFAULT"` and asks you to confirm:

1. **Repository Abbreviation** (e.g., `TRACE_Backend` -> `TRC`)
2. **Unified PR Prefix** (`None` by default)
3. **Commit Subject Tense** (`imperative` or `past-tense`)
4. **Branching Model** (`gitflow-3tier` or `simple-main`)

Reply with `"keep defaults"` or your custom values (e.g., `"APP, None, past-tense, 2"`). Your preferences are saved to `.agents/git-delivery.config.json` with a local timestamp.

To reconfigure later, ask:
> `"Reset git-delivery config for this repo"` or `"Edit git-delivery config"`

---

## 2. `backlog-specs` Recipes

| Goal | Example Prompt |
| :--- | :--- |
| Bootstrap `docs/backlogs/` | `"Initialize backlogs for this project"` |
| Add a new module | `"Add module M2 User Management to backlogs"` |
| Add a feature specification | `"Add feature M2-F1 for user profiles to backlogs"` |
| Audit all markdown links | `"Audit backlogs for broken links or orphan codes"` |

---

## 3. `git-commits` Recipes

| Goal | Example Prompt |
| :--- | :--- |
| Draft a commit message | `"Draft a commit for my current changes"` |
| Execute after reviewing draft | `"Commit it"` or `"Stage and commit these changes"` |
| Repair a PR check failure | `"Draft a fix commit for the lint/test repair"` |

> **Safety Gate:** `git-commits` will never run `git commit` or `git push` automatically unless you explicitly request execution.

---

## 4. `github-pr` Recipes

| Goal | Example Prompt |
| :--- | :--- |
| Open a feature PR | `"Create a PR to development"` *(or `main` in `simple-main`)* |
| Promote to staging | `"Promote development to staging"` |
| Release to production | `"Release staging to main"` |
| Draft PR body only | `"Draft the PR body for my current branch without opening the PR"` |

Every PR draft is archived to `.artifacts/tmp/pull-request/<repo-name>/YYYY_MM_DD_HHMMSS.md` with a matching `-body.md` file written in UTF-8 without BOM.
