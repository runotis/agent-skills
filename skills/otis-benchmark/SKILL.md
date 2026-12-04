---
name: otis-benchmark
description: >
  Put the Otis benchmark in CI. A pull request that changes the agent runs it against production cases, and gets a comment and a status. Also explain a pull request's benchmark comment; run the smoke subset or one case on this machine; climb a request type or a failure mode, and open a pull request from its kept changes; fix the test case behind an issue; move the benchmark lockfile; say why the run on main failed; and explain a run whose cases a cap cut. Take questions about accepting a trade, a case-set rebuild or a flaky case, and say Otis cannot serve these yet.
  Triggers on: "put the Otis benchmark in CI", "set up the Otis benchmark", "draft the benchmark manifest", "explain the Otis comment on this pull request", "release the agent to our team", "run the Otis smoke subset", "climb a request type", "fix the test case behind an issue", "move our Otis benchmark lockfile", "why did the Otis run on main fail", "accept the trade on this pull request", "case-set rebuild", "a flaky benchmark case", /otis-benchmark
---

Call the Otis MCP tool `getOtisWorkflow` with `name: "benchmark"`, then follow the instructions it returns. They are the current version of this workflow. Fetch them each time; do not work from an earlier copy.

## If the Otis tools are missing

`getOtisWorkflow` comes from the Otis MCP server. Look for it among that server's tools, including any tools your agent loads on demand, before you decide it is missing.

If it is missing, do not attempt the workflow without it. Tell the user the Otis MCP server is not connected, give them the step for their agent, and ask them to sign in and try again:

- Claude Code: `claude mcp add --transport http otis https://app.runotis.com/mcp`, then `/mcp` to sign in
- Codex: `codex mcp add otis --url https://app.runotis.com/mcp`
- Cursor: open `cursor://anysphere.cursor-deeplink/mcp/install?name=otis&config=eyJ1cmwiOiJodHRwczovL2FwcC5ydW5vdGlzLmNvbS9tY3AifQ==`, or add `{"mcpServers": {"otis": {"url": "https://app.runotis.com/mcp"}}}` to `.cursor/mcp.json`
- VS Code: `code --add-mcp '{"name":"otis","type":"http","url":"https://app.runotis.com/mcp"}'`
- Gemini CLI: `gemini mcp add --transport http otis https://app.runotis.com/mcp`, then `/mcp auth otis` to sign in
- Any other agent: add `https://app.runotis.com/mcp` as a remote MCP server

If the server is already added, it may only need the user to sign in.

More detail: https://www.runotis.com/docs/integrations/mcp-server
