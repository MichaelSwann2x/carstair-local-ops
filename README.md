# Carstair Local Ops

Local-first skeleton for AI agents, automations, and internal tools.

Model agnostic. Self-hosted. Privacy focused. Fully working base that others can extend.

Inspired by open operations platforms but stripped down and geared for local LLMs and simple deployment.

## What this provides

- Docker Compose stack ready for local run
- Simple agent runner that talks to Ollama or any OpenAI-compatible endpoint
- Basic request / approval / task patterns
- Clear extension points for data sources and tools
- No cloud dependency required

## Quick start

```bash
git clone https://github.com/MichaelSwann2x/carstair-local-ops.git
cd carstair-local-ops
cp .env.example .env
# edit .env if needed
docker compose up -d
```

Then open the local UI or use the agent CLI.

## Design principles

- Local by default
- Explicit tool boundaries
- Single-purpose agents over god agents
- Full working examples, not stubs
- Content hygiene applied

## Status

Skeleton is usable today. Extend the agents and tools folders for your own ops.

MIT. Build on it.
