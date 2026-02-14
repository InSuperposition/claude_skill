# Context Management Deep Dive

Strategies for managing the Claude Code CLI context window to maximize session throughput and minimize wasted tokens.

## Auto-Compaction Mechanics

Claude Code automatically compresses conversation history when context approaches capacity:

- **Trigger point:** ~95% of the context window
- **Compression ratio:** Achieves ~50% reduction in token count
- **What's preserved:** Key decisions, code outputs, and recent context
- **What's lost:** Nuance in earlier messages, intermediate reasoning, exploration details

### Why Auto-Compaction Is Expensive

When auto-compaction fires, you've already paid for a nearly full context window. The compacted summary then becomes the new conversation start — meaning you pay again for the summarized content on every subsequent turn. This double-payment effect is why proactive management matters.

### Custom Compaction Instructions

Add a `compaction` section to your CLAUDE.md to guide what the compactor preserves:

```markdown
# Compaction Instructions
When compacting this conversation, always preserve:
- Current task objectives and acceptance criteria
- File paths that have been modified
- Decisions made and their rationale
- Any error messages or test failures being investigated
```

This steers the compactor toward preserving information you'll need to continue working.

## `/clear` vs `/compact` Decision Guide

| Situation | Use | Why |
|-----------|-----|-----|
| Switching to an unrelated task | `/clear` | No context to preserve — full reset is cheapest |
| Mid-task, context growing large | `/compact` | Preserves working state while reducing size |
| Context at ~70% capacity | `/compact` | Proactive compression preserves more than emergency |
| Context at ~90% capacity | `/compact` then consider `/clear` | Emergency compression — may lose important context |
| Finished a task, starting next related task | `/compact` | Carry forward relevant decisions, drop implementation noise |
| Finished a task, starting unrelated task | `/clear` | Clean slate. Use scratchpad files to bridge if needed |
| Debugging a persistent issue | Neither (yet) | Keep full context until you solve it — context is your ally here |

**Rule of thumb:** If the next task doesn't need to know what you just did → `/clear`. If it does → `/compact`.

## Subagent Architecture for Context Isolation

Subagents via the `Task` tool run in isolated context windows. They process their work separately and return only a summary to your main conversation.

### Key Subagent Types for Context Savings

| Subagent Type | Use For | Context Savings |
|---------------|---------|-----------------|
| `Explore` | File search, codebase navigation | High — raw file contents stay in subagent |
| `Plan` | Architecture design, implementation planning | Medium — returns plan summary only |
| `Bash` | Command execution, git operations | Medium — command output stays in subagent |
| `general-purpose` | Research, multi-step analysis | High — extensive exploration contained |

### When to Use Subagents vs Direct Tools

**Use subagents when:**

- Reading multiple files to answer a question (Explore agent)
- Searching across the codebase without knowing exact locations
- Running a sequence of commands where intermediate output isn't needed
- Task requires 3+ tool calls to complete

**Use direct tools when:**

- Reading a specific known file (use Read tool directly)
- Running a single command (use Bash directly)
- Making a targeted edit (use Edit directly)
- You need the full output in your main context for follow-up reasoning

### Subagent Pattern Example

Instead of reading 10 files to understand a module:

```
Direct approach: 10 file reads → ~50K tokens added to main context
Subagent approach: Task(Explore) → ~500 token summary returned
Savings: ~99% context reduction
```

## MCP Server Token Overhead

Each configured MCP server adds its tool schemas to every prompt sent to Claude. This is a hidden, per-turn cost.

### How It Works

- MCP servers register tools with Claude Code at startup
- Each tool's schema (name, description, parameters) is included in the system prompt
- More servers = larger system prompt = fewer tokens available for your conversation

### Measuring the Impact

A typical MCP server with 5-10 tools adds ~500-2,000 tokens per turn to your context. With 5 servers active, that's 2,500-10,000 tokens of overhead on every single API call.

### Mitigation Strategies

1. **Disable servers you're not using** — If you're not doing database work, disable your DB MCP server for this session
2. **Use project-scoped MCP configs** — Only enable servers relevant to the current project (`.mcp.json` in project root)
3. **Prefer fewer tools per server** — When building MCP servers, register only essential tools
4. **Audit periodically** — Run `claude mcp list` to see what's active and cull unused servers

## MCP Tool Search (Automatic Lazy Loading)

Claude Code can automatically reduce MCP tool overhead using Tool Search — a lazy-loading mechanism that avoids injecting all tool schemas into every prompt.

### How It Works

