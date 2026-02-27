Aye Chat is a terminal-first AI coding assistant designed to integrate seamlessly into a developer's workflow. Its
features are built around providing intelligent code generation, safe file modifications, and a powerful, extensible
user experience directly in the command line.

## TL;DR

| Feature | Description / Purpose |
|---------|-----------------------|
| **Terminal‑native operation** | Runs directly in the CLI, no web/IDE overlay. Keeps developers in‑flow, eliminates context‑switching; fits DevOps, backend and Linux workflows. 
| **Automatic file modification (optimistic flow)** | Applies LLM‑generated changes immediately, then shows diffs for review/revert. | Faster iteration by reversing the classic edit‑review‑commit cycle; builds trust in AI suggestions. |
| **Automatic version snapshots** | Takes a local snapshot before every change; old snapshots are pruned automatically. |Guarantees safe rollback without manual Git steps, supporting the optimistic coding model. |
| **Diff & one‑command restore** | Built‑in diff view and `restore` command to revert any file instantly. | Provides a frictionless safety net, encouraging experimentation. |
| **Full‑context source inclusion** | Auto‑detects all relevant project files (mask overrides) so the LLM sees the whole codebase. Removes “file‑by‑file blindness”, enabling multi‑file reasoning and consistent refactors. |
| **RAG-powered context with corruption recovery** | Uses a vector database (ChromaDB) for semantic context retrieval. If the vector database is detected as corrupt, Aye automatically quarantines it and rebuilds from scratch. Zero manual intervention required.|
| **Repo-level AI instructions (Skills & AGENTS.md)** | Aye Chat automatically enriches the system prompt with repo-local standing instructions from two complementary sources: **AGENTS.md** (team-wide rules) and a **Skills directory** (reusable, invocable instruction files).|
| **`.gitignore` + `.ayeignore` privacy boundaries** | Respects ignore files recursively to exclude sensitive/irrelevant files from context. Enhances privacy, compliance and developer confidence in what is sent to the model. |
| **Plugin architecture** | Core is lightweight; features like shell execution, file detection, diff, autocompletion are plugins. | Enables modular growth, community contributions and rapid feature evolution. |
| **Open‑foundation** | Source code publicly available. Drives transparency, community‑driven adoption and ecosystem longevity. |
| **Shell command execution plugin** | Allows safe shell commands to be run from the chat. Bridges natural‑language interaction with powerful CLI automation. |
| **Web client with cross‑session sync** | Start a conversation in the CLI and continue it in the web UI (and vice‑versa). Provides flexibility for visual review or extended discussions outside the terminal. |
| **File auto‑detection plugin** | Dynamically discovers modified/relevant files for context. Keeps project scope accurate without manual file lists. |
| **Command & file tab completer plugin** | Intelligent autocompletion for commands and file paths. Improves usability and reduces typing overhead in the terminal. |
| **Community & extensibility orientation** | Architecture encourages plugin sharing and open contributions. Creates network effects – community fuels feature expansion and broader adoption. |

*All features are designed to keep you in the terminal, streamline code changes, and provide a safe, extensible AI‑assisted development experience.*


## Terminal‑native operation
Aye runs directly in the command‑line interface, eliminating any web or IDE overlay. This keeps developers in their existing workflow, avoids context‑switching, and aligns naturally with DevOps, backend, and Linux tooling.

## Automatic file modification (optimistic flow)
When a prompt is issued, Aye applies the suggested code changes immediately and then presents a diff for review. Users can revert if needed, reversing the traditional edit‑review‑commit cycle and enabling faster, trust‑based iteration.

## Automatic version snapshots
Every change triggers a local snapshot before the file is altered. Snapshots are auto‑pruned to prevent clutter, providing a safe rollback mechanism without manual Git commands and supporting the optimistic coding model.

## Diff & one‑command restore
Built‑in diff visualization and a single `restore` command let users instantly view changes and revert any file to a previous state, giving a frictionless safety net for experimentation.

## Full‑context source inclusion
The tool automatically discovers all relevant project files (with mask overrides) so the LLM sees the complete codebase, removing “file‑by‑file blindness” and enabling coherent multi‑file refactors.

## Repo-level AI instructions (Skills & AGENTS.md)
Aye Chat enriches the system prompt with repo-local instructions from two complementary, additive sources: a single `AGENTS.md` file for persistent, team-wide conventions that apply automatically to every prompt, and a `skills/` directory containing reusable instruction sets that are selectively invoked by the user. The combined content from both sources allows for a powerful mix of standing orders and on-demand behavioral modifications for commands.

## RAG-powered context with automatic corruption recovery
For larger projects, Aye uses a ChromaDB vector database for semantic context retrieval so the most relevant code is always included in the prompt. Indexing happens in two phases: a fast coarse pass (one chunk per file) runs immediately, followed by a background AST-based refinement pass that produces finer-grained, higher-quality chunks. Indexing runs in a background thread and never blocks the REPL. If ChromaDB data corruption is detected at startup, Aye automatically quarantines the corrupt database, invalidates the hash index, and rebuilds from scratch. No manual intervention or data loss occurs.

## `.gitignore` + `.ayeignore` privacy boundaries
Ignore rules are respected recursively, preventing sensitive or irrelevant files from being sent to the model. This builds developer trust and eases compliance.

## Plugin architecture
Core functionality is lightweight; features such as shell execution, file detection, diff handling, and autocompletion are implemented as plugins. This modularity encourages external contributions and rapid feature evolution.

## Open‑source foundation
The source code is publicly available, fostering transparency, community‑driven plugins, and long‑term ecosystem growth.

## Shell command execution plugin
Allows safe execution of shell commands directly from the chat session, bridging natural‑language interaction with powerful CLI automation.

## Web client with cross‑session sync
Conversations started in the terminal can be continued in a web UI (and vice‑versa), offering flexibility for visual review or extended discussions outside the CLI.

## File auto‑detection plugin
Dynamically identifies modified or relevant source files and feeds them into the context system, keeping the project scope accurate without manual file lists.

## Command & file tab completer plugin
Provides intelligent autocompletion for commands and file paths, reducing typing effort and improving usability in the REPL.

## Community & extensibility orientation
The architecture is designed to encourage plugin sharing and open contributions, creating network effects where the community drives feature expansion and adoption.

