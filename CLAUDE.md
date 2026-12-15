# Claude Code

@AGENTS.md

If the `@AGENTS.md` import is not expanded by your client, read `AGENTS.md` before working in this repository: it is the single source of repository instructions for all Agents.

Keep this file Claude-only — host quirks and tool fallbacks. Repository rules (editing contract, design system, MCP onboarding, templates, PR review follow-up, layout, i18n) belong in `AGENTS.md`; do not restate them here.

## Host differences

- When a session-level tool is blocked (Bash classifier unavailable, sandbox denial), retry once, then fall back to `Edit`/`Write` or a script file instead of stopping the task.
- Machine-level environment, long-running processes and local-model rules: `~/agent-memory/rules/execution-habits.md`, `env-traps.md`.