- **Trigger:** Activates automatically when total tool definitions exceed ~10K tokens
- **Mechanism:** Instead of loading all MCP tool schemas upfront, Claude Code creates a lightweight index of tool names and descriptions
- **Resolution:** When a tool is needed, only that tool's full schema is loaded on demand

### Impact

| Metric | Without Tool Search | With Tool Search | Reduction |
|--------|-------------------|-----------------|-----------|
| 7 MCP servers (~50 tools) | ~67K tokens/turn | ~10K tokens/turn | **85%** |
| 3 MCP servers (~20 tools) | ~20K tokens/turn | ~5K tokens/turn | **75%** |

### Usage

- **Enabled by default** when tool count exceeds the threshold — no configuration needed
- Check current status with `/context` to see tool token overhead
- Complements manual server management: disable unused servers for the best results, and Tool Search handles the rest

## Session Resumption

Claude Code provides built-in session continuity beyond the scratchpad pattern.

### Resume Commands

| Command | Behavior |
|---------|----------|
| `claude -c` | Continue the most recent session with full history |
| `claude -r` | Select from recent sessions interactively |

### Session Memory

Claude Code maintains continuous session summaries in the background. When you resume a session:

- Previous conversation context is restored automatically
- Key decisions and file modifications are preserved
- You can pick up where you left off without manual context restoration

### When to Use What

| Scenario | Approach |
|----------|----------|
| Interrupted mid-task, same day | `claude -c` — fastest resume |
| Returning to a task after hours/days | `claude -r` — pick the right session |
| Switching between multiple projects | `claude -r` — select project-specific session |
| Starting fresh but need past decisions | Scratchpad files — selective context restoration |

Session resumption and scratchpad files are complementary: resumption restores conversation flow, scratchpads restore curated project state.

## The Scratchpad Pattern

Offload persistent state to files instead of keeping it in conversation history.

### How It Works

1. At session start, write your plan to `plan.md`
2. As you work, update `progress.md` with completed steps and current state
3. After `/clear`, reference these files with `@plan.md` and `@progress.md` to restore context

### Why This Works

- Files don't consume context window space until explicitly referenced
- `@file` references load the current file contents — always up to date
- You control exactly what context is restored after a reset

### Recommended Scratchpad Files

| File | Contents |
|------|----------|
| `plan.md` | Session plan, task list, model assignments |
| `progress.md` | Completed tasks, current state, blockers |
| `decisions.md` | Key decisions and rationale (survives `/clear`) |
| `debug-notes.md` | Current investigation state, hypotheses, evidence |

### Best Practice

Update scratchpad files **before** running `/clear`. After clearing, start with:

```
@plan.md @progress.md — I'm resuming work. What's next?
```

## Session Continuity Across Resets

When you need to `/clear` but want to resume efficiently:

### Save-and-Resume Pattern

1. **Before `/clear`:**
   - Update `progress.md` with current state
   - Note any important decisions or context
   - Save any error messages or test output you'll need

2. **After `/clear`:**
   - Reference your scratchpad files: `@progress.md`
   - Provide a brief orientation: "Continuing work on [task]. See progress file for context."
   - Claude will read the files and resume with minimal re-exploration

### What to Save vs What to Discard

**Save:** Decisions, file paths modified, test results, error messages, current hypothesis
**Discard:** Exploration that led nowhere, superseded approaches, raw file contents (re-read if needed)

## CLAUDE.md Size Management

CLAUDE.md loads into every prompt as system context. Every line has a per-turn cost.

### Target: Under 200 Lines

- Lines after 200 may be truncated
- Every instruction competes for context space with your actual work

### Strategies for Keeping CLAUDE.md Lean

1. **Move deep references to linked files** — `CLAUDE.md` says "see docs/api-patterns.md for API conventions" instead of inlining 50 lines of patterns
2. **Use project-level CLAUDE.md** — Put project-specific instructions in the project's `.claude/CLAUDE.md`, not the global one
3. **Prune regularly** — Remove instructions for completed projects or deprecated conventions
4. **Be concise** — "Use Prettier for formatting" not "We use Prettier for formatting because it ensures consistent code style across the team and reduces bikeshedding in code reviews"
5. **Avoid duplication** — Don't repeat what's in `.editorconfig`, `tsconfig.json`, or other config files that Claude can read on demand

### Measuring Impact

CLAUDE.md tokens are paid on every turn. A 200-line CLAUDE.md ≈ ~800 tokens. Over a 50-turn session, that's ~40K input tokens ($0.20 on Opus, $0.12 on Sonnet, $0.04 on Haiku). Worth optimizing.
