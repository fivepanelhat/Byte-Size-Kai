# GEMINI.md — Antigravity 2.0 Sovereign Guardrails (`blue-moon-portal`)

Antigravity-specific workspace guardrails complementing `AGENTS.md` across the Coastal Alpine Tech Sovereign Stack.

## 1. Worktree Isolation & File Boundaries
- **Never commit directly to `main` or `master`.** Run automated edits inside an isolated git worktree (`git worktree add ../wt-<task-name> -b agent/<task-name>`).
- Scope all reads/edits strictly to `blue-moon-portal` unless explicit founder L2 approval authorizes cross-repo changes.
- Never commit or echo `.env*`, `*.pem`, `*.key`, client PII, NZBN/IRD/bank numbers, workstation paths, or fixed private pricing.
- Isolate parallel authoring subagents with `Workspace: "share"` or `"branch"`; keep standalone rule files under `24,000` bytes.

## 2. Zero-Exfiltration & Local-First Execution
- Default `network_posture: none`, `DIRECT_TOOLS` default-deny (`cat:` / `aether:` prefixes), and `X-MCP-Version: 2026-07-28`.
- Prefer local `ollama` / `gemma4` models and `?fixtures` zero-burn mode; enforce `store: false` ZDR and L1/L2/L3 HITL gates.
