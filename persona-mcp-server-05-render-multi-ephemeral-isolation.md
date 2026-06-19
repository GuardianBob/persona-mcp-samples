# persona-mcp-server — `render-multi`: Ephemeral Cooldown Isolation via an Adapter

> **Feature:** A single tool call that renders **N personas independently** (each
> through the full pipeline) without mutating any session state — achieved by an
> in-memory cooldown tracker wrapped in an **adapter that mimics the SessionStore
> interface**, letting existing pipeline functions be reused verbatim.
>
> **Source file:** `src/tools/render-multi.ts`

---

## The problem

The single-persona render path (`persona/render`) is stateful by design: it reads the
session's active persona and *writes back* cooldown history so a signature phrase or
identity anchor won't immediately repeat next turn.

But multi-character dialogue ("Donnie vs. Iron Man, review this retry logic") needs
something different:

1. Render **several** personas in **one** call (the naive alternative is N×
   `activate`+`render`, which thrashes session state and costs N round-trips).
2. Each persona must get its **own** anti-repetition bookkeeping — Donnie's phrase
   history must not suppress Iron Man's.
3. The call must be **side-effect free** — it's a transient "scene," not a change to
   which persona is active in the session.

The challenge: the pipeline's pattern selector already depends on a `SessionStore`
for cooldown lookups. Re-rendering N personas without touching the session means
giving the selector a *different* cooldown backend — **without rewriting the selector.**

---

## How it works

### Step 1 — an ephemeral, per-persona cooldown tracker

A tiny class holds the same cooldown/history data the session normally would, but
lives only for the duration of the call:

```ts
// src/tools/render-multi.ts (trimmed)
class EphemeralCooldownTracker {
  private readonly anchorCooldowns = new Map<number, number>()
  private readonly patternHistory: string[] = []
  private readonly patternCooldowns = new Map<string, number>()

  recordAnchorUse(anchorIndex: number): void { this.anchorCooldowns.set(anchorIndex, Date.now()) }
  getAnchorLastUsed(anchorIndex: number): number | undefined { return this.anchorCooldowns.get(anchorIndex) }

  recordPatternUse(patternKey: string): void {
    this.patternCooldowns.set(patternKey, Date.now())
    this.patternHistory.push(patternKey)
    if (this.patternHistory.length > 20) this.patternHistory.splice(0, this.patternHistory.length - 20)
  }

  isPatternOnCooldown(patternKey: string, minVariety: number = 3): boolean {
    return this.patternHistory.slice(-minVariety).includes(patternKey)
  }
}
```

### Step 2 — the Adapter: speak the SessionStore's language

This is the key move. The pipeline's `selectPattern()` calls
`store.isPatternOnCooldown(sessionId, slot, key, minVariety)` and
`store.recordPatternUse(sessionId, slot, key)`. The adapter implements **exactly that
signature**, but ignores `sessionId`/`slot` and instead routes to a per-persona
tracker — deriving the persona from the pattern key's `"<personaId>:<index>"` format:

```ts
// src/tools/render-multi.ts (trimmed)
class EphemeralSessionAdapter {
  private readonly trackers = new Map<string, EphemeralCooldownTracker>()

  getTracker(personaId: string): EphemeralCooldownTracker {
    let tracker = this.trackers.get(personaId)
    if (!tracker) { tracker = new EphemeralCooldownTracker(); this.trackers.set(personaId, tracker) }
    return tracker
  }

  // Mirrors sessionStore.isPatternOnCooldown(...) — but keys off personaId, not session+slot
  isPatternOnCooldown(_sessionId: string, _slot: 'primary' | 'secondary', patternKey: string, minVariety = 3): boolean {
    const colonIdx = patternKey.indexOf(':')
    const personaId = colonIdx >= 0 ? patternKey.slice(0, colonIdx) : patternKey
    const tracker = this.trackers.get(personaId)
    return tracker ? tracker.isPatternOnCooldown(patternKey, minVariety) : false
  }

  // Mirrors sessionStore.recordPatternUse(...)
  recordPatternUse(_sessionId: string, _slot: 'primary' | 'secondary', patternKey: string): void {
    const colonIdx = patternKey.indexOf(':')
    const personaId = colonIdx >= 0 ? patternKey.slice(0, colonIdx) : patternKey
    this.getTracker(personaId).recordPatternUse(patternKey)
  }
}
```

Because the adapter is **structurally compatible** with the store, the existing
selector is reused with a single cast — no changes to the pipeline at all:

```ts
// src/tools/render-multi.ts — Stage 9, inside renderSinglePersona()
const patternResult = selectPattern(
  artifacts.speech.patterns,
  personaId,
  effectiveImmersion,
  profile ?? 'neutral',
  sessionId,
  'primary',
  ephemeralAdapter as any,   // ← duck-typed substitute for SessionStore
)
```

This is the **Adapter pattern** in its purest form: make an existing collaborator
(`selectPattern`) work with a new backend by presenting that backend through the
interface the collaborator already expects. The header comment is candid about the
intent — *"This avoids modifying the existing pipeline functions."*

