---
name: karpathy-coding-guidelines
description: Apply Andrej Karpathy's 4 behavioral coding rules (Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution) using multica-ai/andrej-karpathy-skills. Use when writing, reviewing, or refactoring non-trivial code to prevent silent assumptions, overengineering, orthogonal edits, and unverified fixes.
allowed-tools: client
---
# Karpathy Coding Guidelines

Reduce common LLM coding mistakes—silent wrong assumptions, bloated abstractions, drive-by refactors, and unverified fixes—using the four behavioral rules from [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills).

## When to Use

- The user wants disciplined, minimal, surgical code changes on an existing codebase without unrequested refactoring.
- A task has ambiguous requirements or architectural tradeoffs that should be surfaced before editing.
- The user wants to install `karpathy-guidelines` as a Claude Code plugin or `CLAUDE.md` rule.

## Steps

### 1. Optional: Install `multica-ai/andrej-karpathy-skills`

Install via the Claude Code plugin marketplace, `skills` CLI, or append to a project `CLAUDE.md`:

```bash
# Claude Code plugin
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills

# Or via skills CLI
npx skills add multica-ai/andrej-karpathy-skills --skill karpathy-guidelines
```

### 2. Apply the 4 Core Principles

1. **Think Before Coding**:
   - State assumptions explicitly before editing; if uncertain or multiple interpretations exist, surface tradeoffs instead of guessing silently.
   - Push back when a simpler approach exists, and stop to clarify if requirements conflict.
2. **Simplicity First**:
   - Write the minimum code that solves the exact problem—no speculative features, single-use abstractions, or unrequested configurability.
   - If 200 lines can be 50 cleanly, rewrite it.
3. **Surgical Changes**:
   - Touch only lines directly required by the user's request; match existing style and do not "improve" unrelated comments, formatting, or adjacent code.
   - Remove only orphans (unused imports/variables) created by your own edits; mention pre-existing dead code instead of deleting it unasked.
4. **Goal-Driven Execution**:
   - Convert imperative asks into verifiable success criteria (for example, "Fix bug" becomes "Write a failing reproduction test, then make it pass").
   - For multi-step changes, define a brief `[Step] -> verify: [check]` loop and verify before finishing.

## Gotchas

- **Bias toward caution on non-trivial tasks**: For trivial one-liners or obvious typo fixes, apply judgment so you do not slow down simple edits.
- **Keep project rules intact**: Merge these guidelines alongside project-specific `CLAUDE.md` conventions rather than replacing repo-specific test or lint commands.
- **No drive-by cleanups**: Even well-meaning formatting changes outside the task scope bloat PR diffs and risk merge conflicts.
