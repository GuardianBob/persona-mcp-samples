# persona-mcp-server — The Immersion Governor (Workload- & Urgency-Aware Modulation)

> **Feature:** A control system that automatically dials a persona's expressive
> intensity up or down based on **what kind of work is happening** and **how urgent
> the language is** — so the system gets quieter and more disciplined exactly when the
> stakes are highest.
>
> **Source file:** `src/pipeline/immersion-governor.ts`

---

## The problem

A character-voiced coding agent is delightful when you're brainstorming and
infuriating when production is on fire. "Immersion" — how strongly the persona's
quirks bleed into the output — needs to be **context-sensitive**, not a fixed knob
the user has to remember to turn down before every incident.

The governor solves this by treating immersion as a *governed* signal: the user (or
session) sets a baseline, and the governor then applies automatic, bounded
adjustments derived from the task domain and the urgency of the request itself.

This is a literal **governor** in the control-systems sense: a feedback mechanism
that constrains a process from over-running its safe envelope.

---

## How it works

The governor composes two independent adjustment sources on top of the base
immersion, in a defined order, then clamps:

```
afterDomain  = clamp(base_immersion + domainDelta(domain))
afterUrgency = afterDomain × (1 − urgency_score)
immersion    = clamp(afterUrgency)
```

```ts
// src/pipeline/immersion-governor.ts
export function adjustImmersion(
  base_immersion: number,
  domain?: TaskDomain,
  task_input?: string,
): GovernorResult {
  const delta = domain ? domainDelta(domain) : 0
  const afterDomain = Math.max(0, Math.min(1, base_immersion + delta))

  const urgency_score = task_input ? detectUrgency(task_input) : 0
  const afterUrgency = afterDomain * (1 - urgency_score)

  const immersion = Math.max(0, Math.min(1, afterUrgency))

  return { immersion, urgency_score, domain_adjustment: delta }
}
```

The choice of operators matters and is deliberate:

- **Domain adjustment is additive** (`+ delta`) — a fixed, modest bias for a category
  of work.
- **Urgency is multiplicative** (`× (1 − urgency_score)`) — it can *scale immersion all
  the way to zero* when the language is screaming. A multiplicative damper is the
  right tool when the signal must be able to fully suppress, not merely nudge.

### Workload awareness: some domains are inherently high-stakes

Deployment work warrants less whimsy; brainstorming warrants more. The governor
encodes this as a tiny, declarative delta table — trivial to read, trivial to extend:

```ts
// src/pipeline/immersion-governor.ts
/** Domains that warrant auto-reducing immersion (high-stakes / precision work) */
const REDUCE_DOMAINS = new Set<TaskDomain>(['deployment'])

/** Domains that warrant auto-increasing immersion (creative / exploratory work) */
const INCREASE_DOMAINS = new Set<TaskDomain>(['brainstorming'])

const DOMAIN_REDUCE_DELTA = -0.2
const DOMAIN_INCREASE_DELTA = +0.15

export function domainDelta(domain: TaskDomain): number {
  if (REDUCE_DOMAINS.has(domain)) return DOMAIN_REDUCE_DELTA
  if (INCREASE_DOMAINS.has(domain)) return DOMAIN_INCREASE_DELTA
  return 0
}
```

### Urgency scoring: read the room from the words

The second input is derived straight from the user's language. A weighted set of
regex markers is summed and clamped to `[0, 1]`. The weights are calibrated so that a
single strong phrase ("production down", "outage", "emergency") nearly zeroes out the
persona, while a soft marker ("blocking") only trims it:

```ts
// src/pipeline/immersion-governor.ts
const URGENCY_MARKERS: Array<{ pattern: RegExp; weight: number }> = [
  { pattern: /\basap\b/i,                  weight: 0.4  },
  { pattern: /\bproduction\s+down\b/i,     weight: 0.5  },
  { pattern: /\bcritical\b/i,              weight: 0.35 },
  { pattern: /\burgent(ly)?\b/i,           weight: 0.35 },
  { pattern: /\boutage\b/i,                weight: 0.5  },
  { pattern: /\bincident\b/i,              weight: 0.3  },
  { pattern: /\bblocking\b/i,              weight: 0.25 },
  { pattern: /\bon\s+fire\b/i,             weight: 0.4  },
  { pattern: /\bemergency\b/i,             weight: 0.5  },
  { pattern: /\bsev[\s-]?[12]\b/i,         weight: 0.45 },
  // …
]

/** Compute urgency score ∈ [0, 1] from user input. Weights are additive, clamped to 1. */
export function detectUrgency(input: string): number {
  let score = 0
  for (const { pattern, weight } of URGENCY_MARKERS) {
    if (pattern.test(input)) score += weight
  }
  return Math.min(1, score)
}
```

