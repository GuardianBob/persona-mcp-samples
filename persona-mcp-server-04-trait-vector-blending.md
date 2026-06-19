# persona-mcp-server — Trait-Vector Blending (Weighted Centroid Merge)

> **Feature:** A small linear-algebra primitive that merges 2–5 personalities into a
> single coherent voice by computing a **weighted centroid** of their trait vectors —
> turning "70% Donnie + 30% Greybeard" into one well-defined 10-dimensional behavioral
> profile.
>
> **Source file:** `src/pipeline/vector-blend.ts`

---

## The problem

The system models every personality as a point in a 10-dimensional behavioral space
(`formality, verbosity, assertiveness, patience, confidence, empathy, sarcasm,
challenge, metaphor, chaos`). Representing a *blend* of personalities then becomes a
clean geometric question: **where, in that space, does a weighted mix of these points
land?**

Because personalities are vectors rather than prose, "mixing" two of them is no longer
a hand-wavy prompt-engineering exercise — it's a centroid calculation with provable
properties (bounded output, weight-proportional influence, order independence).

---

## How it works

The blend is a weighted average across each dimension, normalized by the total weight
so that absolute weight magnitudes don't matter — only their *ratios* do:

```
result[i] = Σ(persona[i] × weight) / Σ(weights)
```

```ts
// src/pipeline/vector-blend.ts (trimmed)
export function blendVectors(entries: BlendEntry[]): BlendResult {
  if (entries.length < 2) throw new Error(`blendVectors requires at least 2 entries, got ${entries.length}`)
  if (entries.length > 5) throw new Error(`blendVectors supports at most 5 entries, got ${entries.length}`)

  // Filter out zero/negative weights — they contribute nothing
  const active = entries.filter(e => e.weight > 0)
  if (active.length === 0) throw new Error('All blend weights are zero or negative — cannot produce a blend')

  const totalWeight = active.reduce((sum, e) => sum + e.weight, 0)

  const DIM_COUNT = TRAIT_DIMENSIONS.length // 10
  const blended = new Array<number>(DIM_COUNT).fill(0)

  for (const entry of active) {
    const norm = entry.weight / totalWeight                 // normalize once per persona
    for (let i = 0; i < DIM_COUNT; i++) {
      blended[i] += (entry.vector[i] ?? 0) * norm           // accumulate weighted contribution
    }
  }

  // Clamp to [0, 1] — preserve the dimension invariant
  const clamped = blended.map(v => Math.max(0, Math.min(1, v))) as TraitVector
  // …
}
```

### Design decisions worth highlighting

**1. Normalize-then-accumulate, not accumulate-then-divide.** Each persona's weight is
divided by the total *once*, up front, and the normalized fraction is multiplied
through. Mathematically identical to summing and dividing at the end, but it keeps
the running accumulator in `[0, 1]` territory throughout and makes the
"contribution fraction" an explicit, inspectable quantity.

**2. Weights are ratios, not absolutes.** Because of the `/ totalWeight`
normalization, `{0.7, 0.3}`, `{7, 3}`, and `{70, 30}` all produce the **identical**
blend. Callers don't have to make weights sum to anything — the function handles it.
This is a small API-ergonomics win that removes a whole class of caller bugs.

