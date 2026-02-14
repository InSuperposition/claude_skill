---
name: session-optimizer
description: Use when starting a Claude Code session, choosing between Opus/Sonnet/Haiku, running low on Pro plan usage, context window nearing capacity, or planning how to sequence tasks for maximum throughput in a 5-hour rolling window
---

# Session Window Optimizer

## Overview

Maximize Claude Code (CLI) throughput within the Pro plan's usage limits. This skill provides model-aware guidance on task routing, context window management, and token budgeting across the 5-hour rolling window.

**Core principle:** Treat tokens as a budget — spend Opus on judgment, Sonnet on implementation, Haiku on mechanical tasks.

## Core Philosophy

- **Tokens are currency.** Every prompt costs from a finite 5-hour budget (~45K output tokens, community-estimated). Spend deliberately.
- **Match model to task.** Opus for architecture/debugging, Sonnet for feature work, Haiku for boilerplate/exploration — mismatches waste budget or quality.
- **Preserve context aggressively.** A bloated context window means auto-compaction, lost nuance, and repeated explanations. Proactive management beats recovery.
- **Tune effort per task.** The `effort` parameter (`low`/`medium`/`high`/`max`) controls thinking depth and token spend — use `low` for mechanical work, `max` only for critical decisions.
- **Plan the session, not just the task.** Sequence work to minimize context resets and maximize model-appropriate batching.

## Model Selection Matrix

| Task Type | Model | Rationale |
|-----------|-------|-----------|
| Architecture & design decisions | Opus 4.6 | Deep reasoning, cross-system analysis |
| Complex debugging (multi-file) | Opus 4.6 | Root-cause tracing across abstractions |
| Feature implementation | Sonnet 4.5 | Best cost/quality balance for code generation |
| Refactoring & migration | Sonnet 4.5 | Pattern recognition + reliable code output |
| Code review | Sonnet 4.5 | Good judgment at moderate cost |
| Writing tests | Sonnet 4.5 | Systematic coverage, handles edge cases |
| Boilerplate & scaffolding | Haiku 4.5 | Fast, cheap — quality sufficient for templates |
| File exploration & search | Haiku 4.5 | Subagent-friendly, minimal reasoning needed |
| Documentation & comments | Haiku 4.5 | Prose generation at 5x lower cost |
| Quick Q&A / lookups | Haiku 4.5 | Sub-second responses, trivial token cost |

> **Deep dive:** See `spec/MODEL-SELECTION.md` for capability profiles, thinking budgets, speed benchmarks, and extended context pricing.

## Token Cost Reference

| Model | Input (per MTok) | Output (per MTok) | Relative Cost |
|-------|-------------------|-------------------|---------------|
| Opus 4.6 | $5 | $25 | 5x (baseline) |
| Sonnet 4.5 | $3 | $15 | 3x |
| Haiku 4.5 | $1 | $5 | 1x |

**Long context (>200K input tokens):** Opus input doubles to $10/MTok, output rises to $37.50/MTok. Sonnet: $6/$22.50.

**Extended thinking tokens** are billed as output tokens at the model's standard output rate.

## Session Planning Workflow

1. **Assess** — List all tasks for the session. Estimate complexity (trivial / moderate / complex).
2. **Categorize** — Assign each task a model tier using the selection matrix above.
3. **Order strategically** — Group same-model tasks together. Do Opus-heavy work first (freshest context). End with Haiku tasks.
4. **Set clear points** — Plan `/clear` between unrelated task groups to reset context. Use `/compact` mid-task when context grows but continuity matters.
5. **Monitor usage** — Watch for auto-compaction warnings (~95% capacity). If usage is running high, downshift remaining tasks to a cheaper model or defer to next window.

## Context Management Strategies

Ranked by impact (highest first):

1. **`/clear` between unrelated tasks** — Full context reset. Zero carryover cost. Use whenever switching problem domains.
2. **Delegate to subagents** — Exploration, search, and research via `Task` tool run in isolated context. Results return as a summary, not raw content.
3. **Keep CLAUDE.md lean** — Every line loads into every prompt. Target <200 lines. Move deep references to linked files.
4. **`/compact` at ~70% capacity** — Proactive compression before auto-compaction. Preserves more context than the emergency 95% trigger.
5. **Enable MCP Tool Search** — When tool definitions exceed ~10K tokens, Tool Search lazy-loads schemas on demand (85% reduction). Enabled by default; check with `/context`.
6. **Disable unused MCP servers** — Each server's tool schemas are injected into every prompt. Fewer servers = smaller baseline context.
7. **Use scratchpad files** — Offload plans, progress, and decisions to `plan.md` / `progress.md` instead of keeping them in conversation history.

> **Deep dive:** See `spec/CONTEXT-MANAGEMENT.md` for auto-compaction mechanics, subagent patterns, MCP overhead, and session continuity techniques.
> **Deep dive:** See `spec/SESSION-THROUGHPUT.md` for worktrees, spec-driven development, prompt formatting, and batch API strategies.
> **Deep dive:** See `spec/HOOKS.md` for hook lifecycle, matcher semantics, configuration locations, and automation examples.

## When to Use

- Starting a new Claude Code session and want to plan token spend
- Deciding which model to use for a specific task
- Context window nearing capacity (auto-compaction warnings)
- Running low on Pro plan usage in the current 5-hour window
- Switching between task types mid-session
- Noticing slow responses (possible context bloat)

## Quick Start

**Scenario 1: Starting a 2-hour coding session**
> Plan: 1 architecture decision (Opus), 3 feature implementations (Sonnet), test writing (Sonnet). Start with Opus for design, `/clear`, switch to Sonnet for implementation, use subagents for file exploration.

**Scenario 2: Context window warning at 80%**
> Action: Run `/compact` now. Offload current progress to `progress.md`. If task is nearly done, finish it. If not, `/clear` and resume with `@progress.md` to restore context from file.

**Scenario 3: Tuning effort for a mixed workload**
> Plan: Set effort `max` for the architecture review (Opus), `high` for feature implementation (Sonnet), `low` for subagent exploration (Haiku). This cuts thinking tokens by ~40% vs. running everything at `high`.

**Scenario 4: 60% through your ~5-hour window with heavy tasks remaining**
> Action: Downshift remaining tasks — use Sonnet instead of Opus where possible. Delegate exploration to Haiku subagents. Defer non-critical work to the next window.

## Output Format

When applying this skill, produce:

- **Model assessment**: Which model for the current task and why
- **Budget status**: Approximate usage level (low / moderate / high / critical)
- **Recommended action**: Specific next step (`/clear`, `/compact`, switch model, delegate to subagent)
- **Task routing**: If multiple tasks remain, the recommended sequence and model assignments

## Priority Hierarchy

1. **Token efficiency** — Don't waste budget on over-powered models for simple tasks
2. **Model-task alignment** — Right model for the reasoning depth required
3. **Context preservation** — Proactive management over emergency recovery
4. **Session throughput** — Maximize completed tasks per window
