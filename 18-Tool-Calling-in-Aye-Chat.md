# Tool Calling in Aye Chat

## Overview

Aye Chat includes an **agentic tool system** that allows the AI to investigate your codebase autonomously before answering. When you ask a question, the AI can:

- **Search** for relevant files with glob patterns
- **Read** specific files to understand the code
- **Search** file contents with grep
- **Run** tests or build commands
- **Search** the web for current information
- **Write** files (creating snapshots automatically)

This "investigate first, answer second" approach means the AI works with **actual code** from your project rather than relying on memory.

## How It Works

When you send a prompt that touches your codebase:

1. **AI requests tools** — The model decides what tools it needs (e.g., "find all Python files", "read main.py")
2. **Tools execute** — Aye runs the requested tools against your project
3. **Results return** — Tool output is sent back to the AI
4. **Loop continues** — The AI can request more tools if needed, up to 5 rounds
5. **Final answer** — Once the AI has what it needs, it responds in prose

You see compact one-line status messages as tools run:

```
✱Glob "src/**/*.py"
→Read src/main.py
✱Grep "def process" in src/ (7 matches)
```

## Available Tools

### File Operations

| Tool | Purpose | Example Use |
|------|---------|-------------|
| **read** | Read a file with line numbers | Read `main.py`, or lines 50-100 |
| **glob** | Find files by pattern | List all `.py` files, find test files |
| **grep** | Search file contents | Find all function definitions |
| **write** | Write complete file contents | Create or update files |

### Shell Commands

| Tool | Purpose | Example Use |
|------|---------|-------------|
| **bash** | Run shell commands (Unix/macOS) | `pytest`, `git status`, `npm test` |
| **cmd** | Run commands (Windows) | `dir`, `type file.txt` |

### Web Search

| Tool | Purpose | Example Use |
|------|---------|-------------|
| **web_search** | Search the web for current info | API documentation, library versions |

## Safety & Permissions

### File Tool Safety

- **Sandboxed to project root** — Tools cannot access files outside your project (`../../.ssh/id_rsa` is rejected)
- **Respects ignore rules** — Files in `.gitignore` or `.ayeignore` stay excluded
- **Automatic snapshots** — Writes create snapshots first; use `restore` to undo changes
- **Size limits** — Output is capped to prevent overwhelming the context window

### Shell Command Permissions

Shell commands (`bash`, `cmd`) have **two permission modes**:

#### Default Mode (Safe)

Shell commands **ask for confirmation** before running:

```
┌─ Shell request ──────────────────────────┐
│ Model wants to run:                      │
│ pytest tests/test_main.py                │
│                                          │
│ Enter to run  ·  Esc to skip            │
└──────────────────────────────────────────┘
```

- **Enter** — Run the command
- **Esc** or **Ctrl+C** — Skip (the AI is told you declined)

#### Full Mode (Unattended)

Shell commands **run without asking**. Useful for:

- Running many tests in succession
- Automated workflows
- When you trust the AI's judgment

**Toggle modes with `Shift+Tab`** (live, persists between sessions):

```
Permission: full — shell commands run without asking
Permission: default — shell commands ask first (Enter to run)
```

> **Note:** File tools (read, glob, grep, write) never prompt in either mode because they're sandboxed and writes are snapshotted.

## Configuration

### Permission Mode

Set the default permission mode in `~/.ayecfg`:

```ini
tool_permission=default    # Ask before shell commands (default)
tool_permission=full       # Run shell commands without asking
```

Or use an environment variable:

```bash
export AYE_TOOL_PERMISSION=full
```

### Web Search Provider

Configure which search engine to use (default is DuckDuckGo, no API key needed):

```ini
# In ~/.ayecfg
search_provider=duckduckgo  # Default, no key required
search_provider=tavily      # Requires tavily_api_key
search_provider=brave       # Requires brave_api_key

# API keys (if using Tavily or Brave)
tavily_api_key=tvly-xxxxx
brave_api_key=BSA-xxxxx
```

## Example Workflows

### Debugging a Test Failure

**You:** "The `test_parser` test is failing, can you fix it?"

The AI will:

1. **Glob** for test files matching `*test*parser*`
2. **Read** the failing test file
3. **Read** the implementation file
4. **Bash** run `pytest tests/test_parser.py -v` (with your confirmation)
5. **Grep** for related code if needed
6. **Write** the fixed file
7. **Bash** run tests again to verify

### Understanding a Codebase

**You:** "How does authentication work in this project?"