**3. Defensive on the inputs that actually matter.** Zero/negative weights are
silently dropped (they're meaningless in a centroid), but an *all-empty* result
throws rather than returning a garbage zero-vector. The arity bounds (2–5) are
enforced with explicit, descriptive errors.

**4. The output is self-documenting.** Rather than returning a bare vector, the
function returns a rich result that explains *how* the blend was formed — the clamped
vector, a labelled dimension map, the normalized weights actually used, and which
personas contributed:

```ts
// src/pipeline/vector-blend.ts (trimmed)
return {
  vector: clamped,
  dimensions,                         // { formality: 0.62, verbosity: 0.41, … }
  normalized_weights,                 // { donnie: 0.7, greybeard: 0.3 }
  contributing_ids: active.map(e => e.id),
}
```

This makes a blend **auditable**: a reviewer (or a test) can see that
`donnie:0.7 + greybeard:0.3` actually mapped to specific dimension values, and that no
zero-weight persona snuck in.

### A uniform interface via a solo pass-through

A subtle but important touch: the module ships a `wrapSolo()` helper that dresses a
*single* persona's vector in the exact same `BlendResult` shape. This lets every
downstream render path accept "a blend" uniformly — a solo persona is just a blend of
one, with weight `1.0`:

```ts
// src/pipeline/vector-blend.ts
/** Single-persona pass-through — returns the persona's vector as a BlendResult. */
export function wrapSolo(id: string, vector: TraitVector): BlendResult {
  const dimensions = {} as Record<TraitDimension, number>
  for (let i = 0; i < TRAIT_DIMENSIONS.length; i++) {
    dimensions[TRAIT_DIMENSIONS[i]] = Number(vector[i].toFixed(4))
  }
  return {
    vector,
    dimensions,
    normalized_weights: { [id]: 1.0 },
    contributing_ids: [id],
  }
}
```

This is the **null-object / unit-value** pattern: by making "one persona" a
first-class case of "a blend," the calling code has no `if (solo) … else (blend) …`
fork. Everything is a `BlendResult`.

### Where blend state lives

The activated blend is persisted into the session as a sorted primary/secondary slot
pair carrying their normalized weights, so subsequent renders operate on the merged
profile:

```ts
// src/store/session-store.ts (trimmed) — highest-weight persona becomes primary
const sorted = [...personas].sort((a, b) => b.weight - a.weight)
const totalWeight = sorted.reduce((s, p) => s + p.weight, 0)
const makeSlot = (p) => ({
  persona_id: p.persona_id,
  blend_weight: totalWeight > 0 ? p.weight / totalWeight : 0,
  // … fresh cooldown/history state per slot
})
session.primary   = makeSlot(sorted[0])
session.secondary = makeSlot(sorted[1])
```

---

## Why this is clever

- **Personality as geometry.** Modeling a character as a point in trait-space turns
  the fuzzy idea of "mixing two voices" into a centroid computation with provable,
  bounded behavior.
- **Ratio-invariant weights.** Normalization means callers express *relative*
  emphasis and never have to make weights sum to 1 — fewer footguns at the API edge.
- **Auditable output.** Returning normalized weights + contributing IDs + a labelled
  dimension map makes every blend explainable and testable, not a black box.
- **Unit-value uniformity.** `wrapSolo()` lets a single persona masquerade as a
  one-element blend, eliminating special-case branching across every render path.
- **Invariant preservation.** Clamping the result to `[0, 1]` keeps the merged vector
  in the same legal space as a source vector, so blends and solos are
  indistinguishable to downstream stages.

## Business impact

- **Combinatorial range from a fixed roster.** N base personas yield an effectively
  continuous space of mixed voices, multiplying the product's expressive range
  without authoring a single new character.
- **Predictable, demoable behavior.** Because the math is deterministic and the result
  is self-describing, a blended voice can be reproduced and explained on demand —
  valuable for trust and for QA.
- **Cheap to compose.** A blend is a few multiply-accumulates over 10 numbers; it adds
  no meaningful latency and composes cleanly with the rest of the render pipeline.

## Trade-offs / honest notes

- A centroid is a *linear* mix. Some personality dimensions may not blend linearly in
  perceived voice (e.g. averaging high-sarcasm and zero-sarcasm yields "mild sarcasm,"
  which may read as neither character). The model accepts linearity for tractability.
- The blend collapses to two active slots (primary/secondary) in session state even
  though `blendVectors` accepts up to five; the vector math supports five, the
  session persistence is the current limiter.
- Clamping after summation can hide saturation — two personas both at `0.9` on a
  dimension average to `0.9`, but additive pipelines downstream could push past 1 and
  silently clip. The clamp is correct here but worth knowing when reasoning about the
  full chain.