Because markers are additive, **stacked urgency compounds** — "urgent production
outage" hits three patterns and saturates the score, collapsing immersion to ~0. No
ML, no latency, fully deterministic and unit-testable.

### Immersion as a probability multiplier downstream

The governed immersion value isn't just cosmetic — it's the knob that gates the
*probabilistic* flourishes elsewhere in the pipeline. The governor exposes the exact
formulas, and the quadratic on anchors is the interesting one:

```ts
// src/pipeline/immersion-governor.ts
/** P(anchor) = relevance × immersion² × rarity_bias */
export function anchorProbability(relevance: number, immersion: number, rarity_bias: number): number {
  return relevance * immersion * immersion * rarity_bias
}

/** P(pattern) = pattern.render_probability × immersion */
export function patternProbability(pattern: SpeechPatternLike, immersion: number): number {
  return pattern.render_probability * immersion
}
```

The **`immersion²`** term on anchors is a design choice: identity anchors are the
heaviest, most attention-grabbing flourish, so their firing probability should fall
off *faster* than linearly as immersion drops. At immersion 0.5 the quadratic already
cuts anchor probability to a quarter; speech patterns (linear) only halve. The system
gets disproportionately more restrained about its loudest behaviors first.

### Reinforced by a hard clamp upstream

The governor provides *soft, graduated* control. The render pipeline pairs it with a
*hard* floor for genuine emergencies (assessed `critical` risk), so the two layers —
one continuous, one categorical — back each other up:

```ts
// src/tools/render.ts — Stage 8, immediately after the governor runs
if (risk === 'critical') {
  effectiveImmersion = Math.min(effectiveImmersion, session.immersion * 0.5)
}
```

---

## Why this is clever

- **Right operator for each signal.** Additive domain bias (a nudge) vs.
  multiplicative urgency damping (can fully suppress) — the math encodes intent.
- **Quadratic falloff on the loudest behavior.** `immersion²` makes anchors retreat
  faster than ordinary patterns, so the system quiets its most disruptive flourishes
  first as conditions tighten.
- **Deterministic "reading the room."** Weighted regex markers turn natural-language
  urgency into a bounded scalar with zero model latency and full testability.
- **Composable & bounded.** Two independent adjustment sources combine in a fixed
  order and are clamped at the boundary, so the output is always a legal
  `[0, 1]` immersion no matter how the inputs stack.
- **Defense in depth.** A soft continuous governor plus a hard categorical clamp means
  no single misfire can leave the agent inappropriately theatrical during an incident.

## Business impact

- **Tone-safety is the trust feature.** The single fastest way to make a
  character-voiced agent feel unprofessional is to have it crack jokes during an
  outage. The governor makes appropriate restraint *automatic and default* rather
  than something the user must remember.
- **Zero added latency.** All adjustments are arithmetic and regex — no model call —
  so this safety layer is effectively free on every turn.
- **Tunable by non-engineers.** The domain sets and the urgency marker/weight table
  are flat declarations; product can adjust behavior without touching control flow.

## Trade-offs / honest notes

- Urgency detection is keyword-based, so it can be fooled by phrasing that lacks the
  listed markers (or over-trigger on a quoted log line). It's a pragmatic 80/20
  heuristic, explicitly not an NLP classifier.
- The reduce/increase domain sets are currently a single domain each (`deployment`,
  `brainstorming`); the structure (a `Set` + delta constant) is built to grow but is
  conservatively populated.
- Marker weights are hand-tuned constants. They're readable and adjustable, but
  there's no calibration harness in this module to validate them against real
  transcripts.
