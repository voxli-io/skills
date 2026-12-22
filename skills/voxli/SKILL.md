---
name: voxli
description: >
  Guides you through creating and running automated tests for conversational AI agents
  using Voxli. Helps write effective test instructions, assertions, and scenarios via
  the Voxli MCP server. Use when the user asks to "test my chatbot", "create Voxli tests",
  "write test assertions", "run tests with Voxli", "set up Voxli", or "check test results".
  Requires the Voxli MCP server to be connected.
metadata:
  author: Voxli
  version: 0.6.0
  mcp-server: voxli
---

# Voxli Testing Skill

Voxli runs simulated multi-turn conversations against your chatbot and scores each one with assertions.
This skill helps you create, run and analyze those tests via the Voxli MCP server.

**Writing tests is collaborative.** Don't assume what the user wants to test or why: ask. See `references/iterating-on-tests.md` for the discovery-write-run-read-improve loop.

Reference docs:

- `references/iterating-on-tests.md`: the collaborative process for writing and improving tests with the user
- Read `references/writing-graph-tests.md` for Nodes scenarios. Use `create_test` with a graph including checks and `update_test` with ordered changes. Both save immediately and return the saved graph.
- Read `references/writing-tests.md` for text instructions.
- `references/writing-assertions.md`: how to write good assertions
- `references/interpreting-results.md`: how to read run output
- `references/local-testing-setup.md`: connect and verify a local bridge, including bot settings and tool recording
- `references/github-testing-setup.md`: move that bridge to GitHub Actions and verify a scored run

## Prerequisites

Voxli MCP server must be connected (https://app.voxli.io/docs/developers/mcp):
- Claude Code: `claude mcp add voxli --transport http https://api.voxli.io/mcp`
- Cursor / VS Code: add `https://api.voxli.io/mcp`

The user authenticates via browser on first use.

## Workflow

1. **Pick the workspace**: call `set_workspace` before anything else, and pass the `session` it returns on every call, including from subagents. If `list_workspaces` shows more than one, ask the user which to use.
2. **Discover**: list existing scenarios, agents, and the tests inside a scenario before creating anything new.
3. **Create or update tests** in the scenario's format. Read the current state before updating. For Nodes, include checks in the graph.
4. **Check coverage**. Every test needs at least one blocker covering the core requirement.
5. **Run**: call `run_tests` with an agent and one or more scenarios. You can run a subset of tests, add personalities, or use repetitions (1-10) to detect flaky behavior. For local setup, read `references/local-testing-setup.md` and target the registered LOCAL agent. For GitHub setup, read `references/github-testing-setup.md` and target the configured GITHUB agent. Pass a `note` saying why you're running it; when iterating, say what changed since the last run (for example "Shortened the refund policy prompt"). `list_runs` and `get_run_group` return it, so later you can tell which run tested which change.
6. **Check results**: while it runs, call `get_run_group` with `status_only: true` every 15 to 30 seconds until `done` is true (it returns only `done` and `pending_results`, so it is cheap). Then call `get_run_group` once for the overview.
7. **Iterate**: fix the agent or the test based on failures.

## Hard rules

- **No em dashes (—)** in any test text or assertion text. Use commas, periods, or hyphens.
