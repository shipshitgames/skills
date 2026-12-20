# Claude Instructions

Read `AGENTS.md` first. This file exists so Claude Code uses the same skill-authoring rules as Codex, Cursor, and other agents.

Keep durable project instructions in `AGENTS.md`. Update this file only when Claude-specific bootstrapping changes.

## Claude model routing

- Standard implementation: Claude Sonnet 5.5.
- Big implementation (large or cross-cutting changes) and planning: Claude Opus 5.5 or newer.
- Audits, major or minor: the latest Claude Opus (5.5 today). Councils: Claude Opus 5.5, Gemini 4 Neon and GPT-6.3 Astra. Auditors never implement or edit code.
