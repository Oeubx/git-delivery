# Setup & Distribution Guide

This guide covers local testing, Antigravity global discovery, and publishing `git-delivery` for reuse across projects.

## Repository Layout

```text
git-delivery/
├── README.md
├── LICENSE
├── .gitignore
├── plugin.json
├── config/
│   └── git-delivery.default.json
├── docs/
│   ├── SETUP.md
│   └── USAGE.md
└── skills/
    ├── backlog-specs/
    │   ├── SKILL.md
    │   └── templates/
    │       ├── commit-reference.md
    │       ├── module-readme.md
    │       └── feature-spec.md
    ├── git-commits/
    │   └── SKILL.md
    └── github-pr/
        ├── SKILL.md
        ├── templates/
        │   └── pr-body.md
        └── scripts/
            └── generate_pr_body.py
```

## Local Testing via Global Discovery

### Windows (PowerShell Junctions)

Link all three skills into Antigravity's global skills directory so edits in this repository take effect immediately:

```powershell
$skillsRoot = "$env:USERPROFILE\.gemini\config\skills"
New-Item -ItemType Directory -Force -Path $skillsRoot | Out-Null

New-Item -ItemType Junction -Path "$skillsRoot\backlog-specs" -Target "C:\BiboyStuffs\git-delivery\skills\backlog-specs"
New-Item -ItemType Junction -Path "$skillsRoot\git-commits"   -Target "C:\BiboyStuffs\git-delivery\skills\git-commits"
New-Item -ItemType Junction -Path "$skillsRoot\github-pr"     -Target "C:\BiboyStuffs\git-delivery\skills\github-pr"
```

Alternatively, link the entire repository as a single Antigravity plugin:

```powershell
$pluginsRoot = "$env:USERPROFILE\.gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsRoot | Out-Null
New-Item -ItemType Junction -Path "$pluginsRoot\git-delivery" -Target "C:\BiboyStuffs\git-delivery"
```

### macOS / Linux (Symlinks)

```bash
mkdir -p ~/.gemini/config/skills
ln -s /path/to/git-delivery/skills/backlog-specs ~/.gemini/config/skills/backlog-specs
ln -s /path/to/git-delivery/skills/git-commits   ~/.gemini/config/skills/git-commits
ln -s /path/to/git-delivery/skills/github-pr     ~/.gemini/config/skills/github-pr
```

## Publishing & Installing in Other Repositories

1. Commit and push this repository to `https://github.com/Oeubx/git-delivery`.
2. In any target repository, install all 3 skills in one command:
   ```bash
   npx skills add Oeubx/git-delivery
   ```
3. Keep `config/git-delivery.default.json` clean at `"last_updated": "DEFAULT"` in this repository. Per-project settings are always written to `<target-project>/.agents/git-delivery.config.json`.
