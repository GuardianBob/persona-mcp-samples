# persona-mcp-server — Compile-Time Compression Pipeline

> **Feature:** A two-phase "compiler + runtime" architecture that distills verbose
> persona source documents into compact binary/JSON artifacts **at build time**, so
> the runtime never pays the cost of parsing or shipping the full source.
>
> **Source files:** `src/compiler/delta-encoder.ts`, `src/compiler/packager.ts`,
> `src/compiler/trait-parser.ts`, `src/store/artifact-store.ts`

---

## The problem

An LLM coding agent that adopts a "character voice" naively needs the entire
character definition — register, rhythm, dozens of speech patterns, behavioral
rules, dialog examples — injected into its context **on every single turn**. For a
roster of 42 characters that is tens of thousands of tokens of dead weight, paid
repeatedly, forever.

The insight behind this feature: **the expensive transformation (parsing,
trait-derivation, anchor extraction) is deterministic and input-independent, so it
should happen once at compile time — not on the hot path.** The runtime should load
pre-chewed artifacts and do nothing but assemble a ≤40-token instruction.

This is the same architectural move a programming-language compiler makes: pay the
analysis cost once, emit a compact intermediate representation, and let the runtime
stay thin.

---

## How it works

A persona's authored YAML (`personas/characters/**/<id>.yaml`) is compiled into
**three artifacts** in `artifacts/<persona-id>/`:

| Artifact | Format | Typical size | Contains |
|----------|--------|--------------|----------|
| `behavior.bin` | 40-byte `Float32Array`, base64-wrapped in JSON | ~311 B | The 10-dimension trait vector |
| `speech.forms` | compact JSON | ~2.9 KB | Speech patterns + derived render metadata |
| `identity.anchors` | JSON array | variable | Identity-bearing quotes for voice re-grounding |

The whole compile is orchestrated by a single pure function, `compilePersona()`,
which parses once and fans out into three independent encoders:

```ts
// src/compiler/packager.ts
export function compilePersona(yamlPath: string, outputDir: string): CompileResult {
  // --- 1. Parse ---
  const persona = parsePersonaYaml(yamlPath)

  // --- 2. Compile each stage ---
  const behavior = encodeToBehaviorBin(persona.traits.vector)
  if (persona.aliases && persona.aliases.length > 0) {
    behavior.aliases = persona.aliases
  }
  const speech = generateSpeechForms(persona)
  const anchors = extractAnchors(persona)

  // --- 3. Write artifacts ---
  const artifactsDir = join(outputDir, persona.id)
  mkdirSync(artifactsDir, { recursive: true })

  writeFileSync(join(artifactsDir, 'behavior.bin'),
    JSON.stringify(behavior, null, 2), 'utf-8')
  writeFileSync(join(artifactsDir, 'speech.forms'),
    JSON.stringify(speech, null, 2), 'utf-8')
  writeFileSync(join(artifactsDir, 'identity.anchors'),
    JSON.stringify(anchors, null, 2), 'utf-8')

  return { persona_id: persona.id, behavior, speech, anchors, artifacts_dir: artifactsDir }
}
```

The function returns the in-memory artifacts **and** writes them to disk — so the
same code path serves both batch compilation and unit testing without a filesystem
round-trip.

### The core trick: a personality as a fixed-width binary vector

The heart of the compression is encoding a personality as exactly **40 bytes**. The
10 behavioral traits — `formality, verbosity, assertiveness, patience, confidence,
empathy, sarcasm, challenge, metaphor, chaos` — are packed into a `Float32Array`
(4 bytes × 10 = 40 bytes) and base64-encoded:

```ts
// src/compiler/delta-encoder.ts
function clamp(v: number): number {
  return Math.max(0.0, Math.min(1.0, v))
}

/**
 * Encodes a 10-dim trait vector as a 40-byte Float32Array (base64).
 * Each float32 is 4 bytes × 10 = exactly 40 bytes.
 */
export function encodeToBehaviorBin(vector: TraitVector): BehaviorBin {
  const clamped = vector.map(clamp)

  // Build Float32Array (platform-native, 4 bytes per element)
  const float32 = new Float32Array(clamped)

  // Convert to base64 via Buffer
  const base64 = Buffer.from(float32.buffer).toString('base64')

  // Human-readable dimension map (kept alongside the binary for inspection)
  const dimensions = Object.fromEntries(
    TRAIT_DIMENSIONS.map((dim, i) => [dim, clamped[i]]),
  ) as BehaviorBin['dimensions']

  return { base64, dimensions }
}
```

Two design decisions worth calling out for reviewers:

1. **Clamp-on-encode.** Every dimension is forced into `[0.0, 1.0]` *before* it is
   written. This means every downstream consumer — blending, mode-routing, the
   render formatter — can trust the invariant without re-validating. The constraint
   is enforced once, at the boundary.

