This page provides a comprehensive reference for all commands available in the Aye Chat command-line interface.

## Global Options

These options can be used with the main `aye` command.

### aye --help

Displays the help message.
```bash
aye --help
```

### aye --version

Displays the installed version of Aye Chat and exits.
```bash
aye --version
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

## Staring a Chat Session

### aye chat

This command starts an interactive chat session. In this mode, Aye Chat has context of your local source files and you can
have an ongoing conversation.

```bash
aye chat [OPTIONS]
```

**Options:**
- `--root, -r <PATH>`: Specifies the root directory of your project. If not provided, the current working directory is
used.
- `--include, -i <MASK>`: A comma-separated list of file patterns (e.g., `"*.py,*.js"`) to include as context. If not
provided, the tool will auto-detect the most common file types in the project.

**Examples:**
```bash
# Start a chat in the current directory with auto-detected files
aye chat

# Start a chat targeting the 'src' directory
aye chat --root ./src

# Start a chat for JavaScript and Python files
aye chat --include "*.js,*.py"
```

## Interactive Chat Commands

### How Input is Processed

Aye Chat processes your input in a specific order of priority:
1.  **Built-in Commands**: Special commands native to Aye Chat (e.g., `restore`, `model`).
2.  **Shell Commands**: Any valid system command that can be found in your `PATH` (e.g., `ls`, `git`, `pytest`).
3.  **AI Prompts**: If the input is not a built-in or shell command, it is treated as a prompt for the AI.

### Command Summary

| Command | Description | Example |
|---|---|---|
| `(any text)` | Send a prompt to the AI. | `refactor this to use dependency injection` |
| `ls`, `git`, `pytest`, `vim` | Run any shell command, including interactive ones. | `pytest --failed-first` |
|`!`| Force shell execution | `!echo hello` |
| `shellcap[mode]` | Set the shell output capture to send to the LLM (`none`, `fail`, or `all`) |`shellcap fail`|
| `help` | Show the list of available commands. | `help` |
| `new` | Start a new, clean chat session. | `new` |
| `exit`, `quit`, `:q` | Exit the chat session. | `exit` |
| `model [number]` | List available models or select a new one. | `model 3` |
| `history` | List all AI-driven changes (snapshots). | `history` |
| `diff <file> [s1] [s2]` | See changes made to a file. | `diff main.py` |
| `autodiff [on/off]` | Toggle automatic diff display after LLM file updates (off by default). | `autodiff on`|
| `restore/undo [id] [file]` | Revert changes from a snapshot. | `restore 001 main.py`/`undo 001` |
| `keep [N]` | Prune snapshots, keeping the `N` most recent. | `keep 5` |
| `@<files>: <prompt>` | Provide specific file context for a prompt. | `@src/*.py: find bugs` |
| `printraw`, `raw` | See LLM raw text response | `raw`|
| `verbose [on/off]` | Toggle verbose logging. | `verbose on` |
| `completion [style]` | Set the autocompletion style (`readline` or `multi`). | `completion multi` |

---

### Detailed Command Explanations

#### Core Interaction

AI Prompt
Any text that is not recognized as a built-in or shell command is sent to the AI as a prompt. Aye Chat automatically includes relevant files from your project as context.

```bash
(ツ» refactor the user authentication logic in auth.py
```

---

#### Shell Commands
Run any valid shell command directly. Aye Chat intelligently handles both non-interactive commands (like `ls`, `cat`, `pytest`) and interactive commands (like `vim`, `nano`, `top`).

- **Non-Interactive**: Output is captured and displayed in the chat.
- **Interactive**: The terminal is temporarily handed over to the command. When you exit, you return to the chat.

```bash
(ツ» pytest
(ツ» git status
(ツ» vim src/main.py
```

`!`
Adding "!" before a command will force it to run as a shell command, bypassing the LLM. Useful for commands that might conflict with Aye Chat's built-ins or commands that are not found in the standard system. NOTE: Most valid shell commands will run as shell commands without having to add "!" as seen above.

```bash
(ツ» `!echo hello`
```

`shellcap[none/fail/all]`
Configures how Aye Chat automatically captures shell command output to include it in the next AI prompt. This feature streamlines debugging by providing the AI with the context of command failures without manual copy-pasting.
- `none` (Default): Disables shell output capture entirely. No command output will ever be attached to an AI prompt.
- `fail`: This is the recommended mode for most debugging workflows. It captures the output only from commands that **fail** (i.e., exit with a non-zero status code or produce an execution error).
- `all`: Captures the output from **every** shell command, regardless of whether it succeeded or failed. This can be useful for documenting a series of steps or asking the AI to analyze the output of a successful command.

To see the current mode:
```bash
(ツ» shellcap
```

To change the mode:
```bash
(ツ» shellcap fail
Shell capture set to 'fail' (only failing commands)
```

---

#### Session Management

`new`
Starts a fresh chat session. This clears the conversation history and is useful when you want to change topics without the previous context influencing the AI.

```bash
(ツ» new
✅ New chat session started.
```

`model [number]`
- Running `model` by itself lists all available AI models with a corresponding number.
- Running `model <number>` selects a new model for the current and future sessions.

```bash
(ツ» model
1. Google: Gemini 2.5 Pro
2. OpenAI: GPT-5.1-Codex
(ツ» model 2
✅ Model set to OpenAI: GPT-5.1-Codex
```

`exit`, `quit`, `:q`, `Ctrl+D`

Exits the Aye Chat session. You may be prompted for feedback before the application closes.

---

#### File & Context Management

`@<files>: <prompt>`
Includes specific files in the prompt's context, overriding the automatic RAG-based context retrieval. This is useful for focusing the AI's attention on particular files.

- Supports wildcards (`*`).
- Separate multiple files with commas.

```bash
(ツ» @src/api/*.js: refactor these endpoints to be async
(ツ» @main.py, utils.py: explain the interaction between these files
```

**NOTE: The `@<file>` command will NOT respect .gitignore or .ayeignore.  If you `@<file>` a file it will go to the LLM. 

---

#### Response Management

`printraw`/`raw`
Reprints the **last assistant response** as **plain, unformatted text** wrapped in simple delimiter lines for easier copy/paste and search.

```bash
(ツ» printraw

--- RAW BEGIN ---
<plain text content>
--- RAW END ---
```
---

#### Change History & Snapshots

`history`
Displays a list of all snapshots created by AI-driven file changes. Each entry includes an ordinal ID, the prompt that triggered it, and the files that were modified.

```bash
(ツ» history
002 (add a docstring to the hello_world function) tutorial_example.py
001 (Initial commit) main.py, utils.py
```

`diff <file> [snapshot_id_1] [snapshot_id_2]`
Shows the differences between file versions.
- `diff <file>`: Compares the current file with its most recent snapshot.
- `diff <file> <snapshot_id_1>`: Compares the current file with a specific snapshot version.
- `diff <file> <snapshot_id_1> <snapshot_id_2>`: Compares two different snapshot versions of a file.

`autodiff`
Controls whether Aye Chat automatically displays a diff for every file modified by an LLM response, immediately after changes are written. With autodiff enabled, a diff is printed right after each batch of AI-applied changes — without needing to run diff <file> manually.

```
(ツ» autodiff on
(ツ» autodiff off
```

**When `autodiff=off` (default):**
- LLM response summary is printed.
- Files are written via the optimistic workflow.
- "Files updated" message is shown.
- User can manually inspect changes with `diff <file>`.

**When `autodiff=on`:**
1. LLM response summary is printed.
2. Snapshot is created and files are written.
3. "Files updated" message is shown.
4. **Diffs are automatically printed for each written file**, with a clear header separating them from normal output.

Only files actually written (after ignore/strict-mode filtering) are diffed.

`restore` or `undo`
Reverts file changes made by the AI.
- `restore`: Reverts all files from the most recent change batch.
- `restore <ordinal>`: Reverts all files from a specific snapshot batch.
- `restore <file>`: Reverts a single file to its state in the most recent snapshot containing it.
- `restore <ordinal> <file>`: Reverts a single file to its state from a specific snapshot.

```bash
(ツ» restore 002 main.py
✅ File 'main.py' restored to 002
```

`keep [N]`
Prunes old snapshots, keeping only the `N` most recent ones. If `N` is not specified, it defaults to 10.

```bash
(ツ» keep 5
✅ 8 snapshots pruned. 5 most recent kept.
```

---

#### Configuration & Help

`help`
Displays the in-chat help message listing common commands.

`verbose [on/off]`
 Toggles verbose mode. When `on`, Aye Chat provides more detailed output about its operations, such as which files are being included in the context.

`completion [readline/multi]`
Switches the style of the tab-completion UI.
- `readline` (default): Traditional single-line completion.
- `multi`: Shows a grid of possible completions as you type.

---

## Command-Line Invocations (EXPERIMENTAL)

Implementation of commands in these section is still underway. As such, they may behave unpredictably.

### Snapshot Management (`aye snap`)

**This feature is experimental at this time**

Commands for creating, restoring, and managing file snapshots. Snapshots are created automatically before any
suggested changes are applied.

#### `aye snap history`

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

#### `aye snap show`

Prints the full content of a specific file from a specific snapshot.
```bash
(ツ» aye snap show <FILE> <ORDINAL>
```

**Arguments:**
- `<FILE>` (Required): The file whose snapshot content you want to view.
- `<ORDINAL>` (Required): The ordinal ID of the snapshot (e.g., `001`).

**Example:**
```bash
(ツ» aye snap show src/main.py 001
```

#### `aye snap restore`

Restores files from a snapshot, overwriting the current versions.
```bash
(ツ» aye snap restore [ORDINAL] [FILE_NAME]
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

#### `aye snap keep`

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

#### `aye snap cleanup`

Deletes all snapshots older than a specified number of days.
```bash
(ツ» aye snap cleanup [OPTIONS]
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

### Configuration (EXPERIMENTAL)

#### `aye config`

**This feature is experimental at this time**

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