The AI will:

1. **Grep** for "auth" across the codebase
2. **Read** relevant files it finds
3. **Glob** for configuration files
4. **Read** auth-related config
5. Explain the authentication flow

### Adding a Feature

**You:** "Add a `--verbose` flag to the CLI"

The AI will:

1. **Glob** find CLI entry points
2. **Read** the main CLI file
3. **Write** updated CLI with the new flag
4. **Read** relevant documentation
5. **Write** updated docs
6. **Bash** run `python cli.py --help` (with confirmation) to verify

## Limits & Guardrails

| Limit | Value | Reason |
|-------|-------|--------|
| **Tool rounds** | 5 | Prevents infinite loops |
| **Tools per round** | 4 | Bounds parallel work |
| **Read output** | 24 KB | Fits in context window |
| **Glob results** | 100 files | Manageable result set |
| **Grep matches** | 60 | Focused search results |
| **Write size** | 400 KB | Prevents disk filling |
| **Shell timeout** | 120 seconds | Prevents hanging |
| **Shell output** | 16 KB | Display-friendly size |

## Best Practices

### For Users

✅ **Do:**

- Ask specific questions ("How does X work?", "Fix test Y")
- Use `default` permission mode until you trust the workflow
- Let the AI investigate first; it knows the codebase better than memory
- Review shell commands before confirming in `default` mode

❌ **Don't:**

- Worry about reading files; the AI will find them
- Manually specify files unless you need to (e.g., `with main.py: ...`)
- Use `full` mode with untrusted or experimental prompts

### For the AI

*(The system prompt already includes these guidelines; this is for reference.)*

- **Investigate before answering** — Read the actual code, don't guess
- **Request multiple tools at once** — Independent lookups can run in parallel
- **Don't repeat tool calls** — Same arguments = same result
- **Answer concisely** — Give what was asked for and stop
- **Handle declined shells gracefully** — User said no; explain alternatives

## Troubleshooting

### "Tool exceeded the 120s timeout"

Shell command took too long. Break it into smaller parts:

```bash
# Instead of: pytest tests/
pytest tests/test_main.py  # Run one file at a time
```

### "DuckDuckGo returned no results (blocked or nothing found)"

DuckDuckGo occasionally blocks scripted requests. Either:

- Try again (it's intermittent)
- Configure Tavily or Brave (requires API keys)
- Work without web search for queries that don't need live data

### "Path escapes the project root"

The AI tried to access a file outside your project. This is blocked for safety. If you need that file, copy it into your project or use shell commands to read it.

### "File is excluded by ignore rules"

The file is in `.gitignore` or `.ayeignore`. If you need the AI to access it:

- Remove it from ignore patterns, or
- Use `@filename` to include it explicitly

### Shell confirmation not appearing (macOS)

If you're not seeing the confirmation panel:

1. Check your permission mode: Maybe it's already `full`
2. Try in a standard terminal (not tmux/screen)
3. Report the issue with terminal details

## Technical Details (Advanced)

### Tool Request Format

The AI uses a JSON protocol inside its response:

```json
{
  "tool_calls": [
    {"name": "glob", "arguments": {"pattern": "src/**/*.py"}},
    {"name": "read", "arguments": {"path": "main.py"}}
  ]
}
```

You don't write this yourself; the AI generates it.

### Permission Modes by Tool

| Tool | Default Mode | Full Mode |
|------|--------------|----------|
| read | No prompt | No prompt |
| glob | No prompt | No prompt |
| grep | No prompt | No prompt |
| write | No prompt (snapshotted) | No prompt |
| web_search | No prompt | No prompt |
| bash | **Prompts first** | No prompt |
| cmd | **Prompts first** | No prompt |

### Snapshot Integration

When the AI writes files through `write`, it uses the same snapshot system as normal edits:

1. Current state saved to `.aye/backups/NNN/`
2. New content written
3. `restore` or `restore NNN` undoes it

No special handling needed; tool-driven writes are just normal writes.

## Related Commands

- **`restore`** / **`undo`** — Revert AI changes (including tool-driven writes)
- **`history`** — View snapshot history
- **`diff <file>`** — Compare current version to last snapshot
- **`Shift+Tab`** — Toggle shell permission mode
- **`verbose on`** — See more detail about tool execution
- **`help`** — Full command reference

---

**Remember:** Tool calling is automatic. You just ask questions naturally, and the AI decides when to investigate. The only choice you make is whether shell commands need confirmation (`default` mode) or run freely (`full` mode).