# persona-mcp-server — Probabilistic Rhetorical Pattern Selection with Variety Enforcement

> **Feature:** A stochastic selector that decides *whether* and *which* signature
> phrase a persona uses on a given turn — combining immersion-scaled probability,
> task-profile affinity, and a hard **anti-repetition** rule, with a deterministic
> fallback so it never returns nothing when it should return something.
>
> **Source files:** `src/pipeline/rhetorical-apply.ts`,
> `src/store/session-store.ts` (variety history)

---

## The problem

Signature phrases are what make a persona feel alive — but they're also what makes a
persona feel like a broken record if overused. A good selector needs to satisfy three
goals that pull against each other:

1. **Variability** — the same phrase shouldn't fire every turn (or feel scripted).
2. **Context-fit** — an assertive code-review turn should favor punchy, structured
   phrasing; a reflective brainstorm should favor exploratory phrasing.
3. **No dead air at high immersion** — when the persona *should* speak with flourish,
   the selector must reliably produce a phrase, not occasionally whiff.

The implementation reconciles these with a scored probabilistic roll, an explicit
variety cooldown, and a deterministic "best candidate" fallback.

---

## How it works

The selector scores every eligible pattern, performs a probabilistic roll, and falls
back deterministically if no roll passes. The scoring fuses two independent signals:

```
score = P(pattern, immersion) × profileAffinity(pattern, profile)
```

### Signal 1 — immersion-scaled base probability

