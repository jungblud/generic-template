# Generic Project Template

GitHub template repo for general-purpose projects. Includes CI/CD workflows, issue templates, helper scripts, and Claude Code configuration.

## Use This Template

Click **"Use this template"** on GitHub to create a new repo, then:

```bash
git clone https://github.com/jungblud/<new-repo-name>.git
cd <new-repo-name>

# Install dependencies (customize for your stack)
# npm install / pip install -r requirements.txt / go mod download / etc.
```

## What's Included

| Directory / File | Purpose |
|---|---|
| `src/` | Application source code |
| `tests/` | Test files |
| `docs/` | Project documentation |
| `.github/ISSUE_TEMPLATE/` | Epic, User Story, Task, Bug templates |
| `.github/workflows/` | PR validation, staging deploy, production deploy |
| `scripts/` | Helper scripts |
| `.vscode/` | VSCode settings and recommended extensions |
| `CLAUDE.md` | Instructions for Claude Code |

## CI/CD Pipeline

```
feature branch → PR to develop → run tests & lint (auto)
                     ↓ merge
                  develop → deploy to staging (auto)
                     ↓ release tag
                    main → deploy to production (manual approval)
```

### Customizing the Workflows

The workflow files in `.github/workflows/` contain commented-out `TODO` sections. Uncomment and modify them for your stack:

1. **`pr-validation.yml`** — Add your setup, lint, and test commands
2. **`deploy-staging.yml`** — Add your build and staging deploy commands
3. **`deploy-production.yml`** — Add your build and production deploy commands

## GitHub Project Board

Create a GitHub Project for this repo with these statuses:
**Backlog → Ready for AI → In Progress → In Review → Done**

## Working with Claude Code

1. Move an issue to **"Ready for AI"**
2. Open Claude Code and point it at this repo
3. Reference the issue: *"Work on issue #12"*
4. Claude Code reads `CLAUDE.md`, creates a branch, and opens a PR
5. CI validates automatically → review → merge

## Customization Checklist

After creating a repo from this template:

- [ ] Update this `README.md` with your project's details
- [ ] Update `CLAUDE.md` with project-specific conventions
- [ ] Uncomment and configure `.github/workflows/` for your stack
- [ ] Add your language's `.gitignore` entries
- [ ] Configure `.vscode/extensions.json` with relevant extensions
- [ ] Set up GitHub Environments (`staging`, `production`) with required secrets
- [ ] Create a GitHub Project board with the recommended statuses
