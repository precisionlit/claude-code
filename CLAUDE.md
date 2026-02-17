# CLAUDE.md

This file provides guidance for AI assistants working with the Claude Code repository.

## Repository Overview

This is the official Claude Code repository maintained by Anthropic. It serves as:

- A **plugin ecosystem** with 13 official plugins extending Claude Code functionality
- A **GitHub automation** system for issue management, PR reviews, and triage
- A **configuration reference** with example settings profiles and hook implementations
- A **development environment** via a preconfigured Docker devcontainer

Claude Code itself (the CLI binary) is distributed separately. This repo contains plugins, examples, automation scripts, and documentation.

## Directory Structure

```
.claude/                    # Project-specific Claude Code configuration
  commands/                 # Custom slash commands (dedupe, oncall-triage, commit-push-pr)
.claude-plugin/             # Plugin marketplace registry (marketplace.json)
.devcontainer/              # Docker development environment (Node 20, gh CLI, zsh)
.github/
  ISSUE_TEMPLATE/           # Issue templates (bug, feature, documentation, model behavior)
  workflows/                # 12 GitHub Actions workflows for automation
examples/
  hooks/                    # Hook implementation examples (bash_command_validator_example.py)
  settings/                 # Settings profiles: lax, strict, sandbox
plugins/                    # 13 official Claude Code plugins
  agent-sdk-dev/            # Agent SDK development toolkit
  claude-opus-4-5-migration/# Model migration utilities
  code-review/              # Multi-agent PR code review with confidence scoring
  commit-commands/          # Git workflow automation (/commit, /commit-push-pr)
  explanatory-output-style/ # Educational insights output style
  feature-dev/              # 7-phase structured feature development
  frontend-design/          # Production-grade frontend design
  hookify/                  # Custom hook creation tool
  learning-output-style/    # Interactive learning mode
  plugin-dev/               # Plugin development toolkit (7 expert skills)
  pr-review-toolkit/        # Multi-agent PR review system
  ralph-wiggum/             # Self-referential iterative AI loops
  security-guidance/        # Security pattern detection hook
scripts/                    # TypeScript/Bun automation scripts for GitHub Actions
Script/                     # PowerShell scripts (devcontainer launcher)
```

## Tech Stack and Tooling

- **Runtime**: Node.js 20+
- **Script runner**: Bun (TypeScript automation scripts use `#!/usr/bin/env bun`)
- **Languages**: TypeScript for scripts, Markdown for plugins/commands/agents/skills, YAML for workflows, JSON for configuration
- **Formatting**: Prettier (format on save), ESLint
- **CI/CD**: GitHub Actions (12 workflows)
- **GitHub CLI**: `gh` is used extensively for issue/PR automation
- **Container**: Docker-based devcontainer with Node 20, git, gh, zsh, git-delta

## Plugin Architecture

Each plugin follows this structure:

```
plugins/<name>/
  .claude-plugin/
    plugin.json             # Manifest: name, description, version, author
  README.md                 # Plugin documentation
  commands/                 # Slash commands (markdown with YAML frontmatter)
  agents/                   # Agent definitions (markdown)
  skills/                   # Skill definitions (markdown)
  hooks/                    # Hook definitions (shell scripts or Python)
```

Components are auto-discovered. Not all plugins use every directory -- only include what is needed.

### Plugin Conventions

- **Manifest** (`plugin.json`): Required. Contains `name`, `description`, `version`, `author` fields.
- **Commands**: Markdown files with YAML frontmatter specifying `allowed-tools` and `description`.
- **Agents/Skills**: Markdown files with YAML frontmatter defining behavior and capabilities.
- **Hooks**: Scripts triggered by events (tool calls, file edits). Must handle `stdin` JSON input and return JSON on `stdout`.

## GitHub Automation

### Workflows (`.github/workflows/`)

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `claude.yml` | `@claude` mentions | Responds to @claude on issues/PRs using claude-code-action |
| `claude-issue-triage.yml` | New issues | Auto-labels issues based on content |
| `claude-dedupe-issues.yml` | New issues | Detects and flags duplicate issues |
| `auto-close-duplicates.yml` | Label changes | Auto-closes confirmed duplicates |
| `sweep.yml` | Daily schedule | Enforces lifecycle label timeouts |
| `oncall-triage.yml` | Manual/scheduled | Routes critical issues to on-call team |
| `lock-closed-issues.yml` | Scheduled | Locks resolved issues |
| `issue-lifecycle-comment.yml` | Label events | Posts lifecycle comments on issues |