Each compiled pattern carries a `render_probability` (derived at compile time from the
persona's chaos/sarcasm/verbosity). At runtime that's linearly scaled by immersion, so
a calm session naturally suppresses flourishes:

```ts
// src/pipeline/immersion-governor.ts
/** P(pattern) = pattern.render_probability × immersion */
export function patternProbability(pattern: SpeechPatternLike, immersion: number): number {
  return pattern.render_probability * immersion
}
```

### Signal 2 — profile affinity (task-aware phrasing)

The mode-router classifies the turn into a speech *profile* (`assertive`, `advisory`,
`reflective`, `sarcastic`, `neutral`). Each pattern carries two compile-time proxy
signals — `syntactic_bias` (structured↔fragmented) and `intensity_curve`
(calm↔emphatic) — and the affinity function maps those onto the active profile:

```ts
// src/pipeline/rhetorical-apply.ts
function profileAffinityScore(pattern: SpeechPattern, profile: SpeechGatingProfile): number {
  const { syntactic_bias, intensity_curve } = pattern
  switch (profile) {
    case 'assertive':  return syntactic_bias
    case 'advisory':   return (1 - syntactic_bias) * 0.6 + intensity_curve * 0.4
    case 'reflective': return (1 - intensity_curve) * 0.5 + (1 - syntactic_bias) * 0.5
    case 'sarcastic':  return intensity_curve
    case 'neutral':
    default:           return 1.0   // no filtering — every pattern fully eligible
  }
}
```

`neutral` returning a flat `1.0` is a clean way to say "this profile imposes no
preference," so the base probability alone governs selection.

### The anti-repetition rule: variety cooldown

Before scoring, candidates already used within the last `minVariety` (default **3**)
selections are filtered out. The session store enforces this with a bounded ring of
recent pattern keys:

```ts
// src/store/session-store.ts (trimmed)
recordPatternUse(sessionId, slot, patternKey): void {
  // …
  persona.pattern_history.push(patternKey)
  if (persona.pattern_history.length > 20) {
    persona.pattern_history.splice(0, persona.pattern_history.length - 20)  // keep history bounded
  }
}

/** True if patternKey appears in the last `minVariety` entries — forces ≥3 distinct before repeat. */
isPatternOnCooldown(sessionId, slot, patternKey, minVariety = 3): boolean {
  const recent = persona.pattern_history.slice(-minVariety)
  return recent.includes(patternKey)
}
```

### Putting it together — roll, then deterministic fallback

The selector's control flow is the cleverest part. It filters by variety, scores the
pool, then **rolls** each candidate; the first candidate whose `Math.random()` beats
its score wins. If *no* roll passes, it returns the **highest-scoring** candidate
rather than `null` — guaranteeing a non-empty result whenever the pool is non-empty:

```ts
// src/pipeline/rhetorical-apply.ts (trimmed)
export function selectPattern(patterns, personaId, immersion, profile, sessionId, slot, store, minVariety = 3) {
  if (patterns.length === 0) return null

  const candidates = patterns.map((pattern, index) => ({
    patternKey: `${personaId}:${index}` as PatternKey, pattern, index,
  }))

  // Filter out patterns on variety cooldown…
  const eligible = candidates.filter(c => !store.isPatternOnCooldown(sessionId, slot, c.patternKey, minVariety))
  // …but if everything is cooling down, fall back to the full set (hard cooldown bypass)
  const pool = eligible.length > 0 ? eligible : candidates

  const scored = pool.map(c => ({
    ...c,
    score: patternProbability(c.pattern, immersion) * profileAffinityScore(c.pattern, profile),
  }))
  scored.sort((a, b) => b.score - a.score)   // descending → best-pick fallback is scored[0]

  // Probabilistic roll — pick the first candidate whose random roll passes
  for (const candidate of scored) {
    if (Math.random() < candidate.score) {
      return { patternKey: candidate.patternKey, pattern: candidate.pattern }
    }
  }

  // No roll passed — return highest-scoring candidate (guaranteed non-null since pool.length > 0)
  return { patternKey: scored[0].patternKey, pattern: scored[0].pattern }
}
```

Three failure modes are each handled explicitly:

- **Empty pattern set** → `null` (caller emits no phrase).
- **Everything on cooldown** → bypass the variety filter rather than starve (`pool =
  candidates`). Variety is a *preference*, availability is the *guarantee*.
- **All rolls fail** → deterministic best-pick, so a high-immersion turn that *should*
  flourish always does.

### Trimming the emitted phrase

The chosen pattern's raw text often carries an authoring annotation after an em-dash;
the renderer strips it so only the speakable fragment reaches the instruction:

```ts
// src/pipeline/rhetorical-apply.ts
export function renderPatternInstruction(pattern: SpeechPattern): string {
  return pattern.raw.replace(/\s+—\s+.*$/, '').trim()
}
```

---

## Why this is clever

- **Two orthogonal signals, one score.** Immersion (how much) and profile affinity
  (which kind) are multiplied into a single comparable score, cleanly separating
  "should I flourish?" from "what flourish fits this turn?"
- **Variety as preference, availability as guarantee.** The `≥3 distinct before
  repeat` rule is a soft filter that *yields* when it would otherwise starve the
  selector — the bypass (`pool = candidates`) is the detail that prevents deadlock.
- **Stochastic but never silent.** A probabilistic roll gives natural variability,
  while the sorted deterministic fallback guarantees a result whenever one is
  warranted. No "unlucky empty turn."
- **Bounded memory.** Pattern history is capped at 20 entries with an O(1)-ish splice,
  so long sessions don't accumulate unbounded state.
- **Compile-time proxies, runtime decisions.** `syntactic_bias` and `intensity_curve`
  are computed once during compilation; the runtime only does cheap arithmetic on
  them.

## Business impact

- **Keeps the voice fresh.** Anti-repetition is the difference between a persona that
  feels characterful and one that feels like a macro — directly affecting whether the
  feature is charming or grating over a long session.
- **Context-appropriate flavor.** Profile affinity means the same persona's phrasing
  subtly adapts to code review vs. brainstorming, reinforcing the "right tone for the
  task" promise without any user effort.
- **Predictable cost.** Selection is a filter + sort + linear scan over a persona's
  handful of patterns — negligible per-turn overhead for a meaningful UX payoff.

## Trade-offs / honest notes

- The roll uses `Math.random()` (non-seeded), so selections aren't reproducible turn-
  to-turn. Fine for production voice variety; a seedable RNG would make tests
  deterministic without the fallback hack.
- `intensity_curve`/`syntactic_bias` are heuristic proxies for "fit," not learned
  weights — they approximate stylistic affinity rather than measure it.
- The variety window (`minVariety = 3`) and history cap (`20`) are fixed constants;
  they're sensible defaults but not currently tunable per persona, so a character with
  very few patterns will hit the cooldown-bypass path often.
