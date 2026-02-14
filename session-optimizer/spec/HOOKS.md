# Claude Code Hooks

Hooks are shell commands that execute automatically at specific points in Claude Code's lifecycle. They automate repetitive session overhead and enforce project conventions without manual intervention.

> **Parent topic:** See `SESSION-THROUGHPUT.md` for other throughput strategies (worktrees, spec-driven development, prompt formatting, batch API).

## Hook Lifecycle

Hooks fire in this order during a session:

1. **`SessionStart`** — Fires once when a new session begins. Use for loading context, setting preferences.
2. **`UserPromptSubmit`** — Fires after user submits a prompt, before Claude processes it. Use for injecting context or transforming input.
3. **`PreToolUse`** — Fires before Claude executes a tool. Use for blocking, validating, or modifying tool calls.
4. **`PermissionRequest`** — Fires when Claude requests permission for a tool. Use for auto-approving or auto-denying specific operations.
5. **`PostToolUse`** — Fires after a tool completes. Use for post-processing, linting, formatting.
6. **`Stop`** — Fires before Claude's final response is delivered. Use for output validation.
7. **`SessionEnd`** — Fires when a session ends. Use for cleanup, logging, analytics.

## Matcher Semantics

The `matcher` field is a **regex pattern matched against the tool name**, not a file glob.

- `"Write|Edit"` — matches the `Write` or `Edit` tool
- `"Bash"` — matches the `Bash` tool
- `""` (empty string) — matches all tools / all events

**File-type filtering happens inside your hook script**, not in the matcher. The hook receives a JSON payload on stdin containing tool parameters (including `file_path`). Your script inspects this to decide whether to act.

```bash
# Inside a hook script — filter by file extension
FILE_PATH=$(echo "$STDIN_JSON" | jq -r '.tool_input.file_path // empty')
if [[ "$FILE_PATH" == *.md ]]; then
  # Act on markdown files
fi
```

## Configuration Locations

Hooks can be defined in three locations (checked in order, all apply):

| Location | Scope | Use Case |
|----------|-------|----------|
| `~/.claude/settings.json` | User (global) | Cross-project preferences |
| `.claude/settings.json` | Project (committed) | Team-wide conventions |
| `.claude/settings.local.json` | Project (gitignored) | Personal project preferences |

All matching hooks from all locations execute. They do not override each other.

## Examples

### SessionStart — Auto-Load Project Context

Inject project context at session start so Claude has immediate awareness without manual `@file` references.

```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "cat project-context.md"
      }]
    }]
  }
}
```

Hook output is injected as additional context into the session.

### PreToolUse — Block Writes to Protected Markdown

Prevent Claude from modifying critical documentation files like `LICENSE.md` or `CHANGELOG.md`.

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "bash -c 'FILE=$(echo \"$TOOL_INPUT\" | jq -r \".file_path // empty\"); case \"$FILE\" in */LICENSE.md|*/CHANGELOG.md) echo \"BLOCK: $FILE is protected\" >&2; exit 1;; esac'"
      }]
    }]
  }
}
```

A non-zero exit code blocks the tool call. The stderr message is shown to Claude as the reason.

### PostToolUse — Auto-Lint Markdown After Writes

Run a markdown linter automatically after any file write that touches `.md` files.

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "bash -c 'FILE=$(echo \"$TOOL_INPUT\" | jq -r \".file_path // empty\"); [[ \"$FILE\" == *.md ]] && npx markdownlint \"$FILE\" --fix 2>/dev/null || true'"
      }]
    }]
  }
}
```

> Post-tool hooks run after the tool succeeds. The `|| true` ensures lint failures don't break the session.

### UserPromptSubmit — Inject Docs Context

When the user's prompt mentions documentation, automatically inject relevant context.

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "bash -c 'PROMPT=$(echo \"$USER_PROMPT\" | tr \"[:upper:]\" \"[:lower:]\"); [[ \"$PROMPT\" == *doc* || \"$PROMPT\" == *readme* ]] && cat docs/CONTRIBUTING.md 2>/dev/null || true'"
      }]
    }]
  }
}
```

> Output from `UserPromptSubmit` hooks is appended as additional context to the prompt.

### Stop — Validate Markdown Output Format

Check that Claude's response follows expected formatting conventions before delivery.

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "bash -c 'RESPONSE=\"$CLAUDE_RESPONSE\"; if [[ \"$RESPONSE\" == *\"TODO\"* ]]; then echo \"Warning: Response contains unresolved TODOs\" >&2; fi'"
      }]
    }]
  }
}
```

> Stop hooks can warn but typically should not block (exit 0) to avoid disrupting the user's flow.

## High-Value Patterns

| Pattern | Hook Type | Benefit |
|---------|-----------|---------|
| Auto-load context | `SessionStart` | Eliminates manual `@file` at session start |
| Protect files | `PreToolUse` | Prevents accidental overwrites of critical files |
| Auto-format | `PostToolUse` | Saves a separate formatting step after every write |
| Context injection | `UserPromptSubmit` | Enriches prompts with relevant project context |
| Output validation | `Stop` | Catches common issues before they reach the user |
| Auto-approve safe tools | `PermissionRequest` | Reduces permission prompt fatigue for trusted operations |

## Tips

- **Keep hooks fast.** Every hook adds latency to the operation it wraps. Target <500ms per hook.
- **Use `|| true` liberally.** A failing hook can block Claude's workflow. Guard against missing files and tools.
- **Test hooks manually first.** Run the command in your terminal with sample input before adding it to settings.
- **Combine with CLAUDE.md.** Hooks enforce conventions mechanically; CLAUDE.md explains the reasoning. Both together are most effective.
