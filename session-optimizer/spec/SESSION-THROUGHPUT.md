# Session Throughput Optimization

Lateral strategies for maximizing completed work per session beyond model selection and context management.

> **Related specs:** See `MODEL-SELECTION.md` for effort parameter tuning and model capability profiles. See `HOOKS.md` for automating session overhead with hooks.

## Git Worktrees for Parallel Sessions

- Run multiple Claude Code sessions simultaneously on the same repo without branch-switching conflicts.
- Search for installed skills for managing worktrees. ex. [/worktrunk](https://github.com/max-sixty/worktrunk)

### Setup

> if no worktree skills installed

```bash
# Create a worktree for a feature branch
git worktree add ../myproject-feature feature-branch

# Run Claude Code in the worktree
cd ../myproject-feature && claude
```

### Why This Multiplies Throughput

- **3-5x multiplier** — Run independent tasks in parallel across worktrees
- **No context switching** — Each session has its own working directory and context window
- **Shared git history** — All worktrees share the same `.git` database; commits are visible everywhere

### Gotchas

- **Same branch restriction** — Two worktrees cannot check out the same branch simultaneously
- **Lock files** — Build tool lock files (e.g., `node_modules`) are per-worktree; run `npm install` in each
- **Cleanup** — Remove worktrees when done: `git worktree remove ../myproject-feature`

## Pre-Computation & Spec-Driven Development

Front-load thinking outside Claude Code to reduce in-session token spend.

### Write Specs Before Invoking Claude

Instead of having Claude explore requirements interactively (high token cost), write a spec file first:

```markdown
# Feature: User Authentication

## Requirements

- WebAuthn with passkeys
- bcrypt password hashing
- Rate limiting: 5 attempts per 15 minutes

## Files to modify

- src/auth/middleware.ts
- src/routes/auth.ts (new)
- src/models/user.ts
```

Then start the session with `@spec.md — implement this feature`.

### Impact

- **60-80% fewer exploration tokens** — Claude reads the spec instead of discovering requirements through conversation
- **Fewer context resets** — Less back-and-forth means slower context growth
- **Better first-attempt quality** — Clear specs reduce revision cycles

### `@file` Loading

Use `@file` references to inject context on demand rather than pasting content into prompts:

- `@src/auth/middleware.ts` — Load a specific file
- `@spec.md` — Load your spec document
- Files load at their current state, not a cached version

> **Deep dive:** See `HOOKS.md` for the full hook lifecycle, matcher semantics, configuration locations, and markdown-focused examples.

## Structured Prompt Formatting

How you write prompts directly affects token consumption.

### Bullets Beat Prose

Prose descriptions use 30-50% more tokens than equivalent bullet-point instructions:

**Expensive (prose):**
> I need you to create a new API endpoint that handles user registration. It should accept a POST request with email and password fields, validate them, hash the password, store the user in the database, and return a JWT token.

**Efficient (bullets):**
> Create POST `/api/register`:
>
> - Accept: `{ email, password }`
> - Validate email format, password strength
> - Hash password (bcrypt)
> - Store in users table
> - Return: `{ token: JWT }`

### Specify Output Format

Tell Claude exactly what you want back to avoid verbose explanations:

- "Reply with code only, no explanation"
- "List the 3 files to change and the specific function in each"
- "Give me the git command, nothing else"

### Few-Shot Tips

When showing examples, 2-3 examples are sufficient. More examples waste tokens without improving output quality for most coding tasks.

## Batch API for Async Work

For non-interactive workloads, the Batch API offers significant savings.

### Pricing

- **50% discount** on all token costs vs. real-time API
- Results delivered within 24 hours (typically much faster)
- Same model quality — no capability reduction

### Use Cases

| Workload | Why Batch |
|----------|-----------|
| Nightly code analysis across repo | No human waiting — batch is ideal |
| Generating test suites for multiple modules | Independent tasks, no interaction needed |
| Documentation generation | Prose output, no iterative refinement |
| Code migration (file-by-file transforms) | Each file is independent |

### Combined with Prompt Caching

Batch API + prompt caching = maximum savings:

- **Prompt caching** reduces input costs by up to 90% for repeated prefixes
- **Batch** reduces remaining costs by 50%
- Combined: up to **95% cost reduction** vs. real-time uncached requests

Best for workloads where the system prompt and context are shared across many requests (e.g., applying the same refactoring pattern to 50 files).
