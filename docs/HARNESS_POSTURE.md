# Coastal Alpine Tech (CAT) — Agent Harness Posture

- **Maintainer:** Founder, Coastal Alpine Tech (CAT)
- **Last Synced:** 2026-12-07
- **Catalogue Posture:** 242 versioned skill definitions across 5 verified Consultancy Pack manifests (canonical LF SHA-256 verified in CI)
- **Progressive Disclosure:** Deterministic frontmatter-only skill index (`INDEX.json`) verified fail-closed in CI so agents route without loading full procedure bodies
- **Compliance Gates Active:**
  - **Gate A:** NZ Privacy Act 2020 IPP 3A indirect collection controls & Te Mana Raraunga alignment
  - **Gate B:** MCP `2026-07-28` protocol pin, Feb 1, 2027 Google Workspace REST cutover guard, `/mcp/v1` HITL elicitation (blocking `/mcp/v1self`), namespace isolation (`<= 24` tools), and `<= 2` endpoints / 118k-token Workspace scoping guard
  - **Gate C:** Sept 2026 NZ Public Service GenAI procurement matrix & grounded citation checks (`FACT` / `INFERENCE` / `UNKNOWN`)
- **Autonomy Ceiling:** Human-in-the-Loop (L1–L3) enforced — agents inform, draft, prepare, monitor, and remind; humans advise, decide, sign, file, send, pay, and actuate. Private procedure bodies, methods, and prices remain in private harness storage.
