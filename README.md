# persona-mcp-server — Engineering Sample Index

**Project:** `persona-mcp-server` — a Model Context Protocol (MCP) server that compiles
character "personas" into compact artifacts and renders ≤40-token behavioral
instructions for AI coding agents on every turn.

**Stack:** TypeScript (ESM), `@modelcontextprotocol/sdk`, Zod, Vitest.
**Architecture in one line:** a build-time *compiler* distills verbose persona YAML
into binary/JSON artifacts; a runtime *render pipeline* assembles token-budgeted voice
instructions from those artifacts.

This folder contains seven deep-dive write-ups of the five most technically
significant features (the #5 slot is a two-way tie, so both entries are included).
Each file pairs real, trimmed source excerpts with design rationale, business impact,
and honest trade-offs.

---

## Ranked features

| Rank | Feature | What makes it notable | Write-up |
|------|---------|-----------------------|----------|
| **1** | **Compile-time compression pipeline** | Encodes a personality as a fixed 40-byte `Float32Array`; moves all expensive analysis off the per-turn hot path. The product's core economic thesis. | [01 — Compile-Time Compression](./persona-mcp-server-01-compile-time-compression.md) |
| **2** | **11-stage render pipeline w/ graceful degradation** | Pipes-and-filters over behavioral state; every stage is fault-isolated so the render can never throw. | [02 — Render Pipeline & Graceful Degradation](./persona-mcp-server-02-render-pipeline-graceful-degradation.md) |
| **3** | **Immersion governor** | Control-system that auto-suppresses persona "play" during high-urgency / high-risk work (additive domain bias × multiplicative urgency damping). | [03 — Immersion Governor](./persona-mcp-server-03-immersion-governor.md) |
| **4** | **Trait-vector blending** | Weighted-centroid merge of 2–5 personalities into one bounded, auditable voice vector; unit-value pass-through for solos. | [04 — Trait-Vector Blending](./persona-mcp-server-04-trait-vector-blending.md) |
| **5 (tie)** | **`render-multi` ephemeral isolation** | Adapter pattern lets stateful pipeline functions run against an in-memory, per-persona cooldown backend — N personas, one call, zero session mutation. | [05 — render-multi Ephemeral Isolation](./persona-mcp-server-05-render-multi-ephemeral-isolation.md) |
| **5 (tie)** | **Probabilistic rhetorical pattern selection** | Immersion × profile-affinity scoring with a hard anti-repetition rule and a deterministic non-empty fallback. | [06 — Rhetorical Pattern Selection](./persona-mcp-server-06-rhetorical-pattern-selection.md) |
| **5 (tie)** | **Identity-anchor system** | Anti-drift: compile-time keyword extraction → runtime Jaccard relevance match → ordered probability + cooldown gating. | [07 — Identity-Anchor System](./persona-mcp-server-07-identity-anchor-system.md) |

> The top four are unambiguous standouts. The #5 slot was a genuine three-way tie of
> comparable sophistication, so all three runtime voice-shaping mechanisms are
> documented rather than arbitrarily cutting two.

---

## Suggested reading order

- **For breadth (10 min):** read this page, then [#1](./persona-mcp-server-01-compile-time-compression.md)
  and [#2](./persona-mcp-server-02-render-pipeline-graceful-degradation.md) — together
  they cover the compiler/runtime split that defines the whole system.
- **For systems-design depth:** [#3 Immersion Governor](./persona-mcp-server-03-immersion-governor.md)
  and [#5 render-multi](./persona-mcp-server-05-render-multi-ephemeral-isolation.md) —
  best showcases of control-flow and design-pattern judgment.
- **For algorithms / math:** [#4 Blending](./persona-mcp-server-04-trait-vector-blending.md),
  [#6 Pattern Selection](./persona-mcp-server-06-rhetorical-pattern-selection.md), and
  [#7 Anchors](./persona-mcp-server-07-identity-anchor-system.md).

## How to read each write-up

Every file follows the same structure: **the problem → how it works (annotated real
excerpts) → why it's clever → business impact → trade-offs / honest notes.** Source
paths are cited inline so any excerpt can be verified against the repository.
