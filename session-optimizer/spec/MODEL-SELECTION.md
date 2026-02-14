# Model Selection Deep Dive

Detailed capability profiles and selection guidance for Claude Code CLI model routing.

## Model Capability Profiles

### Claude Opus 4.6

- **Reasoning depth:** Highest. Excels at multi-step logic, architectural tradeoff analysis, and cross-file root-cause tracing.
- **Speed:** Slowest of the three. Extended thinking adds latency proportional to problem complexity.
- **Cost:** $5/$25 per MTok (input/output). 5x Haiku's cost.
- **Context window:** 200K standard, 1M beta (tier 4+).
- **Best for:** Problems where getting the answer wrong costs more than the tokens spent getting it right.

### Claude Sonnet 4.5

- **Reasoning depth:** Strong. Handles complex implementation, refactoring, and code review reliably.
- **Speed:** ~2x faster than Opus for typical coding tasks. Good balance of throughput and quality.
- **Cost:** $3/$15 per MTok. The efficiency sweet spot.
- **Context window:** 200K standard, 1M beta (tier 4+).
- **Best for:** The default choice. Use unless the task clearly demands Opus reasoning or only needs Haiku speed.

### Claude Haiku 4.5

- **Reasoning depth:** Adequate for straightforward tasks. May miss subtle issues in complex code.
- **Speed:** Fastest. ~2x faster than Sonnet, ~4x faster than Opus.
- **Cost:** $1/$5 per MTok. Cheapest option.
- **Context window:** 200K standard.
- **Best for:** High-volume, low-complexity tasks. Subagent work. Anything where speed matters more than depth.

## When Opus Reasoning Is Measurably Better

Opus outperforms Sonnet when the task requires:

- **Multi-hop reasoning** — Tracing a bug across 4+ files or abstraction layers
- **Architectural decisions** — Evaluating tradeoffs with long-term consequences (e.g., choosing a state management pattern)
- **Ambiguous requirements** — Interpreting vague specs into concrete implementation plans
- **Novel problem solving** — Tasks without clear patterns to follow
- **Cross-system integration** — Understanding how changes propagate across service boundaries

### When Opus Is Overkill

- Writing a function with a clear spec → Sonnet
- Adding a REST endpoint following existing patterns → Sonnet
- Generating test cases for known behavior → Sonnet
- Renaming variables, reformatting code → Haiku
- Creating config files or boilerplate → Haiku

**Rule of thumb:** If you can describe the exact output you want in <3 sentences, Sonnet or Haiku will do.

## Speed Comparison

Approximate output speeds for typical Claude Code tasks (varies by load):

| Model | Relative Speed | Typical Use Feel |
|-------|----------------|------------------|
| Haiku 4.5 | ~4x baseline | Near-instant for short responses |
| Sonnet 4.5 | ~2x baseline | Comfortable interactive speed |
| Opus 4.6 | 1x baseline | Noticeable wait on complex tasks |

**Fast mode (Opus 4.6):** Research preview. Same model, faster output at 6x standard pricing ($30/$150 per MTok). Only worth it for time-critical Opus tasks where the reasoning quality cannot be sacrificed.

## Extended Context Pricing (1M Tokens)

When exceeding 200K input tokens, pricing shifts:

| Model | Standard Input | Extended Input | Standard Output | Extended Output |
|-------|---------------|----------------|-----------------|-----------------|
| Opus 4.6 | $5/MTok | $10/MTok (2x) | $25/MTok | $37.50/MTok (1.5x) |
| Sonnet 4.5 | $3/MTok | $6/MTok (2x) | $15/MTok | $22.50/MTok (1.5x) |

### When Extended Context Is Worth the Premium

- **Large codebase analysis** — Need to hold 50+ files simultaneously for cross-cutting refactors
- **Migration projects** — Comparing old and new implementations side by side
- **Monorepo exploration** — Understanding dependencies across many packages

### When to Avoid Extended Context

- **Incremental tasks** — Use `/clear` between tasks instead of accumulating context
- **Repetitive patterns** — Better to show 2-3 examples than load 20 files
- **Subagent-friendly work** — Delegate file reading to subagents; only surface summaries

**Cost impact example:** A 300K-token Opus session costs ~$3 input + ~$7.50 for 300K output ≈ $10.50 vs. ~$6.50 at standard rates. Budget accordingly.

## All Models Support Extended Thinking