### Step 3 — isolation guarantees

The adapter holds a **map of trackers keyed by persona**, instantiated lazily. Each
persona therefore gets a clean, independent cooldown universe inside the call, and
**nothing** is written back to the real `sessionStore`. The handler builds one adapter
per call and threads it through every persona's render:

```ts
// src/tools/render-multi.ts (trimmed)
const ephemeralAdapter = new EphemeralSessionAdapter()
for (const personaId of persona_ids) {
  const artifacts = artifactStore.get(personaId)
  // … miss handling (see below) …
  results[personaId] = renderSinglePersona(personaId, artifacts, baseImmersion, task_input, ephemeralAdapter, session_id)
  renderedCount++
}
```

The anchor path mirrors the same isolation, reading cooldown via the per-persona
tracker and the pure `isAnchorAvailable()` gate instead of the session:

```ts
// src/tools/render-multi.ts — Stage 10
const tracker = ephemeralAdapter.getTracker(personaId)
const lastUsedMs = tracker.getAnchorLastUsed(anchorIndex)
if (!isAnchorAvailable(lastUsedMs, anchor.cooldown)) continue
```

### Bonus: a "Did you mean…?" recovery path

Multi-persona calls are typed by humans referencing 42 IDs and aliases, so misses are
common. Instead of a bare error, a miss runs a **Levenshtein** search over all known
keys and suggests the closest matches — with a threshold that scales to the length of
the input:

```ts
// src/tools/render-multi.ts (trimmed)
function suggestPersonas(missing: string): string[] {
  const target = missing.trim().toLowerCase()
  if (!target) return []
  const keys = artifactStore.listAllKeys()
  const threshold = Math.max(2, Math.floor(target.length / 3))   // longer words tolerate more typos
  const scored: Array<{ key: string; dist: number }> = []
  for (const key of keys) {
    const dist = levenshtein(target, key.toLowerCase())
    if (dist <= threshold) scored.push({ key, dist })
  }
  scored.sort((a, b) => a.dist - b.dist || a.key.localeCompare(b.key))
  return scored.slice(0, 3).map((s) => s.key)
}
```

```ts
// …surfaced at the call site as a helpful, non-fatal error
const suggestions = suggestPersonas(personaId)
const hint = suggestions.length > 0 ? ` Did you mean: ${suggestions.join(', ')}?` : ''
results[personaId] = { ok: false, /* … */ error: `Persona "${personaId}" not found in artifact store.${hint}` }
```

### Partial-success semantics

The handler renders each persona in its own `try/catch` and reports both counts, so a
single bad persona never sinks the whole call:

```ts
// src/tools/render-multi.ts (trimmed)
return {
  ok: renderedCount > 0,        // success if *any* persona rendered
  personas: results,           // per-persona results, including per-persona errors
  rendered_count: renderedCount,
  requested_count: persona_ids.length,
}
```

---

## Why this is clever

- **Adapter pattern to avoid a refactor.** A structurally-compatible shim lets the
  stateful `selectPattern()` run against an ephemeral backend with zero changes to the
  pipeline — the new requirement is met without destabilizing the existing one.
- **Side-effect-free rendering.** N personas are rendered with full cooldown logic and
  *nothing* leaks into session state — a transient "scene," not a state mutation.
- **Per-persona isolation by construction.** A persona-keyed tracker map means each
  character's anti-repetition history is independent, derived automatically from the
  `"<id>:<index>"` pattern-key convention.
- **One call replaces N round-trips.** It collapses N×(activate+render) into a single
  tool invocation — a real token and latency win for multi-character turns.
- **Graceful, helpful failure.** Levenshtein "did you mean" suggestions and
  partial-success counts turn the high-typo surface of 42 IDs into a forgiving UX.

## Business impact

- **Enables the headline multi-character experiences** (head-to-head reviews,
  ensemble narration) that differentiate the product — and does it within one cheap,
  stateless call.
- **Protects session integrity.** Because scenes don't mutate the active persona,
  users can stage a multi-voice exchange and return to their working persona with no
  cleanup — fewer surprises, fewer support issues.
- **Resilient input handling.** Fuzzy suggestions and partial success keep a fat-
  fingered persona name from wasting a turn, which matters when names are the primary
  interface.

## Trade-offs / honest notes

- The adapter is injected via `as any`. It's duck-typed against the methods
  `selectPattern` actually calls, so it's safe in practice, but it sidesteps the type
  checker — extracting a shared `CooldownBackend` interface would make the contract
  explicit and remove the cast.
- The render-stage logic and helpers (`buildInstruction`, `truncateSentence`,
  `topTraits`) are **duplicated** from `render.ts` — the file comment flags this as a
  deliberate "duplicate to avoid refactor" choice. It's pragmatic but is the most
  obvious future consolidation point.
- Ephemeral cooldowns reset every call, so anti-repetition only holds *within* a
  single multi-render, not across turns — correct for "scenes," but worth stating.
