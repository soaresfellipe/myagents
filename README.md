# myagents

Agents I actually use, packaged so someone else can run them. No framework, no install script: a persona file plus the skills it needs.

Each agent is generic on purpose. Nothing here points at a private repository, an account, a client, or a fixed model. You bring the model, the repos and the accounts; the agent brings the method.

## Catalog

| Agent | What it does | Folder |
|---|---|---|
| **Orchestrator Lead** | Runs software delivery by dispatching subagents (SPEC → Worker → QA → Code Review + Security Review) across different providers and models. Never merges or deploys without your written OK. | [`agents/orchestrator-lead`](agents/orchestrator-lead) |

More agents land here as I package them.

## Layout

```
agents/<agent-name>/
  README.md        what it does, install, limits
  agent.md         the persona, as a plain system prompt
  skills/          one folder per skill, SKILL.md inside
  openbot/         profile manifest, for OpenBot
  routines.md      optional scheduled runs, paused by default
```

## Install on OpenBot

1. Create an agent.
2. Paste `agent.md` as its description.
3. Install the skill folders as local skills of that agent.
4. Pick a model and send any message. The agent runs its own onboarding.

OpenBot has no official package import yet, so this is manual and takes a few minutes.

## Install on anything else

`agent.md` is a system prompt. `skills/` is a folder of Markdown files with YAML frontmatter, the same shape Claude Code, OpenCode, Hermes and similar runtimes read. Put the skills where your runtime loads them and point the agent at `agent.md`. If your runtime has no subagent dispatch, the agent runs the same pipeline itself, one stage at a time.

## What is not included

A model, API keys, an OpenBot license, repository access, or any client data. Those are yours to connect.

## Adding an agent

Copy the folder shape above. The rules I hold every package to: one job, explicit anti-jobs, no leftover tools, no personal or client data, no pinned model, and silence when there is nothing to say.

## License

MIT. See [LICENSE](LICENSE).
