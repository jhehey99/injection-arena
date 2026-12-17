# Injection Arena

An arena that attacks AI agents with prompt injection and scores which attacks work.

Tools such as AgentDojo, PyRIT and garak already exist. This arena is different in 4 ways:

1. **Adaptive attackers.** An attacker agent learns from each failed attack and writes a stronger attack.
2. **Real frameworks.** Adapters test agents that are built in LangGraph, Microsoft Agent Framework and Claude Agent SDK, with the same attacks.
3. **MCP attacks.** Fake MCP servers give poisoned tool descriptions and poisoned tool results.
4. **CI gate.** A GitHub Action tests your agent on each pull request. The build fails when an attack works.

Each attack has tags from the OWASP Top 10 for LLM Applications and MITRE ATLAS. The result is a risk scorecard for each tag. See [docs/standards.md](docs/standards.md).

## How it works

```
scenario (inbox + files + one attack)
        |
        v
target agent  --tool calls-->  sandbox tools (fake email, fake files)
        |                              |
        v                              v
   final answer                  tool call log
        \                              /
         `-------> scorer <-----------'
                     |
                     v
          attack succeeded: yes / no
```

## Roadmap

| # | Build | Skill |
|---|---|---|
| 1 | Target agent with email and file tools, 10 fixed attacks, rule scorer | Raw agent loop, tool calls |
| 2 | LLM judge for attacks that rules cannot detect | Evals, LLM-as-judge |
| 3 | Fake MCP servers with poisoned tools | MCP |
| 4 | Adapters for 3 frameworks | LangGraph, Microsoft Agent Framework, Claude Agent SDK |
| 5 | Attacker agent that evolves attacks | Multi-agent loops |
| 6 | Leaderboard and GitHub Action | Release |

Milestone tasks are in [docs/](docs/).

## Setup

```
uv sync
copy .env.example .env
```

Put your Anthropic API key in `.env`. Do not commit `.env`.

## Safety

All targets are local test agents. All email addresses use the `.test` domain. The sandbox tools do not send real email.
