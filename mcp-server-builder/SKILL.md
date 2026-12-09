---
name: mcp-server-builder
description: Design, build, test, and evaluate Model Context Protocol (MCP) servers in TypeScript (MCP SDK) or Python (FastMCP) using anthropics/skills mcp-builder patterns. Use when creating an MCP server for an API or local service, defining Zod/Pydantic tool schemas and annotations, or writing MCP evaluation suites.
allowed-tools: client
---
# MCP Server Builder

Build high-quality Model Context Protocol (MCP) servers in TypeScript or Python using the four-phase workflow from Anthropic's [anthropics/skills](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md) (`mcp-builder`): research, implement, review/test, and evaluate.

## When to Use

- The user wants to build a new MCP server to connect an LLM to an external API, database, or local CLI/service.
- The user wants to design clean tool names, Zod/Pydantic input schemas, pagination, or `readOnlyHint`/`destructiveHint` annotations.
- The user wants to test an MCP server with MCP Inspector or write an evaluation suite, or install `anthropics/skills`.

## Steps

### 1. Optional: Install `anthropics/skills` (`mcp-builder`)

```bash
# Via skills CLI
npx skills add https://github.com/anthropics/skills --skill mcp-builder

# Or Claude Code marketplace
/plugin marketplace add anthropics/skills
```

### 2. Follow the 4-Phase MCP Build Loop

1. **Phase 1 — Research & Tool Design**:
   - Read the target API docs and MCP SDK docs before writing tools.
   - Prefer clean API-coverage tools with consistent service prefixes and action verbs (for example, `github_list_repos`, `github_create_issue`) over brittle mega-tools.
   - Plan pagination (`limit`, `offset`/`cursor`, `has_more`), concise vs. detailed response formats, and tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).
2. **Phase 2 — Implement (TypeScript Recommended, or Python FastMCP)**:
   - **TypeScript**: Use `@modelcontextprotocol/sdk` with strict `Zod` schemas, clear field descriptions/examples, and `stdio` or Streamable HTTP transport.
   - **Python**: Use `FastMCP` (`mcp` package) with `Pydantic` models and type-annotated async functions.
   - Return actionable error messages that tell the agent *how* to fix invalid inputs or missing permissions rather than raw stack traces.
3. **Phase 3 — Review & Smoke Test**:
   - Verify build/typecheck (`npm run build` / `tsc --noEmit` or `pytest`) and test tools interactively via `npx @modelcontextprotocol/inspector`.
   - Never write logs to `stdout` on `stdio` servers (always log to `stderr` so JSON-RPC framing stays intact).
4. **Phase 4 — Evaluate**:
   - Create 10 independent, read-only, verifiable evaluation questions that exercise real multi-step tool calls against the server and confirm accurate answers.

## Gotchas

- **Never log to `stdout` in `stdio` MCP servers**: Any `console.log()` or `print()` to `stdout` corrupts the JSON-RPC stream; route all diagnostics to `stderr`.
- **Keep tool names & descriptions unambiguous**: Consistent prefixes and explicit parameter constraints prevent agents from picking the wrong tool or guessing formats.
- **Guard destructive tools**: Mark mutating/deleting tools with `destructiveHint: true` and validate IDs/paths strictly before execution.
