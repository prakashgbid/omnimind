# DEPRECATED — omnimind

**This repo is deprecated as of 2026-07-08.**

## Reason

OmniMind was an autonomous AI experiment — a Python-based "human-like thinking AI system" with continuous background cognition, adaptive learning, LangGraph multi-agent orchestration, and multi-model support (Ollama + OpenAI). Its agent-orchestration and persistent-memory intent has been subsumed by **`caia`**, which now provides those primitives in TypeScript (Conductor engine, `@caia/architect-kit`, `@caia/chain-runner`, orchestrator memory / secrets / events packages).

Last human commit was around 2026-01-06 — well before the 2026-04-28 CAIA lift when all agent work consolidated into `caia`. This repo represents an earlier exploration in the same design space.

## Superseded by

- **`prakashgbid/caia`** — the multi-agent AI platform. Every core capability OmniMind attempted (continuous thinking, adaptive learning, multi-agent orchestration, persistent memory) has an equivalent inside CAIA — though CAIA's is TypeScript + Claude-first rather than Python + multi-provider.
- Sibling repos in the same space also being archived/paused: `sats-agents-system`, `orchestra`, `app-development-platform`.

## Historical value

Left archived read-only for reference. The **continuous-thinking-engine** idea (background cognitive processing) is distinctive — if that architecture is ever revived, this repo's Python implementation is a starting reference. The persistent-ai-memory module (extracted as standalone per one of the last commits) may also be a useful reference. But do not build from this code today.

---

*Deprecated 2026-07-08 as part of the non-Stolution pause pass.*
