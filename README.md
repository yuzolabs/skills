# skills

[Japanese README](README_ja.md)

This repository is a storage place for yuzolabs's personal Agent Skills.

## Agent Skills

This repository contains the following Agent Skills.

### fetch-github-copilot-reviews

A skill to fetch GitHub Copilot-generated Pull Request reviews.
Since GitHub Copilot reviews cannot be retrieved with the standard `gh pr` command, this skill internally calls the GitHub API directly to fetch the reviews.

**Main Features:**

- Supports PR numbers or full URLs
- Filters reviews by Copilot (using bot detection patterns)
- Retrieves review body and inline comments
- Structured JSON output

### markdown-format

A skill that runs markdownlint-cli2 and textlint repeatedly to format Markdown files.

**Main Features:**

- Automatic correction of Markdown syntax errors
- Japanese style proofreading
- Identification of issues requiring manual correction

## Development

### Prerequisites

- Git
- Bun
- uv
- Pi

Pi runs directly on the host without an isolation container. External communication and file operations are restricted by Pi's permission settings.

### Setup

```bash
bun install --frozen-lockfile
uv sync --locked
uv run prek install
```

### Verification

- `bun run check`: runs `lint:md`, `lint:docs`, and `test` in order.
- `bun run lint:md`: runs markdownlint-cli2 on all Markdown files.
- `bun run lint:docs`: runs textlint on `README.md`, `AGENTS.md`, and `docs/**/*.md`.
- `bun run test`: runs Python tests under `.github/tests`.
- `uv run prek run --all-files`: runs Git hooks (such as gitleaks, Semgrep, and zizmor) on all files.

For AI agent workflow instructions, see [AGENTS.md](AGENTS.md).

### Development Skills

Public skills live under `skills/`, while development skills for this repository live under `.agents/skills/`.

The following 4 skills are located under `.agents/skills/`:

- `agent-browser`: Browser automation skill using the `agent-browser` CLI. Copied unmodified (`skills/agent-browser/SKILL.md` and `LICENSE`) from [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) at commit `4720bc3dd73f2c8f7c84f415adfa560330b924c4` (2026-11-13, Apache-2.0).
- `skill-creator`: Skill for creating and validating new skills. Copied unmodified (`skills/skill-creator/`) from [anthropics/skills](https://github.com/anthropics/skills) at commit `1ed29a03dc852d30fa6ef2ca53a67dc2c2c2c563` (2026-02-06, Apache-2.0, `LICENSE.txt` included). It is pinned to this revision because the latest upstream evaluation scripts assume Claude Code (`.claude/commands` and `claude -p`), whereas this repository assumes Pi.
- `markdown-format`: Repository-specific skill for Markdown syntax checking and Japanese proofreading.
- `pr-description`: Repository-specific skill for generating `pr.md` from branch diffs.

Do not edit the two skills copied from upstream. To sync them, fetch the files from the target upstream commit, overwrite them, and update the source commit in this README.

Using `agent-browser` requires `agent-browser` (0.26.0 or later) and a browser on the host. Install it with `npm install -g agent-browser` followed by `agent-browser install`. On macOS, `brew install agent-browser` is also available. On Linux, run `agent-browser install --with-deps` to also install system dependencies. To use an existing Chrome or Chromium installation, set `AGENT_BROWSER_EXECUTABLE_PATH` or pass `--executable-path`.

### Security Scanning

This repository uses Semgrep (SAST), gitleaks (secrets), and zizmor (static analysis for GitHub Actions). `.pre-commit-config.yaml` is the source of truth for scanner versions, and `.github/tests/test_security_scanner_versions.py` verifies alignment with CI (`.github/workflows/security-scan.yml`).

To scan the entire fetched Git history in addition to staged changes, run:

```bash
uv run prek run --all-files --hook-stage manual
```

False positives in history are registered by fingerprint in `.gitleaksignore` (the current 4 entries are `Bearer YOUR-TOKEN` placeholders in skill API examples).

### Dependency Updates

`.github/dependabot.yml` checks `bun`, `uv`, `github-actions`, and `pre-commit` weekly. Workflow actions are referenced by release tags and pinned by commit in `.github/workflows/actions.lock`. Run `gh actions-lock` after changing `uses:`.

For operational policy, auto-merge, and GitHub settings, see [docs/dependabot.md](docs/dependabot.md).
