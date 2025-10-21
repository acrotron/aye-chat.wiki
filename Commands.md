This document provides a comprehensive reference for all commands available in the Aye Chat command-line interface.

## Global Options

These options can be used with the main `aye` command.

### aye --version

Displays the installed version of Aye Chat and exits.
```bash
aye --version
```

## Core Commands

These are the primary commands for interacting with Aye Chat.

### aye chat

Starts an interactive chat session. In this mode, Aye Chat has context of your local source files and you can
have an ongoing conversation.
```bash
aye chat [OPTIONS]
```

**Options:**
- `--root, -r <PATH>`: Specifies the root directory of your project. If not provided, the current working directory is
used.
- `--file-mask, -m <MASK>`: A comma-separated list of file patterns (e.g., `"*.py,*.js"`) to include as context. If not
provided, the tool will auto-detect the most common file types in the project.

**Examples:**
```bash
# Start a chat in the current directory with auto-detected files
aye chat

# Start a chat targeting the 'src' directory
aye chat --root ./src

# Start a chat for JavaScript and Python files
aye chat --file-mask "*.js,*.py"
```

### `aye generate`
Performs a "one-shot" request. It sends a single prompt and prints the generated code directly to the
terminal without using any local file context.

```bash
aye generate <PROMPT> [OPTIONS]
```

**Arguments:**
- `<PROMPT>` (Required): The text prompt to send.

**Options:**
- `--mode, -m <MODE>`: Specifies the generation mode (`replace`, `append`, `insert`). *Note: This option is defined but
not currently implemented in the backend logic.*

**Example:**
```bash
aye generate "Write a Python function that reverses a string"
```

### `aye config`

Manages local configuration settings for Aye Chat, such as default file masks.
```bash
aye config <ACTION> [KEY] [VALUE]
```

**Actions:**
- `list`: Shows all current configuration key-value pairs.
- `get <KEY>`: Retrieves the value for a specific configuration key.
- `set <KEY> <VALUE>`: Sets a new value for a configuration key.
- `delete <KEY>`: Removes a key from the configuration.

**Examples:**
```bash
# See all settings
aye config list

# Set a default file mask for all projects
aye config set file_mask "*.py,*.js,*.ts"

# Retrieve the current file mask
aye config get file_mask

# Remove the custom file mask setting
aye config delete file_mask
```

## Authentication (`aye auth`)

Commands for managing your Aye Chat credentials.

### `aye auth login`

Initiates the login process to authenticate the CLI with the Aye Chat service. You will be prompted to paste a personal
access token.
```bash
aye auth login
```

### `aye auth logout`

Removes the stored authentication token from your local machine.
```bash
aye auth logout
```

## Snapshot Management (`aye snap`)

Commands for creating, restoring, and managing file snapshots. Snapshots are created automatically before any
suggested changes are applied.

### `aye snap history`

Shows a list of all saved snapshots, including their ordinal ID, timestamp, and the files they contain.
```bash
aye snap history [FILE]
```

**Arguments:**
- `[FILE]` (Optional): If provided, lists only the snapshots that contain this specific file.

**Examples:**
```bash
# List all snapshots
aye snap history

# List snapshots for a specific file
aye snap history src/main.py
```

### `aye snap show`

Prints the full content of a specific file from a specific snapshot.
```bash
aye snap show <FILE> <ORDINAL>
```

**Arguments:**
- `<FILE>` (Required): The file whose snapshot content you want to view.
- `<ORDINAL>` (Required): The ordinal ID of the snapshot (e.g., `001`).

**Example:**
```bash
aye snap show src/main.py 001
```

### `aye snap restore`

Restores files from a snapshot, overwriting the current versions.
```bash
aye snap restore [ORDINAL] [FILE_NAME]
```

**Arguments:**
- `[ORDINAL]` (Optional): The ID of the snapshot to restore from (e.g., `001`). If omitted, the latest snapshot is used.
- `[FILE_NAME]` (Optional): If provided, only this specific file will be restored from the snapshot.

**Examples:**
```bash
# Restore all files from the most recent snapshot
aye snap restore

# Restore all files from snapshot '001'
aye snap restore 001

# Restore only 'myfile.py' from snapshot '001'
aye snap restore 001 myfile.py
```

### `aye snap keep`

Prunes old snapshots, keeping only a specified number of the most recent ones.
```bash
aye snap keep [OPTIONS]
```

**Options:**
- `--num, -n <INTEGER>`: The number of recent snapshots to keep. Defaults to 10.

**Examples:**
```bash
# Keep the 10 most recent snapshots (default)
aye snap keep

# Keep only the 5 most recent snapshots
aye snap keep --num 5
```

### `aye snap cleanup`

Deletes all snapshots older than a specified number of days.
```bash
aye snap cleanup [OPTIONS]
```

**Options:**
- `--days, -d <INTEGER>`: The age in days. Snapshots older than this will be deleted. Defaults to 30.

**Examples:**
```bash
# Delete snapshots older than 30 days (default)
aye snap cleanup

# Delete snapshots older than one week
aye snap cleanup --days 7
```

## Interactive Chat Commands

These commands are available within the `aye chat` interactive session.

- `help`: Displays the list of available in-chat commands.
- `exit`, `quit`, `:q`: Exits the interactive chat session.
- `new`: Starts a new chat session, discarding the current conversation context.
- `history`: Shows the history of all file snapshots.
- `restore  `: Restores files from a snapshot. Same functionality as `aye snap restore`.
- `diff   `: Shows the differences between the current file and a snapshot, or between two snapshots.
- `keep [N]`: Keeps the `N` most recent snapshots. Same as `aye snap keep`.
- **Shell Commands**: If a command is not recognized as a chat command, Aye Chat attempts to execute it as a shell
command (e.g., `ls -la`, `git status`).
- **Prompt**: If the input is not a recognized chat or shell command, the entire line is sent as a prompt.