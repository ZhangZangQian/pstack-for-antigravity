# pstack in Antigravity

pstack skills use Cursor names. In Antigravity, read this file once per session before following any pstack skill, then map every Cursor name with the tables below.

`<pstack>` means `~/.gemini/config/plugins/pstack` (`%USERPROFILE%\.gemini\config\plugins\pstack` on Windows).

If a Cursor field has no Antigravity equivalent, drop it and note that in one line. Never pass a field or value that an Antigravity tool schema rejects.

## Tools

| Cursor | Antigravity |
| --- | --- |
| `Task` | `invoke_subagent` (runs in the background and wakes you automatically when done; never poll) |
| `AskQuestion` | `ask_question` |
| Open a todolist, or copy steps into the todolist tool | `update_steps` (and `update_focus` for concise live status) |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` `<pstack>/skills/<name>/SKILL.md` and follow it |
| Read a leaf **principle-\<title\>** skill | `read_file` `<pstack>/principles/principle-<title>/SKILL.md` (moved out of `skills/` to keep the top-level skill catalog compact) |
| `Grep`, `Glob` | `run_command` with Windows PowerShell (`Get-ChildItem`, `Select-String`) or `rg` if installed |
| `control-ui` (from `cursor-team-kit`) | `invoke_subagent` with `TypeName: "browser"` and `Model: "flash"` (default) |
| `control-cli` (from `cursor-team-kit`) | `run_command` |
| `/deslop` (from `cursor-team-kit`) | Perform a diff cleanup pass applying `principle-laziness-protocol`, `/no-comments`, and `/unslop` |
| `skills/swarm/SKILL.md` fan-out | Fan out parallel workers with `invoke_subagent` (or `run_workflow` for large scripted fan-outs). **Never** call Antigravity's native `swarm` board tool unless the user explicitly invoked a native `/swarm` board session. |

## Subagent fields

| Cursor | Antigravity |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` |
| `subagent_type: "poteto-agent"` | `TypeName: "poteto-agent"` |
| `subagent_type: "comment-sicko"` | `TypeName: "comment-sicko"` |
| `readonly: true` | `TypeName: "research"` |
| `readonly: false` | `TypeName: "self"` |
| `environment: "cloud"` | `Workspace: "branch"` (or `"share"`) when inside a git workspace; otherwise assign an explicit isolated output directory or worktree |
| `environment: "local"` | `Workspace: "inherit"` |
| `cloud_base_branch: <b>` | Instruct the subagent in `Prompt` to check out `<b>` first |
| `run_in_background: true` | Omit (`invoke_subagent` runs in the background by default) |
| `resume` | Call `send_message` with the existing subagent's `conversationId` only when reusing costly state; otherwise spawn a fresh `invoke_subagent` |
| `file_attachments` | List the absolute file paths inside `Prompt` |
| *(no Cursor equivalent)* | `Role` (required by `invoke_subagent`): concise 2-5 word job title, e.g., `"Bug Fix Worker"` or `"Arena Candidate 1"` |

## Models

Never pass Cursor model slugs (`claude-opus-*`, `claude-fable-*`, `gemini-4-neon-*`, `grok-*`, `gpt-*`) to `invoke_subagent`.

Per-role Antigravity model choices live in `<pstack>/rules/pstack-models.md` (loaded automatically into context while this plugin is enabled). If a line is missing, fall back to the defaults below.

| Cursor / pstack role or slug | Antigravity `Model` |
| --- | --- |
| Heavy code, architecture, judgment, prose (`claude-opus-*-xhigh*`, `claude-fable-*`, `gemini-4-neon-xhigh`) | `"pro"` (or `"inherit"`) |
| Routine, mechanical, verification workers (`claude-opus-*-high-fast`, `swarm workers`) | `"flash"` |
| Trivial, high-volume tasks (`*-medium*`, `*-low*`) | `"flash_lite"` |
| `auto` or `inherit-parent` | `"inherit"` (or omit `Model`) |
| `pstack-models.mdc` (`~/.cursor/rules/pstack-models.mdc`) | `<pstack>/rules/pstack-models.md` |

### Cross-vendor panels (`arena` and `interrogate`)

Antigravity subagents run on Antigravity model tiers (`inherit`, `pro`, `flash`, `flash_lite`) rather than separate Claude/Gemini vendor APIs. When running `arena` or `interrogate`:

- Spawn one fresh independent subagent per entry in `arena runners` / `interrogate reviewers` from `<pstack>/rules/pstack-models.md`.
- For `arena cross-judge pool`, spawn one fresh independent `research` (or `self`) judge subagent and note once that cross-vendor isolation is replaced by independent fresh-context judging.

## `setup-pstack` in Antigravity

When executing `/setup-pstack`:

1. **Detect**: Use the documented `invoke_subagent` `Model` tiers (`inherit`, `pro`, `flash`, `flash_lite`) plus any explicit schema option the user requests.
2. **Budget mapping**:
   - `large`: heavy roles `pro`, workers `flash`, 3-seat panels `pro, pro, flash`, judge pool `pro, inherit`.
   - `medium`: heavy roles `inherit`, workers `flash`, 2-seat panels `pro, flash`, judge pool `pro, inherit`.
   - `small`: heavy roles `flash`, workers `flash_lite`, 2-seat panels `flash, flash`, judge pool `flash, inherit`.
3. **Write**: Overwrite `<pstack>/rules/pstack-models.md` with `trigger: always_on` frontmatter, the `# budget:` line, and one line per role so re-runs stay idempotent.

## Paths

| Cursor | Antigravity |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.gemini/config/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.gemini/config/plugins/`, `plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rules | `.agents/rules/*.md`, `AGENTS.md`, or `GEMINI.md` (pstack model rule: `<pstack>/rules/pstack-models.md`) |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when present locally |
| `~/.cursor/projects/<slug>/agent-transcripts/` | `<appDataDir>\brain\<conversation-id>\.system_generated\logs\transcript.jsonl` (and `transcript_full.jsonl` for truncated lines). For history-mining skills (`automate-me`, `recall`, `correct`), scan `~/.gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl` (`%USERPROFILE%\.gemini\antigravity\brain\*\.system_generated\logs\transcript.jsonl` on Windows). |
| POSIX shell commands (`&&`, `rm -rf`, `grep`, `head`, `tail`) | On Windows PowerShell 5.1, use `;` + `$LASTEXITCODE` and PowerShell cmdlets (`Get-ChildItem`, `Select-String`, `Remove-Item`). |

## Cursor-only features

When a step requires a Cursor-only feature, emit one line: `Skipped in Antigravity: <step>. <reason>.` and continue without stopping or retrying. Leave a placeholder if a later step references its output.

| Cursor | Antigravity |
| --- | --- |
| Cursor Automations (`automations/benny`, `update_state`, `api2.cursor.sh/automations`, `SendToUser`) | Skip with the one-line note. For recurring tasks, suggest `/schedule`. |
| Bugbot trigger/config | Skip starting or configuring Bugbot. Triage existing PR review comments via `gh` normally. |
| Cursor Cloud Agent dashboard status | Skip with the one-line note. Use `Workspace: "branch"` / `"share"` for isolated execution. |
| Built-in PR tool | Use `gh` CLI (not a skip). |
| Cursor `/loop` and Custom Mode (`Alt+Enter`) | Suggest Antigravity `/goal` (long-running thorough execution) or `/schedule` (timers/cron). |
