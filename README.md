# full-auto

A Claude Code configuration for fully autonomous operation with desktop automation, parallel search, and Notion integration.

## What it does

This configuration runs Claude Code with:
- **No permission prompts** (`--dangerously-skip-permissions`)
- **Desktop Automation MCP** - Control your computer (mouse, keyboard, screenshots)
- **Parallel Search MCP** - Fast parallel web search
- **Notion MCP** - Read and write to your Notion workspace

## Installation

### 1. Clone this repo

```bash
git clone https://github.com/adamanz/full-auto.git ~/.claude/full-auto-config
```

### 2. Set up the MCP config

Copy the template and add your API keys:

```bash
cp ~/.claude/full-auto-config/mcp.template.json ~/.claude/full-auto-config/mcp.json
```

Edit `mcp.json` and add your:
- Parallel Search API key (get one at [parallel.ai](https://parallel.ai))
- Any other credentials needed

### 3. Add the alias to your shell

Add this to your `~/.zshrc` or `~/.bashrc`:

```bash
# Full-auto: Claude Code with Desktop Automation + Parallel Search + Notion
alias full-auto='claude --dangerously-skip-permissions --mcp-config "$HOME/.claude/full-auto-config/mcp.json"'
```

Then reload your shell:

```bash
source ~/.zshrc
```

### 4. Install the automation MCP server

Clone and install [ashwwwin/automation-mcp](https://github.com/ashwwwin/automation-mcp):

```bash
git clone https://github.com/ashwwwin/automation-mcp.git ~/automation-mcp
cd ~/automation-mcp
bun install
```

Then update the path in your `mcp.json` to point to where you cloned it.

## Usage

```bash
full-auto
```

This launches Claude Code with full autonomous capabilities - no permission prompts, with access to desktop automation, web search, and Notion.

## Warning

The `--dangerously-skip-permissions` flag means Claude can execute commands without asking. Use with caution and only in trusted environments.

## MCP Servers Included

| Server | Description |
|--------|-------------|
| `automation` | Desktop automation (mouse, keyboard, screenshots) |
| `Parallel-search-mcp` | Parallel web search via parallel.ai |
| `notion` | Notion workspace integration |

## License

MIT
