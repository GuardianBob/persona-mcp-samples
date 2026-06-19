# persona-mcp-server — The 11-Stage Render Pipeline with Graceful Degradation

> **Feature:** A composable, linear transformation pipeline that turns a user message
> plus a persona's static trait vector into a compact, token-budgeted behavioral
> instruction — where **every stage is independently fault-isolated** so any single
> stage can fail without breaking the render.
>
> **Source file:** `src/tools/render.ts` (orchestration), with stages in
> `src/pipeline/*`

---

## The problem

The render is the hot path: it runs on every turn. It needs to do a lot — classify
the task, adjust the voice for that task, assess risk, detect emotional stance, scale
intensity by immersion, maybe fire a signature phrase, maybe inject an identity
anchor — and then emit a ≤40-token string.

Two competing requirements make this hard:

1. **Richness.** The output should reflect *all* of those signals.
2. **Robustness.** This code runs inside an MCP server on every turn. If any
   single heuristic throws — a malformed regex match, an unexpected empty array — the
   agent must **still get a usable voice instruction**, never an error.

The solution is a pipeline where each stage is a pure function that takes the current
trait dimensions and returns adjusted dimensions, and where the orchestrator treats
each stage as **optional and degradable.**

---

## How it works

`handleRender()` runs eleven ordered stages. Each stage that can fail is wrapped in
its own `try/catch` that, on failure, simply **keeps the previous stage's output**
and continues. The pipeline carries a "current best" set of dimensions forward; a
failed stage is a no-op, not a stop.

### The degradation pattern (the core idea)

Every transform stage follows the same shape: compute into a local, and only commit
if it succeeds.

```ts
// src/tools/render.ts — stages 1–6 run only when there is user input
let activeDimensions: Record<TraitDimension, number> = { ...artifacts.behavior.dimensions }

if (hasInput) {
  // Stage 1 — Task Classifier
  let classifiedDomain: TaskDomain = 'general'
  try {
    const classified = classifyTask(task_input!)
    classifiedDomain = classified.domain
    domain = classifiedDomain
  } catch {
    // stage failed — keep domain undefined, pipeline continues
  }

  // Stage 2 — Mode Router
  let routedDimensions = activeDimensions
  try {
    const routed = routeMode(activeDimensions, classifiedDomain)
    profile = routed.profile
    routedDimensions = routed.dimensions
  } catch {
    // stage failed — keep base dimensions
  }

  // Stage 3 — Risk Analyzer
  let riskLevel: RiskLevel = 'low'
  try {
    const riskResult = analyzeRisk(task_input!)
    riskLevel = riskResult.risk
    risk = riskLevel
  } catch {
    // stage failed — default low risk
  }

  // ... Stages 4–6 (Ambiguity, Risk Curve, Stance) follow the identical pattern
}
```

The discipline here is what makes it robust: **each stage initializes a safe default,
attempts its transform, and on any throw silently falls back to the value it already
had.** The `activeDimensions` accumulator is only ever advanced by a *successful*
stage. The worst case for a totally broken input is that the pipeline emits the
persona's raw, un-adjusted voice — which is still a perfectly valid instruction.

### The full stage sequence

| # | Stage | Module | Effect |
|---|-------|--------|--------|
| 1 | Task Classifier | `task-classifier.ts` | Classify input → domain (`debugging`, `deployment`, …) |
| 2 | Mode Router | `mode-router.ts` | Apply domain-specific trait deltas + pick a speech profile |
| 3 | Risk Analyzer | `risk-analyzer.ts` | Score operational risk of the request |
| 4 | Ambiguity Estimator | `ambiguity-estimator.ts` | Score how under-specified the request is |
| 5 | Risk Curve | `risk-curve.ts` | Damp chaos/sarcasm as risk & ambiguity rise |
| 6 | Stance Adapter | `stance-mapper.ts` | Shift voice for detected emotion (frustrated, urgent…) |
| 7 | Immersion Governor | `immersion-governor.ts` | Scale intensity by immersion + workload + urgency |
| 8 | Critical-risk clamp | inline | Hard-cap immersion when risk is `critical` |
| 9 | Rhetorical Selector | `rhetorical-apply.ts` | Maybe choose a signature phrase |
| 10 | Anchor Activation | `anchor-lookup.ts` | Maybe inject an identity-grounding quote |
| 11 | Build Instruction | inline | Assemble the final token-budgeted string |

### Stages are composable pure functions

The reason the pipeline reads so cleanly is that each stage is a **pure
`(dimensions, context) → dimensions` transform** with no shared mutable state. The
mode router is representative — sparse additive deltas, clamped to the invariant:

```ts
// src/pipeline/mode-router.ts (trimmed)
export function routeMode(
  baseDimensions: Record<TraitDimension, number>,
  domain: TaskDomain,
): RoutedDimensions {
  const { deltas, profile } = MODE_MAP[domain]
  const adjusted = {} as Record<TraitDimension, number>
  let anyDelta = false

  for (const dim of TRAIT_DIMENSIONS) {
    const base = baseDimensions[dim] ?? 0
    const delta = deltas[dim] ?? 0
    if (delta !== 0) anyDelta = true
    adjusted[dim] = Math.max(0, Math.min(1, base + delta))  // re-clamp to [0,1]
  }
  return { dimensions: adjusted, profile, domain, adjusted: anyDelta }
}
```

