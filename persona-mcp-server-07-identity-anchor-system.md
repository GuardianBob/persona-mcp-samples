# persona-mcp-server — The Identity-Anchor System (Extract → Match → Cooldown-Gate)

> **Feature:** A two-phase mechanism that keeps a long-running persona from "drifting"
> out of character: at **compile time** it mines a character's source for
> identity-bearing quotes and tags each with rich activation metadata; at **runtime**
> it relevance-matches those quotes to the user's message and injects one — but only
> when probability *and* a cooldown gate both allow it.
>
> **Source files:** `src/compiler/anchor-extractor.ts`,
> `src/pipeline/anchor-lookup.ts`, `src/pipeline/cooldown-gate.ts`

---

## The problem

Over a long session, an LLM persona gradually regresses toward generic-assistant
voice. The fix is to occasionally re-inject a strong, identity-defining line — a
"this is who I am" quote — to re-ground the voice. But doing that well requires
solving three sub-problems:

1. **Which lines are identity-bearing?** (Not every sentence defines a character.)
2. **When is a given anchor *relevant*** to what the user just asked?
3. **How do you avoid over-injecting** the same heavy line until it becomes a tic?

The system answers these with keyword-triggered extraction, lexical relevance
matching, and a dual probability+cooldown gate.

---

## How it works

### Phase 1 (compile time) — mine and enrich anchors

The extractor scans three ordered sources — behavioral `rules`, `signature_phrases`,
and `dialog_examples` — splits them into candidate sentences, and keeps only those
containing a **trigger keyword** that signals an identity statement:

```ts
// src/compiler/anchor-extractor.ts
const TRIGGER_KEYWORDS = [
  'always', 'never', 'hope', 'trust', 'control',
  'must', 'failure', 'risk', 'belief', 'principle',
] as const

function hasTriggerKeyword(text: string): boolean {
  const lower = text.toLowerCase()
  return TRIGGER_KEYWORDS.some((kw) => lower.includes(kw))
}
```

The choice of keywords is the insight: words like *always / never / must / principle /
trust* are linguistic markers of **self-definition and values**. Filtering on them is
a cheap, explainable proxy for "this sentence reveals character."

Each surviving quote is enriched into a fully-specified `AnchorEntry` whose metadata
is **derived from the persona's trait vector** — so a high-chaos character's anchors
behave differently from a formal one's. Two derivations are especially neat:

```ts
// src/compiler/anchor-extractor.ts
/** High chaos + sarcasm → rare/surprising; high formality → more frequent. 1.0 = very rare. */
function deriveRarityBias(vector: TraitVector): number {
  const [formality, , , , , , sarcasm, , , chaos] = vector
  const rarity = chaos * 0.4 + sarcasm * 0.3 - formality * 0.2
  return Math.min(1.0, Math.max(0.0, rarity + 0.3))
}

/** Rarer anchors get longer cooldowns: 2 turns (common) → 12 turns (rare). */
function deriveCooldown(rarityBias: number): number {
  return Math.round(2 + rarityBias * 10)
}
```

So **rarity and cooldown are coupled by construction**: a surprising line is also one
the system waits longer to reuse, which is exactly what makes it stay surprising.
Activation contexts are inferred from the same trigger keywords, giving each anchor a
semantic label set for later matching:

```ts
// src/compiler/anchor-extractor.ts (trimmed) — keyword → semantic context
const contextMap: Record<string, string> = {
  always: 'habitual_behavior', never: 'hard_constraint', trust: 'trust_evaluation',
  control: 'control_assertion', failure: 'failure_handling', risk: 'risk_assessment',
  principle: 'value_statement', /* … */
}
```

### Phase 2 (runtime, match) — lexical relevance via Jaccard overlap

At render time, the user's input is matched against every anchor using **Jaccard-style
token overlap** between the input and the anchor's quote+contexts. The overlap is
normalized by the *anchor's* token count, biasing toward concise, on-topic anchors:

```ts
// src/pipeline/anchor-lookup.ts
function tokenize(text: string): Set<string> {
  return new Set(text.toLowerCase().replace(/[^a-z0-9\s]/g, ' ').split(/\s+/).filter(t => t.length > 1))
}

function jaccardOverlap(inputTokens: Set<string>, anchorTokens: Set<string>): number {
  if (anchorTokens.size === 0) return 0
  let overlap = 0
  for (const token of anchorTokens) {
    if (inputTokens.has(token)) overlap++
  }
  return overlap / anchorTokens.size   // fraction of the anchor that the input covers
}

export function lookupAnchors(input: string, anchors: IdentityAnchors, topK = 3): AnchorMatch[] {
  if (!input.trim() || anchors.anchors.length === 0) return []
  const inputTokens = tokenize(input)
  const scored = anchors.anchors.map((anchor, anchorIndex) => ({
    anchorIndex, anchor, relevance: jaccardOverlap(inputTokens, anchorTokens(anchor)),
  }))
  return scored.sort((a, b) => b.relevance - a.relevance).slice(0, topK)
}
```

