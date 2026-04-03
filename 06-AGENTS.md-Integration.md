Aye Chat can automatically prepend repository guidelines to every AI prompt by loading the nearest **AGENTS.md** file. Use this feature to encode team conventions, review checklists, coding styles, or architecture rules so the assistant follows them without reminders. 

## How discovery works
1. **Current repo root first**: `./.aye/AGENTS.md` (highest priority).
2. **Then project root**: `AGENTS.md`, followed by `.aye/AGENTS.md`.
3. **Walk upward**: Continue toward the filesystem root, checking each ancestor directory for `.aye/AGENTS.md` first, then `AGENTS.md`.
4. **First match wins**: Scanning stops at the first readable file. Others are ignored.

## Authoring guidelines
- Keep it short (1–2 screens). Think checklists, not essays.
- Markdown supported, including headers, lists, and code fences.
- Avoid adding items like secrets/tokens or PII—content wikl be sent to the model.
- Update it whenever team practices change; Aye Chat picks up edits automatically next run.

### Example
```markdown
## Team Rules
1. Always write tests for new endpoints.
2. Prefer functional React components.
3. Document public functions with docstrings.

## Architecture Notes
- Services live in `src/services/`.
- Shared DTOs in `src/types/`.
```
** For additional examples see https://agents.md/#examples.

## Troubleshooting
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| “No AGENTS.md found” in verbose log | File missing or outside discovery path | Place it in repo root or `.aye/` folder |
| Wrong instructions loaded | Another file higher in priority exists | Remove/rename the higher-priority file or adjust directory |
| Instructions ignored | Content too long or empty | Keep concise; ensure file has readable UTF-8 text |
| File not detected | Inside ignored path (`node_modules`, etc.) | Move file outside ignored directories |

## FAQ
- **Can multiple AGENTS.md files coexist?**
Only the highest-priority one is used per run.
- **How should I manage per-subproject rules?** 
Place dedicated files inside each subproject root; change directories before starting Aye Chat.
- **How can I apply temporary overrides?** 
Edit the relevant AGENTS.md file; the change applies immediately for new sessions.