2. **Binary payload + human-readable mirror.** The artifact carries *both* the
   `base64` Float32 buffer and a plain `dimensions` map. The binary form is the
   canonical, compact representation; the map keeps the artifact greppable and
   diff-friendly in code review. You get compactness without sacrificing
   debuggability.

A symmetrical decoder exists purely as a verification/round-trip guard, and it
asserts the exact byte width — a cheap corruption tripwire:

```ts
// src/compiler/delta-encoder.ts
export function decodeBehaviorBin(bin: BehaviorBin): Float32Array {
  const buf = Buffer.from(bin.base64, 'base64')
  if (buf.byteLength !== 40) {
    throw new Error(`Expected 40 bytes, got ${buf.byteLength}`)
  }
  return new Float32Array(buf.buffer, buf.byteOffset, 10)
}
```

### Tolerant parsing at the source boundary

Source YAMLs are hand-authored and messy — they carry extra fields, and dialog
examples come in two different shapes. The parser absorbs that variance so the rest
of the compiler sees one clean, validated shape. Notice it **validates the one thing
that matters** (a 10-element numeric vector) and is lenient about everything else:

```ts
// src/compiler/trait-parser.ts (trimmed)
const rawVector: unknown = traitsBlock['vector']
if (!Array.isArray(rawVector) || rawVector.length !== 10) {
  throw new Error(
    `'traits.vector' must be a 10-element array in ${yamlPath}, got: ${JSON.stringify(rawVector)}`,
  )
}
const vector = rawVector.map((v) => {
  const n = Number(v)
  if (isNaN(n)) throw new Error(`Non-numeric value in traits.vector in ${yamlPath}`)
  return n
}) as TraitVector

// dialog_examples — normalise BOTH supported shapes into one canonical form
const dialog_examples = rawExamples.map((ex) => {
  if (ex && typeof ex === 'object') {
    if ('user' in ex && 'persona' in ex) return { user: String(ex.user), persona: String(ex.persona) }
    if ('label' in ex && 'text' in ex)   return { user: String(ex.label), persona: String(ex.text) }
  }
  return null
}).filter((ex): ex is { user: string; persona: string } => ex !== null)
```

This is **strict where correctness depends on it, tolerant everywhere else** — a
parser design that lets the source format evolve without breaking the build.

### Thin runtime: load once, cache forever

At server startup the runtime loads every compiled artifact into an in-memory map
and never touches YAML again. The store is idempotent and isolates per-persona load
failures so one corrupt directory can't take down the whole roster:

```ts
// src/store/artifact-store.ts (trimmed)
init(): void {
  if (this.initialized) return
  this.initialized = true
  if (!existsSync(this.artifactsDir)) {
    throw new Error(`Artifacts directory not found: ${this.artifactsDir}\nRun: npx persona-compile --all`)
  }
  for (const entry of readdirSync(this.artifactsDir, { withFileTypes: true })) {
    if (!entry.isDirectory()) continue
    try {
      this.loadPersona(entry.name)
    } catch {
      // Skip malformed persona dirs silently — one bad persona ≠ a dead server
      process.stderr.write(`[artifact-store] Skipping ${entry.name}: load failed\n`)
    }
  }
}
```

---

## Why this is clever

- **Cost moved off the hot path.** Trait derivation, tokenization, and anchor
  extraction are deterministic, so they run **once per build** instead of once per
  turn. The runtime is reduced to "read artifact → assemble string."
- **Fixed-width binary encoding.** A personality becomes a 40-byte vector with a
  hard-asserted width — small enough to keep all 42 personas resident in memory,
  rigid enough to catch corruption instantly.
- **Invariants enforced at the boundary.** Clamping on encode and length-validation
  on parse mean every downstream stage can assume clean data and skip defensive
  re-checks.
- **Compact but inspectable.** Shipping the binary payload *and* a human-readable
  mirror keeps artifacts diff-able in PRs without bloating the canonical form.
- **Fault isolation on load.** A malformed artifact directory is skipped with a
  warning rather than crashing startup.

## Business impact

- **Token cost reduction is the entire product thesis.** Compile-time distillation
  is what makes a 42-character voice system economically viable on a per-turn token
  budget — the agent sees ~40 tokens of guidance instead of multi-KB persona docs.
- **Predictable memory footprint.** 42 personas × ~3 KB of artifacts is trivially
  cacheable in RAM, so there is zero per-request disk or parse latency.
- **Safe iteration.** Authors edit friendly YAML and run one `compile:all`; the
  compiler is the single chokepoint that guarantees every shipped artifact is valid
  and uniformly shaped.

## Trade-offs / honest notes

- Editing a persona requires a recompile step; artifacts are build outputs, not
  hand-edited. (Mitigated by a one-command `compile:all`.)
- `behavior.bin` is JSON-wrapped base64 rather than a raw binary file — a small size
  premium deliberately traded for human-inspectability and trivial cross-platform
  reads.
- The `dimensions` mirror duplicates information already in the base64 payload; the
  duplication is intentional (debuggability) but does mean the two could drift if a
  future writer bypassed `encodeToBehaviorBin()`.
