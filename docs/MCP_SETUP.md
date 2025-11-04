# MCP and Serena Setup Guide

## Overview

This guide explains the Model Context Protocol (MCP) integration and Serena MCP server configuration in this project.

## Model Context Protocol (MCP)

MCP is a standardized protocol that allows Claude to interact with external tools and services through a structured interface. It enables:

- Integration of specialized tools and services
- Standardized communication between Claude and external systems
- Version control of tool configurations
- Easy switching between different MCP servers

### Key Concepts

**MCP Server**: An executable that implements the MCP protocol and provides tools to Claude.

**MCP Configuration**: Defined in `.claude.json` (user-scoped) or `.mcp.json` (project-scoped), specifying how MCP servers connect to Claude Code.

**Tool Transport**: How Claude communicates with the MCP server:
- `stdio`: Direct process communication (standard input/output)
- `sse`: Server-Sent Events over HTTP

## Serena MCP Server

Serena is an IDE-aware MCP server that provides context-aware code assistance and analysis capabilities.

### What Serena Does

- Analyzes codebase structure
- Provides intelligent code suggestions
- Maintains project context across sessions
- Offers IDE-like features through Claude

### Configuration Locations

**User-Level** (`~/.claude.json`):
- Available across all projects
- Contains global MCP server definitions

**Project-Level** (`.mcp.json`):
- Committed to version control
- Shared across team members
- Project-specific MCP servers

## Current Setup

This project uses Serena configured in `~/.claude.json` under the `/Users/ai/dev/MCP/mcp-app` scope:

```json
"mcpServers": {
  "serena": {
    "type": "stdio",
    "command": "uvx",
    "args": [
      "--from",
      "git+https://github.com/oraios/serena",
      "serena",
      "start-mcp-server",
      "--context",
      "ide-assistant",
      "--project",
      "/Users/ai/dev/MCP/mcp-app"
    ],
    "env": {}
  }
}
```

### Configuration Breakdown

| Field | Purpose |
|-------|---------|
| `type: "stdio"` | Direct process communication |
| `command: "uvx"` | Python package runner |
| `--from git+https://...` | Source repository for Serena |
| `--context ide-assistant` | Operation mode for IDE context |
| `--project <path>` | **Required** - Project directory path |

## Troubleshooting

### Error: "Option '--project' requires an argument"

**Cause**: The `--project` argument was incomplete in the MCP configuration.

**Solution**: Ensure the `--project` argument is followed by a valid project path in `.claude.json`:

```json
"--context",
"ide-assistant",
"--project",
"/Users/ai/dev/MCP/mcp-app"  // <- Path must be present
```

### Checking MCP Server Status

Run the following to verify all MCP servers:

```bash
claude mcp list
```

Expected output shows server name and connection status:
- ✔ connected: Server is active
- ✘ failed: Server failed to initialize

### Viewing Debug Logs

MCP server logs are stored in the cache directory:

```bash
ls -la ~/Library/Caches/claude-cli-nodejs/-Users-ai-dev-MCP-mcp-app/mcp-logs-serena/
```

The most recent log file contains startup and error messages.

### Common Issues

| Issue | Check |
|-------|-------|
| Server fails to start | Verify Python and uvx are installed: `which uvx` |
| Connection times out | Check network connectivity and firewall settings |
| Project path error | Confirm the path in `--project` argument matches actual directory |
| Permission denied | Verify project directory permissions: `ls -ld /path/to/project` |

## Adding or Modifying MCP Servers

### Using the CLI

```bash
claude mcp add
```

Interactive wizard guides you through:
1. Server name selection
2. Connection type (stdio/sse)
3. Command and arguments configuration
4. Scope selection (user/local/project)

### Manual Configuration in .claude.json

Edit `~/.claude.json` in the appropriate project scope section under `mcpServers`.

Example for adding a new server:

```json
"/Users/ai/dev/MCP/mcp-app": {
  "mcpServers": {
    "new-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["server-package@latest"],
      "env": {}
    }
  }
}
```

## Tips and Notes

### Disabling Unused MCP Servers

While MCP servers provide powerful capabilities, they can consume context window (conversation capacity) in Claude Code. It's recommended to disable MCP servers you're not actively using.

**Why disable?**
- Preserves context for actual conversations
- Reduces startup time
- Improves performance

**Quick Toggle via @-mention:**

In Claude Code, type `@` to see all configured MCP servers:

```
@
✓ [mcp] serena         enabled (⏎ to toggle)
✓ [mcp] playwright     enabled (⏎ to toggle)
```

Press Enter to toggle a server, or use arrow keys to select a different server:

```
✓ [mcp] serena         enabled (⏎ to toggle)
○ [mcp] playwright     disabled (⏎ to toggle)
```

**Verify Status:**

```bash
claude mcp
```

Output shows enabled/disabled status:

```
│ Manage MCP servers
│ ❯ 1. serena             ✔ connected · Enter to view details
│   2. playwright         ◯ disabled · Enter to view details
```

### Installing Serena

**Prerequisites:**

Install the `uv` package manager first.

On macOS:
```bash
brew install uv
```

On Windows:
```bash
pip install uv
```

**Install Serena:**

From within your project directory, run:

```bash
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide-assistant --project $(pwd)
```

On Windows PowerShell, replace `$(pwd)` with the full project path:
```powershell
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide-assistant --project "C:\path\to\project"
```

## Best Practices

1. **Path Arguments**: Always provide absolute paths for `--project` and similar arguments
2. **Version Management**: Use `@latest` or specific versions in package references
3. **Environment Variables**: Pass sensitive data via `env` object, not in command arguments
4. **Context Management**: Disable unused MCP servers to preserve conversation context
5. **Testing**: After configuration changes, run `claude mcp list` to verify
6. **Documentation**: Update team documentation when adding new MCP servers

## References

- Claude Code Documentation: https://docs.claude.com
- MCP Specification: https://modelcontextprotocol.io
- Serena Repository: https://github.com/oraios/serena
