# Yar · Software developer
I build local-first AI tools for MCP permissions, searchable message archives, and transactional agent state.

## Try locally (30-second demos)

Run each command from the linked repository’s root.

- [mcp-provenance-guard](https://github.com/Yargf0/mcp-provenance-guard) — A deterministic MCP proxy allows a user-supplied webhook URL and pauses for approval when the same URL comes from untrusted text. `npm run demo`
- [people-graph-mcp](https://github.com/Yargf0/people-graph-mcp) — Explore an offline graph of people and messages from Telegram, WhatsApp, and mbox archives. Search the messages with SQLite FTS5. `python -B demo.py`
- [turnledger](https://github.com/Yargf0/turnledger) — A transactional state machine for LLM agents and NPCs. Editing or branching a turn rolls back its state changes atomically. `npm install && npm run demo`

## Private production systems

- I run invoice OCR on bare-metal GPUs, validate the extracted data, and send it to 1C.
- My multi-GPU TYAN S8030 server runs unlocked CMP 170HX cards with automated thermal limits and model switching.
