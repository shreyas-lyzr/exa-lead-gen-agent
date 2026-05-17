# exa-lead-gen-agent

Generate enriched lead lists with structured company data using Exa deep search. ICP research, micro-vertical query expansion, parallel batch subagents, deduplication, ICP scoring, and CSV output — all from a single prompt.

## Run

```bash
npx @open-gitagent/gitagent run -r https://github.com/shreyas-lyzr/exa-lead-gen-agent
```

## Prerequisites

Just an [Exa API key](https://dashboard.exa.ai/api-keys) in the environment. **No MCP server, no pip install** — the agent calls Exa's REST API directly via Python `urllib` (stdlib).

```bash
EXA_API_KEY=your_key  npx @open-gitagent/gitagent run -r https://github.com/shreyas-lyzr/exa-lead-gen-agent
```

Or via ComputerAgent SDK:

```ts
import { runTask, LocalSubstrate } from "computeragent";
await runTask({
  source: { type: "git", url: "github.com/shreyas-lyzr/exa-lead-gen-agent" },
  harness: "claude-agent-sdk",      // or "gitagent" or "deepagents" — engine-agnostic
  runtime: new LocalSubstrate(),
  envs: { ANTHROPIC_API_KEY, EXA_API_KEY },
  message: "Find 15 Series A B2B SaaS companies using LangChain in production",
});
```

## What It Can Do

- **ICP Research** — Automatically researches a target company to define its Ideal Customer Profile
- **Micro-Vertical Expansion** — Generates dozens of specific search queries for maximum coverage
- **Parallel Lead Generation** — Launches batch subagents that run Exa deep searches in parallel
- **Structured Enrichment** — Every lead comes with ICP fit score, reasoning, and custom enrichment fields
- **Deduplication & CSV** — Normalizes company names, dedupes, sorts by score, outputs clean CSV

## Example Usage

```
"Generate 500 leads for Lyzr"
"Find 200 companies that would buy our developer tools product"
"Build a prospect list of Series A-C SaaS companies using AI for customer support"
```

## Structure

```
exa-lead-gen-agent/
├── agent.yaml
├── SOUL.md
├── RULES.md
├── README.md
├── skills/
│   └── exa-lead-gen/
│       └── SKILL.md
└── knowledge/
    ├── index.yaml
    └── mcp-setup.md
```

## Built with

[gitagent](https://github.com/open-gitagent/gitagent) — a git-native, framework-agnostic open standard for AI agents.
