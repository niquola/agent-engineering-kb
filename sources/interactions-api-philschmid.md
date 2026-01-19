---
title: "Interactions API — Phil Schmid"
tags:
  - agent-api
  - context
  - state
  - tools
  - mcp
  - long-horizon
  - eval
source: "https://www.philschmid.de/building-agents-interactions-api"
created: "2026-01-19"
---

# Interactions API — Phil Schmid

## Links

- Original: https://www.philschmid.de/building-agents-interactions-api
- Deep analysis (Telegraph): https://telegra.ph/Interactions-API-Phil-Schmid--deep-analysis-01-19
- Notes (Telegraph): https://telegra.ph/Interactions-API-Phil-Schmid--notes-01-19-6

## Why it matters

- Переход от “chat API” к “agent API”: state, tools, trace и long-horizon execution как first-class.
- Server-side history через `previous_interaction_id` снижает complexity контекст-менеджмента.
- Background execution (job + polling) полезен для long-horizon задач.
- MCP как tool layer снижает glue-code.

## Key ideas (one-liners)

- Pointer вместо пересылки всей истории.
- Structured trace (thoughts + tool calls/results) как основа для eval/debug/safety.
- Один контракт для model и managed agents.
