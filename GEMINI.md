# GEMINI.md — Google Antigravity Workspace Guardrails

## 1. Environment & Tooling Defaults
- **Host OS:** Windows 11 (default shell: `pwsh` / PowerShell; use cross-platform paths and avoid bash-only syntax unless targeting Raspberry Pi 5 over SSH).
- **Edge Target:** Raspberry Pi 5 (16GB RAM, Hailo-10H NPU, local Ollama / Gemma 4, Eclipse Mosquitto MQTT).
- **Primary Language & Stack:** Python 3.10+, Node.js, Flutter/Dart, Docker.

## 2. Antigravity Swarm & Worktree Protocol
- **Mandatory Worktree Isolation:** When running in Antigravity Swarm / Teamwork mode, spawn every background agent in its own dedicated git worktree. Never allow two parallel agents to share a working directory.
- **Artifact Verification:** Every completed task must produce a verifiable Antigravity Artifact (diff summary, passing test log, or browser/terminal recording) before requesting human review.
- **Scope Lock:** Do not modify files outside the assigned module boundary without explicit approval.

## 3. Egress & MCP Tool Sanitization
- **Local-First Execution:** Prefer local models (Ollama/Gemma 4) and local test runners over external APIs whenever validating edge workflows.
- **Strict MCP Gatekeeping:** Validate all MCP tool inputs and outputs against `AGENTS.md` no-exfiltration rules. Strip PII, credentials, and local filesystem identifiers before invoking any external connector.
- **Backup Directory Protection:** Treat `backups/` as read-only unless explicitly running an approved verification or pruning script.

## 4. Due-Diligence Deliverable Standards
When generating buyer-facing or client-facing documentation (`ARCHITECTURE.md`, `RUNBOOK.md`, API specs):
- Write in clear, objective engineering prose suitable for technical acquisition due diligence.
- Explicitly document hardware dependencies, offline fallback behavior, and security controls.
- Avoid placeholder `TODO` blocks; flag incomplete hardware integrations (such as pending ESP32 sensor nodes) clearly as roadmap items.

---

## 5. Repository-Specific Antigravity 2.0 Perimeter (`blue-moon-portal`)
- **Module Boundary:** Scope all reads and edits to `blue-moon-portal` inside an isolated git worktree (`git worktree add ../wt-<task-name> -b agent/<task-name>`); never commit directly to `main` or `master`.
- **Zero-Trust MCP & HITL:** Enforce `network_posture: none`, `DIRECT_TOOLS` default-deny (`cat:` / `aether:` prefixes), `X-MCP-Version: 2026-07-28` (`HMAC-SHA256` loopback signing), `store: false` ZDR, and L1/L2/L3 HITL gates under the `24,000`-byte rule cap.
