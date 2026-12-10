# Otis agent skills

These skills connect your coding agent to [Otis](https://www.runotis.com), a workbench for agent evals. Otis tests your agent against what its users actually do, both before a change ships and in production. With these skills, your coding agent can instrument your agent with the Otis SDK, put the Otis benchmark in CI, compare models in a bake-off, triage failures, read your judges and request map, and ask Otis how your product is used.

The skills use the open [Agent Skills](https://agentskills.io) format. They work in Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, and other agents that support it.

Each skill needs the Otis MCP server. MCP (Model Context Protocol) is the standard way coding agents connect to outside tools. The server gives your agent live data from your Otis project and the current instructions for each skill. You need an Otis account to sign in to it.

## Install

Use one install method for each agent. If you install the skills twice for the same agent, it gets two copies of every skill.

### Claude Code

Add Otis to Claude as a custom connector, then install the skills. Claude Code gets the connector when it is signed in with the same Claude account.

1. In Claude on the web or in Claude Desktop, open **Customize > Connectors**, click **+ Add**, then **Add custom connector**. Name it `Otis`, enter `https://app.runotis.com/mcp` as its URL, and sign in to Otis when Claude asks.
2. From the root of your repository, install the skills:

```bash
npx skills add runotis/agent-skills -a claude-code
```

Start Claude Code and run `/mcp` to check that Otis is listed. Through the connector, Claude Desktop, its Code tab included, shows some Otis views as interactive cards.

If Claude Code signs in with an API key, Amazon Bedrock or Google Vertex AI, it gets no connectors. Install the plugin in place of the connector and the skills CLI. It adds the skills and the MCP server together, and through it Otis answers in text and shows no cards.

```bash
claude plugin marketplace add runotis/agent-skills
claude plugin install otis@otis
```

Start Claude Code and run `/mcp` to sign in to Otis. If you move from the plugin to the connector, run `claude plugin uninstall otis@otis`, or Claude Code lists every Otis tool twice.

### Codex

The plugin installs the skills and the MCP server together.

```bash
codex plugin marketplace add runotis/agent-skills
codex plugin add otis@otis
```

Then sign in to Otis:

```bash
codex mcp login otis
```

### Cursor, GitHub Copilot, Gemini CLI, and other agents

Install the skills with the [skills CLI](https://github.com/vercel-labs/skills), then add the MCP server. Run the first command from the root of your repository. Name your agent with `-a`, so that the command writes skills for that agent only.

```bash
npx skills add runotis/agent-skills -a cursor
```

Use `-a github-copilot` for GitHub Copilot and `-a gemini-cli` for Gemini CLI. The skills CLI documentation lists the name for every agent it supports.

Then add the Otis MCP server at `https://app.runotis.com/mcp`. The command for each agent is in the [Otis MCP server documentation](https://www.runotis.com/docs/integrations/mcp-server#connect-your-agent).

## Skills

| Skill | What it does |
|-------|--------------|
| `otis` | Asks Otis about product usage, metrics, and the insights Otis has found. |
| `otis-analyze` | Profiles your codebase and recommends what to measure. |
| `otis-instrument` | Installs the SDK, adds instrumentation, runs your tests, and opens one pull request. It also routes tool calls through the SDK. |
| `otis-verify` | Checks the instrumentation and confirms that data is arriving. On a project that uses the benchmark, also reports what Otis records for it, and explains held outcome rates and late outcome evidence. |
| `otis-status` | Says what's next for you, which is what Otis needs from you, on request, each morning or as a reminder. Says where things stand: every workflow in progress with its next step, and whether onboarding is done, from the setup steps on the Overview. Gives instrumentation progress. |
| `otis-review-evals` | Reviews your hand-written evals against what users actually ask (what they cover and what they miss), writes a first eval file, adds a CI step that sends your suite's own results to Otis when you ask, and writes cases into your own runner. |
| `otis-benchmark` | Puts the Otis benchmark in your CI, drafting each agent's benchmark manifest and first reviewing your own evals when you use the Otis app's prompt. A pull request that changes the agent then runs the agent against cases from production, and gets a comment and a commit status. Also adds a new tool to an agent's manifest, explains a benchmark comment and opens its failing cases, runs the smoke subset or a climb on your machine, and moves the lockfile to the newest version. |
| `otis-rollout` | Shows what a merged pull request did once it shipped: its reading on staging or production, and on production the observed change beside the change its benchmark comment predicted. Says which later reads, such as a feature-flag split or a deploy report, Otis cannot give yet. |
| `otis-triage` | Shows the errors waiting for triage: the open issues, whether a check flagged an agent run or a task failed quietly, each with its status, its line and a link to the Otis app, and today's flagged turn behind a same-day push. Says which answer, Watch, Dismiss or Create test case, each issue can take in the Otis app, lists the patterns and failure modes waiting beside them, and says which requests, such as triaging a note, Otis cannot serve yet. |
| `otis-judge` | Reads the judges your team chose for its failure modes: which clear their floors, why one is stuck below them or lapsed, which Otis has verified, and which any project member can mark tuned or archive in the Otis app, with the link. Says how many labels each judge needs and where to label runs for a failure mode, and which benchmark cases a judge that grades them needs labels on. Reads a signal's daily counts, and what changed on a day the count jumped. Says which requests, such as the blind draw or rubrics, Otis cannot serve yet. |
| `otis-annotate` | Opens this week's agent runs to annotate, the first long annotation session or the Annotation room in the Otis app, with how many are left, and says what your comments found: the patterns ready to name and the failure modes waiting, which are answered in triage. |
| `otis-bakeoff` | Compares two to four versions of the agent on the Otis benchmark, such as the current model and a new release: declares the arms, opens the pull request that runs them, and explains its estimate and report. Also opens a pull request that changes the model. |
| `otis-requests` | Reads one agent's request map in production: each request type's share, trend and outcomes, and what changed this week. Also shows what your agent can do, shows the severity class Otis gave each request type (changed on the type's page in the Otis app) and helps you name who decides (set on the Benchmark tab), and gives the weakest request type from the weekly outcome readout. Says which requests, such as a what-if, Otis cannot serve yet. |

Describe the task to your agent in plain language, such as "analyze this repo with Otis". Your agent also chooses a skill on its own when your request matches it. For what each skill does in detail, see the [coding agents documentation](https://www.runotis.com/docs/integrations/coding-agents).

## How the skills stay current

Each skill file is short. It tells your agent to fetch the full instructions from the Otis MCP server, so your agent always follows the current version. You do not need to update the skills to get new instructions.

An update changes only a skill's name, its description, or the plugin's settings. To update:

- **Skills CLI**, which Claude Code with the connector uses: run `npx skills update`.
- **Claude Code plugin:** run `claude plugin marketplace update otis`, then `claude plugin update otis@otis`, and restart Claude Code.
- **Codex:** run `codex plugin marketplace upgrade otis`, then `codex plugin add otis@otis`.

## Contributing

This repository is published from Otis's main codebase, and each release overwrites it. Pull requests here cannot be merged. To report a problem or suggest a change, write to support@runotis.com.

## License

[MIT](LICENSE)
