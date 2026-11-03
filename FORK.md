# Snoeijink Enterprises fork of the Elephant-Goldfish Model

This fork of [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
differs from upstream in one way: every Claude Code adapter in
`.claude-plugin/agents/` may call the four Jev MCP tools
(`mcp__jev__jev_find_files`, `mcp__jev__jev_find_docs`,
`mcp__jev__jev_triage_output`, `mcp__jev__jev_decide`). Jev is a fast decision
model from TypeSafe AI. The tools exist only in a repository that configures the
`jev` MCP server, such as the MKB-aigent platform (`.agents/jev/`). Elsewhere a
reviewer runs with its upstream tools.

The trade-off: a reviewer that calls Jev sends its query and candidate list to
TypeSafe, and Jev's picks steer what the reviewer reads. Each adapter tells the
reviewer to verify a pick by reading it.

The marketplace is named `egm-jev` and the plugin keeps the name `egm`, because
the skills address reviewers as `egm:egm-...`. Install it instead of upstream:

```sh
claude plugin marketplace add Snoeijink-Enterprises/elephant-goldfish-model
claude plugin install egm@egm-jev
```

The Codex, Cursor, Copilot and Antigravity packages are unchanged. Codex keeps
using upstream.

## Taking upstream changes

1. `git fetch upstream && git merge upstream/main`. On a conflict in an adapter's
   `tools:` line, keep upstream's tools and add the four Jev tools.
2. Regenerate the Claude runtime: `python3 scripts/pack_plugin.py --target claude --output <dir>`,
   then replace `distributions/claude` with the generated `egm-claude` folder.
3. Run `pytest tests/unit`, push, and run `claude plugin update egm@egm-jev`.
