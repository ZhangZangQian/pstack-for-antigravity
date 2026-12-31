# pstack (Antigravity Plugin)

`pstack` is installed at `~/.gemini/config/plugins/pstack`.

- Before following any `pstack` skill (`/poteto-mode`, `/poteto-help`, `/setup-pstack`, `/arena`, `/swarm`, `/interrogate`, `/no-comments`, `/architect`, `/tdd`, etc.), read `~/.gemini/config/plugins/pstack/docs/harness/antigravity.md` once per session. It maps Cursor tool names, subagent fields, paths, and model slugs to Antigravity.
- The 24 leaf principle files are stored in `~/.gemini/config/plugins/pstack/principles/principle-<name>/SKILL.md` (not inside `skills/`) to keep the top-level skill catalog compact. Read the relevant leaf file whenever you apply a principle.
- Per-role Antigravity model settings live in `~/.gemini/config/plugins/pstack/rules/pstack-models.md`. Never pass Cursor model slugs (`claude-opus-*`, `claude-fable-*`, `gemini-4-neon-*`, etc.) to `invoke_subagent`.
- `pstack`'s `swarm` skill maps to parallel `invoke_subagent` (or `run_workflow`) workers. Do **not** call Antigravity's native `swarm` board tool unless the user explicitly invoked a native `/swarm` board session.
