### AI Engineer · LLM agents, Python

I build LLM agents in Python — agent loop, memory, RAG, MCP — and the quality loop around them: golden sets, LLM-as-a-judge, offline evals, automated prompt tuning.

[Website](https://piofant.github.io) · [CV](https://piofant.github.io/cv/engineer?utm_source=github) · [Telegram](https://t.me/piodao) · [LinkedIn](https://www.linkedin.com/in/lutsenko-vladimir) · [Русская версия](https://github.com/piofant/piofant/blob/main/README.ru.md)

#### ⭐ [bb-harness](https://github.com/piofant/bb-harness)

My daily harness for Claude Code, Codex and Gemini agents:

- **Shared layer across models**: one set of skills, an MCP bridge (stdio and streamable HTTP, lazy server start) and hooks that carry over when switching models
- **Automatic fallback Claude → Codex → Gemini and back** that carries over context and the message queue
- **A knowledge base the agents maintain themselves**: notes collected from sessions, a summarizer that turns them into cards with quality checks, search, a hint hook
- **Agent instructions**: spec → code → review → tests → e2e pipeline, independent review, a testing ladder
- **17 bb plugins and server tooling**: systemd, OOM protection, a Telegram watchdog, encrypted backups

#### Projects

- [**skills**](https://github.com/piofant/skills) — skills for Claude Code and Codex: research, autoresearch, slide decks
- [**diploma-skills**](https://github.com/piofant/diploma-skills) — 3 agent skills for a thesis; an autoresearch loop against an AI-text detector: 25.5% → 0%
- [**pupa**](https://github.com/piofant/pupa) — events agent: collects events from Telegram channels and learns from reactions
- [**Savvi**](https://t.me/savvi_agent) — agent for group chats: memory on pgvector, hybrid search BM25 + vectors
- [**kompege-kmu-evidence**](https://github.com/piofant/kompege-kmu-evidence) — AI autoposting with an LLM judge in a Telegram channel: ERR +59% YoY
- [**dracor-speech-profiles**](https://github.com/piofant/dracor-speech-profiles) — speech profiles of characters in Russian drama, built on the DraCor corpus
- [**lamp-lightshow**](https://github.com/piofant/lamp-lightshow) — music-synced light show for a smart bulb via its cloud API

#### Stack

Python (asyncio, aiogram, pytest) · MCP · RAG · LiteLLM · LLM-as-a-judge · GEPA · Langfuse · PostgreSQL + pgvector · Docker · Linux
