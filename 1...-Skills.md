Skills are a powerful feature that allows you to customize Aye Chat's behavior using repository-local Markdown files. They function as reusable "personas" or instruction sets that steer the AI for specific tasks (e.g., security review, documentation, architectural discussion). You can see the Aye Chat team's own [skill files on GitHub](https://github.com/acrotron/aye-chat/tree/main/skills). Feel free to steal them as starting points for your own skills.

[Read here](https://blog.ayechat.ai/blog/2026-02-22-skills/) to learn more about the benefits of using skills. 

## How to Create Skills

1.  **Create a Directory**: Make a `skills/` folder in your project root (or any parent directory).
    *   **Location**: You can place the `skills/` folder in your project root or any parent directory. Aye Chat searches upward from your current directory and uses the **first** `skills/` folder it finds.
    *   **Structure**: The scan is **flat** (non-recursive). Put your `.md` files directly inside `skills/`. Subdirectories are ignored.
    *   **Ignored Files**: Aye Chat respects `.gitignore` and `.ayeignore`. If your `skills/` folder or specific files inside it are ignored by git, they will not be loaded.
2.  **Add Files**: Create Markdown files inside it (e.g., `security.md`, `testing.md`). The filename (without extension) becomes the **Skill ID**.
3.  **Write Instructions**: Put prompt instructions inside the file. For example, `skills/discussion.md` might contain rules like "Do not modify files; only discuss architecture."

## How to Use Skills

Aye Chat automatically discovers skills and allows you to invoke them in your prompt:

*   **Explicit Invocation**:
    *   `skill:security` – Applies the `security.md` skill.
    *   `skills:testing,docs` – Applies multiple skills.

*   **Natural Language (Fuzzy Matching)**:
    *   If you type "refactor this **using the clean-code skill**" - Aye Chat detects the intent and applies `skills/clean-code.md` if it exists. However, this only works with **one** skill at a time.  If you need to apply multiple skills, see Explicit Invocation above. 

## Example

**File**: `skills/senior-dev.md`
```markdown
Act as a Senior Python Developer.
Prioritize readability and type safety.
Always suggest type hints for function arguments.
```

**Usage**:
```bash
(ツ» skill:senior-dev review my code
```