There is no "reasoning vs non-reasoning" distinction in current Claude models. **All three models** (Opus 4.6, Sonnet 4.5, Haiku 4.5) support extended thinking. The difference is reasoning *depth* and *cost*, not capability vs incapability.

| Model | Thinking Depth | Cost per Thinking Token | Best Reasoning Use |
|-------|---------------|------------------------|-------------------|
| Opus 4.6 | Deepest — adaptive, multi-step | $25/MTok (output rate) | Architecture, novel problems, cross-system debugging |
| Sonnet 4.5 | Strong — reliable for implementation | $15/MTok (output rate) | Feature work, refactoring, code review |
| Haiku 4.5 | Adequate — fast but shallower | $5/MTok (output rate) | Quick analysis, classification, subagent tasks |

**Key insight:** Choosing the right model already controls reasoning depth. You don't need special prompting — you need the right model for the task.

## Extended Thinking & Effort Control

The `effort` parameter is the modern way to control how much reasoning Claude performs. It replaces the deprecated `budget_tokens` approach on Opus 4.6 and works alongside manual thinking budgets on other models.

### Effort Levels

| Level | Behavior | Token Impact | Best For |
|-------|----------|-------------|----------|
| `low` | Most efficient — may skip thinking for simple problems | Significant savings | Subagents, classification, quick lookups |
| `medium` | Balanced — moderate reasoning | Moderate savings | Agentic tasks balancing speed and quality |
| `high` | Full capability (default) — deep reasoning on complex tasks | Baseline | Complex coding, debugging, design decisions |
| `max` | Maximum reasoning depth, no constraints (Opus 4.6 only) | Highest | Critical architecture, novel algorithms |

**How it works:** Effort is a behavioral signal, not a strict token budget. At lower effort levels, Claude still thinks on hard problems — it just thinks less. At `high` and `max`, Claude almost always engages deep thinking.

### Claude Code Usage

In Claude Code, the effort parameter is controlled via model selection and the `/model` command. The practical mapping:

- **Opus 4.6** uses adaptive thinking by default — no manual budget needed. Effort controls thinking depth automatically.
- **Sonnet 4.5 / Haiku 4.5** use manual thinking budgets (`budget_tokens`). Effort works alongside the budget to control overall token spend.

**Token impact:** Thinking tokens are billed as output tokens at the model's standard output rate. A deep-thinking Opus response can generate 10K+ thinking tokens ($0.25+ per response). Use the effort parameter to manage this cost.

> **Deprecated:** The keywords `think`, `think hard`, `think harder`, and `ultrathink` were informal prompt hints in earlier Claude Code versions. They are **no longer functional** as of 2025. Use model selection and the effort parameter instead.

## Model Selection by Claude Code Task Type

### Exploration & Search

**Recommended: Haiku 4.5 (via subagent)**

File exploration, grep searches, and codebase navigation are mechanical tasks. Delegate to Haiku subagents via the `Task` tool with `subagent_type=Explore`. Results return as concise summaries, keeping your main context clean.

### Implementation (New Features)

**Recommended: Sonnet 4.5**

Feature implementation follows patterns. Sonnet handles code generation, test writing, and iterative refinement well. Switch to Opus only if the feature involves novel architecture or complex integration.

### Debugging

**Recommended: Start with Sonnet 4.5, escalate to Opus 4.6**

Try Sonnet first for most bugs. Escalate to Opus when:

- The bug spans 4+ files
- Root cause isn't obvious after one Sonnet attempt
- The issue involves concurrency, state management, or subtle type errors

### Refactoring

**Recommended: Sonnet 4.5**

Pattern-based code transformation is Sonnet's strength. It reliably applies consistent changes across files. Use Opus only for refactors that change architecture (not just structure).

### Testing

**Recommended: Sonnet 4.5**

Test generation requires understanding behavior and edge cases — Sonnet handles this well. Use Haiku only for trivial assertion scaffolding.

### Documentation

**Recommended: Haiku 4.5**

Prose generation is Haiku's most efficient use case. Docstrings, README updates, and inline comments don't require deep reasoning. Draft with Haiku, review with your own judgment.

### Code Review

**Recommended: Sonnet 4.5**

Good balance of thoroughness and cost. Sonnet catches most issues. Use Opus for security-critical reviews or when reviewing unfamiliar, complex code.

### Planning & Architecture

**Recommended: Opus 4.6**

This is where Opus earns its premium. Architectural decisions have long-term consequences. Invest in the best reasoning available. Use effort `max` for critical design decisions where reasoning depth matters most.