Because every stage outputs the **same shape** it consumes (a clamped dimensions
record), stages can be reordered, inserted, or skipped without rewriting their
neighbors. Stages 5 (risk curve) and 6 (stance) chain trivially — each just takes the
previous record and applies its own additive deltas:

```ts
// src/pipeline/risk-curve.ts (trimmed) — additive, clamped, sequential
for (const dim of TRAIT_DIMENSIONS) {
  const rd = riskDelta[dim] ?? 0
  const ad = ambiguityDelta[dim] ?? 0
  next[dim] = clamp(dimensions[dim] + rd + ad)
}
```

This is the **pipes-and-filters** pattern applied to behavioral state: a sequence of
small, total functions, each preserving the data contract of the stream.

### Stage 8: a safety clamp that overrides everything

One stage is deliberately *not* a soft heuristic. When the request is assessed as
`critical` risk, immersion is hard-cut by at least 50% relative to the session
baseline — a non-negotiable floor on how "in-character" the agent can get during a
genuine emergency:

```ts
// src/tools/render.ts — Stage 8
if (risk === 'critical') {
  effectiveImmersion = Math.min(effectiveImmersion, session.immersion * 0.5)
}
```

### Stages 9–10: probabilistic, conditional enrichment

The expensive, optional flourishes (a signature phrase, an identity anchor) only run
when immersion warrants and there's material to work with — and they too are wrapped
so a failure just means "no flourish this turn":

```ts
// src/tools/render.ts — Stage 9 (only above the immersion threshold)
let patternInstruction: string | undefined
if (effectiveImmersion > 0.5 && artifacts.speech.patterns.length > 0) {
  try {
    const patternResult = selectPattern(/* … */)
    if (patternResult) {
      sessionStore.recordPatternUse(session_id, 'primary', patternResult.patternKey)
      patternInstruction = renderPatternInstruction(patternResult.pattern)
    }
  } catch {
    // stage failed — no pattern this turn
  }
}
```

### Stage 11: assemble within a token budget tied to immersion

The terminal stage is the only one that always runs. It branches on the
*final* immersion to produce either a tight one-liner (≤40 tokens) or a richer
directive (≤80 tokens), and folds the top-3 traits in as compact signals:

```ts
// src/tools/render.ts (trimmed) — minimal-mode branch
if (immersion <= 0.5) {
  const regShort = truncateSentence(register, 20, 50)
  const traits = topTraits(dims, 3)  // "confidence(0.9), assertiveness(0.7), sarcasm(0.5)"
  let instruction = `You ARE ${displayName}. Voice: ${regShort} Rhythm: ${rhythmShort} Traits: ${traits}.`
  if (dims.sarcasm > 0.6)   instruction += ' [ironic tone]'
  if (dims.verbosity < 0.3) instruction += ' [compress output]'
  if (dims.formality > 0.7) instruction += ' [formal register]'
  return instruction
}
```

### Transparent return envelope

The handler returns not just the instruction but **every signal it computed** —
domain, profile, stance, risk, ambiguity, anchor — using conditional spread so
absent signals are simply omitted. This makes the pipeline fully observable and
testable from the outside:

```ts
// src/tools/render.ts
return {
  ok: true,
  instruction,
  persona_id,
  immersion: effectiveImmersion,
  ...(domain    !== undefined && { domain }),
  ...(profile   !== undefined && { profile }),
  ...(stance    !== undefined && { stance }),
  ...(risk      !== undefined && { risk }),
  ...(ambiguity !== undefined && { ambiguity }),
  ...(anchorResult !== undefined && { anchor: anchorResult }),
}
```

---

## Why this is clever

- **Fault isolation per stage.** Eleven heuristics, each in its own `try/catch`,
  means the blast radius of any bug is exactly one stage. The pipeline *always*
  produces output.
- **Monotonic degradation.** Stages only ever *advance* the accumulator on success.
  The degenerate path is the persona's raw voice — always valid, never an error.
- **Uniform data contract.** Every transform is `(clampedDims) → clampedDims`, so
  stages compose, reorder, and unit-test in isolation. Classic pipes-and-filters.
- **Soft heuristics vs. hard safety.** Most stages are probabilistic nudges, but the
  critical-risk clamp (Stage 8) is an unconditional override — the design knows which
  rules are advisory and which are non-negotiable.
- **Observable by construction.** The return envelope surfaces every intermediate
  signal, so the pipeline's reasoning is inspectable from a single tool response.

## Business impact

- **Reliability on the hot path.** An MCP tool that throws degrades the entire agent
  turn. Per-stage isolation makes a hard failure essentially impossible — the feature
  that most directly protects end-user experience.
- **Context-appropriate behavior.** The same persona automatically gets more
  disciplined for deployments and debugging and more playful for brainstorming,
  without the user toggling anything.
- **Cheap extensibility.** Adding a 12th signal is a new pure function plus one
  `try/catch` block — no rewrite of existing stages, no new failure modes introduced
  to the others.

## Trade-offs / honest notes

- Silent `catch {}` blocks trade diagnosability for robustness; in production you'd
  likely want a debug counter per stage. The code accepts this consciously on the
  hot path.
- The 11 stages are hand-wired in sequence rather than data-driven from an array of
  stage functions, so the ordering lives in code. Given the stage-specific wiring of
  outputs (e.g. `profile` feeds Stage 9), this is a reasonable readability trade.
- `render.ts` and `render-multi.ts` duplicate the stage sequence (see the
  render-multi sample) — an intentional decision to avoid a premature shared
  abstraction.