### Issue Lifecycle Labels

Defined in `scripts/issue-lifecycle.ts`:

| Label | Timeout | Action |
|-------|---------|--------|
| `invalid` | 3 days | Closed if no response |
| `needs-repro` | 7 days | Closed if no reproduction steps provided |
| `needs-info` | 7 days | Closed if no additional info provided |
| `stale` | 14 days | Applied to inactive issues; closed if still inactive |
| `autoclose` | 14 days | Closed automatically |

Enhancement issues with 10+ upvotes are exempt from stale labeling.

### Automation Scripts (`scripts/`)

All scripts are TypeScript, run with Bun, and require `GITHUB_TOKEN`:

- `sweep.ts` -- Marks stale issues and closes expired lifecycle-labeled issues
- `issue-lifecycle.ts` -- Single source of truth for lifecycle labels/timeouts
- `lifecycle-comment.ts` -- Posts lifecycle comments on labeled issues
- `auto-close-duplicates.ts` -- Closes issues confirmed as duplicates

## Custom Commands (`.claude/commands/`)

- `/commit-push-pr` -- Creates a branch (if on main), commits, pushes, and opens a PR
- `/dedupe` -- Finds duplicate GitHub issues
- `/oncall-triage` -- Triages and labels critical issues for on-call

## Settings Profiles (`examples/settings/`)

Three reference configurations for different security postures:

- **`settings-lax.json`** -- Permissive configuration
- **`settings-strict.json`** -- All Bash commands require approval, web tools denied, managed permissions/hooks only
- **`settings-bash-sandbox.json`** -- Sandbox-enforced with network restrictions

## Development Environment

The `.devcontainer/` directory provides a Docker-based development setup:

- **Base**: Node 20 with git, gh CLI, fzf, zsh with Powerlevel10k
- **Tools**: git-delta for diffs, jq, nano, vim
- **Network**: Firewall initialization via `init-firewall.sh` (requires `NET_ADMIN` and `NET_RAW` capabilities)
- **Config**: 4GB Node heap size (`NODE_OPTIONS=--max-old-space-size=4096`)

To launch: Use VS Code Remote Containers extension, or run via the PowerShell script in `Script/`.

## Coding Conventions

- **Formatting**: Prettier with format-on-save. ESLint for linting.
- **Line endings**: LF for shell scripts (`.gitattributes`), auto for others.
- **TypeScript style**: Scripts use modern TypeScript with top-level await, `const` assertions, and Bun-native APIs.
- **Markdown**: All plugin documentation, commands, agents, and skills are authored in Markdown with YAML frontmatter.
- **Git**: Feature branches, PR-based workflow. Commit messages follow conventional style (e.g., `chore:`, `fix:`, descriptive summaries).
- **Ignoring files**: Only `.DS_Store` is in the root `.gitignore`. Plugins may have their own `.gitignore` files.

## Working with This Repository

### Adding a new plugin

1. Create a directory under `plugins/<plugin-name>/`.
2. Add `.claude-plugin/plugin.json` with manifest fields.
3. Add a `README.md` documenting the plugin.
4. Add components in `commands/`, `agents/`, `skills/`, or `hooks/` as needed.
5. Register the plugin in `.claude-plugin/marketplace.json`.

### Modifying automation scripts

1. Scripts live in `scripts/` and use Bun as the runtime.
2. Test with `--dry-run` flag where supported (e.g., `sweep.ts`).
3. Scripts require `GITHUB_TOKEN`, `GITHUB_REPOSITORY_OWNER`, and `GITHUB_REPOSITORY_NAME` environment variables.

### Adding a GitHub workflow

1. Add YAML workflow file to `.github/workflows/`.
2. Follow existing patterns: pin action versions with full SHA hashes.
3. Use `claude-sonnet-4-5-20250929` or `claude-opus-4-6` for Claude model references.

## Key Files

| File | Purpose |
|------|---------|
| `README.md` | Installation instructions and project overview |
| `CHANGELOG.md` | Detailed version history (latest: v2.1.44) |
| `SECURITY.md` | Vulnerability disclosure policy (HackerOne) |
| `LICENSE.md` | Anthropic commercial license |
| `.claude-plugin/marketplace.json` | Plugin registry for all 13 bundled plugins |
| `scripts/issue-lifecycle.ts` | Source of truth for issue lifecycle labels and timeouts |
