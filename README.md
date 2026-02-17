# Claude Code

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@anthropic-ai/claude-code)

[npm]: https://img.shields.io/npm/v/@anthropic-ai/claude-code.svg?style=flat-square

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows -- all through natural language commands. Use it in your terminal, IDE, or tag @claude on Github.

**Learn more in the [official documentation](https://code.claude.com/docs/en/overview)**.

<img src="./demo.gif" />

## Quickstart

> [!NOTE]
> Installation via npm is deprecated. Use one of the recommended methods below.

For more installation options, uninstall steps, and troubleshooting, see the [setup documentation](https://code.claude.com/docs/en/setup).

### Prerequisites

- A terminal or command prompt
- A code project to work with
- A [Claude subscription](https://claude.com/pricing) (Pro, Max, Teams, or Enterprise), [Claude Console](https://console.anthropic.com/) account, or access through a [supported cloud provider](https://code.claude.com/docs/en/third-party-integrations)

### Step 1: Install Claude Code

**macOS / Linux / WSL (Recommended):**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Homebrew (macOS/Linux):**
```bash
brew install --cask claude-code
```

**Windows PowerShell (Recommended):**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**WinGet (Windows):**
```powershell
winget install Anthropic.ClaudeCode
```

**NPM (Deprecated):**
```bash
npm install -g @anthropic-ai/claude-code
```

> Native installations automatically update in the background. Homebrew and WinGet installations require manual updates (`brew upgrade claude-code` / `winget upgrade Anthropic.ClaudeCode`).

### Step 2: Log in to your account

Start Claude Code and follow the login prompts:

```bash
claude
```

You can log in with a Claude Pro/Max/Teams/Enterprise subscription, a Claude Console account (API with pre-paid credits), or a supported cloud provider (Amazon Bedrock, Google Vertex AI, Microsoft Foundry). Once logged in, credentials are stored and you won't need to log in again. Use `/login` to switch accounts later.

### Step 3: Start using Claude Code

Navigate to your project directory and start an interactive session:

```bash
cd /path/to/your/project
claude
```

Try asking Claude about your codebase:

```
what does this project do?
```

Make a code change:

```
add input validation to the user registration form
```

Work with Git conversationally:

```
commit my changes with a descriptive message
```

### Essential commands

| Command | Description |
|---|---|
| `claude` | Start interactive mode |
| `claude "task"` | Run a one-time task |
| `claude -p "query"` | Run a query and exit |
| `claude -c` | Continue most recent conversation |
| `claude -r` | Resume a previous conversation |
| `claude commit` | Create a Git commit |
| `/help` | Show available commands |
| `/clear` | Clear conversation history |

See the [CLI reference](https://code.claude.com/docs/en/cli-reference) for a full list of commands.

### Tips

- **Be specific**: instead of "fix the bug", try "fix the login bug where users see a blank screen after entering wrong credentials"
- **Break down complex tasks**: give step-by-step instructions for multi-part work
- **Let Claude explore first**: ask Claude to analyze relevant code before making changes
- **Use shortcuts**: press `?` to see keyboard shortcuts, Tab for completion, and `/` to browse commands

For more, see the [quickstart guide](https://code.claude.com/docs/en/quickstart), [best practices](https://code.claude.com/docs/en/best-practices), and [common workflows](https://code.claude.com/docs/en/common-workflows).

## Plugins

This repository includes several Claude Code plugins that extend functionality with custom commands and agents. See the [plugins directory](./plugins/README.md) for detailed documentation on available plugins.

## Reporting Bugs

We welcome your feedback. Use the `/bug` command to report issues directly within Claude Code, or file a [GitHub issue](https://github.com/anthropics/claude-code/issues).

## Connect on Discord

Join the [Claude Developers Discord](https://anthropic.com/discord) to connect with other developers using Claude Code. Get help, share feedback, and discuss your projects with the community.

## Data collection, usage, and retention

When you use Claude Code, we collect feedback, which includes usage data (such as code acceptance or rejections), associated conversation data, and user feedback submitted via the `/bug` command.

### How we use your data

See our [data usage policies](https://code.claude.com/docs/en/data-usage).

### Privacy safeguards

We have implemented several safeguards to protect your data, including limited retention periods for sensitive information, restricted access to user session data, and clear policies against using feedback for model training.

For full details, please review our [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) and [Privacy Policy](https://www.anthropic.com/legal/privacy).