This is a deliberately **dependency-free** relevance function. The type system even
reserves a 384-dim embedding slot on every anchor (`all-MiniLM-L6-v2`-shaped, zeroed
for now) so the lexical matcher can later be swapped for semantic similarity **without
changing the artifact format** — a forward-compatible seam:

```ts
// src/compiler/anchor-extractor.ts
/** Placeholder until a real embedder is available — keeps the artifact schema stable. */
function zeroEmbedding(): number[] { return new Array(384).fill(0) }
```

### Phase 2 (runtime, gate) — probability × cooldown, in that order

A top match is *not* automatically injected. It must clear two independent gates. The
**cooldown gate runs first** (cheap, deterministic) so a recently-used anchor is
skipped before any probability math:

```ts
// src/tools/render.ts — Stage 10 (anchor activation)
const matches = lookupAnchors(task_input!, artifacts.anchors, 3)
for (const match of matches) {
  const { anchorIndex, anchor, relevance } = match
  // Gate 1 — cooldown: skip if this anchor is still resting
  if (sessionStore.isAnchorOnCooldown(session_id, 'primary', anchorIndex, anchor.cooldown)) continue
  // Gate 2 — probability: relevance × immersion² × rarity_bias must clear threshold
  const score = anchorProbability(relevance, effectiveImmersion, anchor.rarity_bias)
  if (score >= 0.4) {
    sessionStore.recordAnchorUse(session_id, 'primary', anchorIndex)
    anchorResult = { quote: anchor.quote, position: anchor.injection_position }
    break
  }
}
```

The probability formula `relevance × immersion² × rarity_bias` ties the three phases
together: lexical relevance (match phase), session intensity (governor), and the
compile-time rarity bias all must align for a heavy line to fire — and the **squared
immersion** term makes anchors retreat quickly when the session calms down.

The cooldown gate itself is offered in two flavors — a hard boolean and a smooth
exponential-decay availability — so callers can choose a crisp or graded policy:

```ts
// src/pipeline/cooldown-gate.ts
const MS_PER_TURN = 30_000

export function isAnchorAvailable(lastUsedMs: number | undefined, cooldownTurns: number, nowMs = Date.now()): boolean {
  if (lastUsedMs === undefined) return true
  return nowMs - lastUsedMs >= cooldownTurns * MS_PER_TURN
}

/** availability = 1 − e^(−turns_since_last / cooldown) — a soft, continuous gate. */
export function anchorAvailability(lastUsedMs: number | undefined, cooldownTurns: number, nowMs = Date.now()): number {
  if (lastUsedMs === undefined) return 1.0
  if (cooldownTurns <= 0) return 1.0
  const turnsSince = (nowMs - lastUsedMs) / MS_PER_TURN
  return 1 - Math.exp(-turnsSince / cooldownTurns)
}
```

---

## Why this is clever

- **Keyword-triggered extraction as a character proxy.** Filtering candidate lines on
  *always/never/must/principle/trust* is a cheap, explainable heuristic for "this
  sentence defines who the character is" — no model required at compile time.
- **Trait-coupled metadata.** Rarity and cooldown are *derived from the same trait
  vector and from each other*, so rarer lines automatically rest longer — the metadata
  is internally consistent rather than hand-set.
- **Dependency-free relevance with a future-proof seam.** Jaccard overlap needs no
  libraries, while the pre-reserved 384-dim embedding field lets a semantic matcher
  drop in later without touching the artifact schema.
- **Ordered dual gating.** Cheap deterministic cooldown first, probabilistic score
  second — short-circuiting avoids needless math and guarantees heavy lines can't
  cluster.
- **Two cooldown policies, one module.** A hard boolean and a smooth exponential-decay
  curve coexist, letting different call sites pick crisp vs. graded behavior.

## Business impact

- **Combats persona drift — the core quality risk** of a long-session character agent.
  Periodic, *relevant* re-grounding is what keeps a voice recognizable over hundreds
  of turns instead of melting into generic-assistant tone.
- **No runtime model dependency.** Extraction and matching are pure string/vector
  work, so the anti-drift system adds no inference cost or external service to the hot
  path.
- **Tasteful by default.** Cooldowns and rarity bias mean the strongest lines stay
  rare and impactful rather than becoming catchphrase spam — protecting the
  "charming, not grating" line the whole product depends on.

## Trade-offs / honest notes

- Trigger-keyword extraction will miss identity lines that don't use the listed words
  and could admit off-topic sentences that happen to contain them — a recall/precision
  trade chosen for simplicity and explainability.
- Jaccard overlap is purely lexical: it can't see that "ship it" and "deploy to prod"
  are related. The reserved embedding field is the intended upgrade path, but today
  the matcher is bag-of-words.
- Cooldown is measured in wall-clock ms (`30_000 ms/turn`) as a stand-in for "turns,"
  so unusually fast or slow sessions don't map perfectly to a true turn count.
- The render path uses the session's hard boolean gate; the elegant exponential-decay
  `anchorAvailability()` is implemented but not yet wired into the main pipeline.
