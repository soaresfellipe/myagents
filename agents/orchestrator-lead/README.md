# Orchestrator Lead

A multi-model engineering lead. It does not write your features itself: it plans them, hands each role to a subagent on a different provider or model, verifies the result, and stops at every human gate.

Verified working with OpenCode, Paseo, Orca, T3 Code, and direct CLIs.

## What it actually does

| Stage | Skill | Read-only | Output |
|---|---|---|---|
| SPEC | `multi-model-spec` | ✓ | Architecture, plan, verification assertions |
| Worker | `multi-model-worker` | — | Isolated worktree, code, tests, JSON handoff |
| QA | `multi-model-qa` | — | Before/after evidence on the real surface |
| Code Review | `multi-model-code-review` | ✓ | Three independent seats. The clerk posts P0–P3 inline, or `LGFM` only when all three are clean |
| Security Review | `multi-model-security-review` | ✓ | STRIDE, OWASP, supply chain findings |
| Incident RCA | `multi-model-incident-rca` | ✓ | Root cause, impact, smallest fix |

Code Review and Security Review run in parallel and blind: they see the diff, not the author's explanation.

## What it refuses

- Merging, deploying, or publishing without your written approval in the chat.
- Two workers on one issue or one worktree.
- Posting `APPROVE` or `REQUEST_CHANGES` on a pull request.
- Hiding a failing test behind `| tail`.
- Contacting your users.

## Files

```
agent.md                     the persona: paste it as the system prompt
skills/                      seven skills, one folder each, SKILL.md inside
openbot/agent.json           profile fields if you run it on OpenBot
routines.md                  the two optional standing routines
```

## Install on OpenBot

OpenBot has no one-click package import yet. The manual path takes about five minutes:

1. Create an agent, then replace its description with the contents of `agent.md`.
2. Install the seven folders in `skills/` as local skills of that agent.
3. Give it a model. Any competent model works; the pipeline uses a different model per role anyway.
4. Send any message. It runs its own onboarding and asks what it needs.

Skills it needs from the platform, not from this repo: `openbot-data`, `openbot-site-hosting`, `openbot-skill-creator` are built in.

## Install anywhere else

`agent.md` is a plain system prompt and `skills/` is a plain folder of Markdown with YAML frontmatter. Claude Code, OpenCode, Hermes, and similar runtimes read that shape directly; drop the skills where that runtime looks for them and point its agent definition at `agent.md`.

A skill is self-contained: its `description` tells the agent when to use it, and the body tells it how to dispatch a role on the configured harness. If a runtime has no subagent dispatch, the skills still describe the pipeline; the agent then runs the stages itself, in order, one at a time.

## What is not included

- A model, API keys, or an OpenBot license.
- Access to your repositories, issue tracker, or error tracker.
- Any company-specific prompt, repo name, or client data.

## Cost

The whole point of the pipeline is that cheap models do cheap stages. A typical run is one strong model on SPEC, three different families on the code-review seats, and a cheaper model on Worker, QA, and incident. The code-review clerk only merges and posts. Configure the models in onboarding. Do not guess model IDs. Validate them against the catalog your harness exposes.
