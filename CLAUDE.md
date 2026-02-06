# CLAUDE.md — Generic Project

## Project Overview
This is a general-purpose project template. Customize it for your language, framework, and infrastructure.

## Repository Structure
```
src/                       ← Application source code
tests/                     ← Test files
docs/                      ← Project documentation
scripts/                   ← Helper shell scripts
.github/workflows/         ← CI/CD pipelines
.github/ISSUE_TEMPLATE/    ← Issue templates (epic, story, task, bug)
.vscode/                   ← VSCode settings and recommended extensions
```

## Conventions

### Branching
- `main` — production-ready, deploys on release tag
- `develop` — integration branch, deploys to staging on merge
- Feature branches: `feature/issue-<number>-short-description`
- Bug fixes: `fix/issue-<number>-short-description`

### Code Quality
- Write tests for new functionality
- Follow the established style and conventions of the codebase
- No hardcoded secrets or credentials — use environment variables
- Keep functions small and focused

### Commits
- Use conventional commit messages: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`
- Reference issue numbers in commits where applicable (e.g., `feat: add login page (#12)`)

## Working with This Project

### First Time Setup
```bash
# Clone the repo
git clone <repo-url>
cd <project-name>

# Install dependencies (customize for your stack)
# npm install / pip install -r requirements.txt / go mod download / etc.
```

### Running Tests
```bash
# Customize for your stack
# npm test / pytest / go test ./... / etc.
```

### Building
```bash
# Customize for your stack
# npm run build / make build / go build ./... / etc.
```

## Issue Workflow
1. Issues are tracked in the GitHub Project board for this repo
2. Pick issues with status **"Ready for AI"**
3. Create a feature branch from `develop`
4. Make changes, ensure tests pass
5. Open a PR to `develop` — CI will validate automatically
6. After review and merge, changes deploy to staging

## Important Notes
- Never commit secrets, API keys, or credentials
- Always include tests with new code
- Check existing code patterns before introducing new ones
- Run tests locally before pushing
