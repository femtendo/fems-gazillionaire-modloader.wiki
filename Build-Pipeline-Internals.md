# Build Pipeline Internals

`tools/modloader/build.js` (orchestration) + `tools/modloader/mods.js`
(discovery, validation, conflict detection, cache key) — `node
tools/modloader/build.js` is the only entry point.

## Zero-mod path

If `mods/enabled.json` is missing or empty, the build compiles
`engine/src/Gazillionaire.as` directly via `mxmlc`, output to
`build/output/gazillionaire-modded.swf`. This path is intentionally kept
dead simple and untouched by mod logic — it's the baseline round-trip
proof that decompile→recompile doesn't lose anything.

## With mods enabled

1. **Load & validate.** `loadEnabledMods()` reads `mods/enabled.json`.
   `loadModManifest()` resolves each id to a folder (scans immediate
   children of `mods/`, plus one level under `mods/_examples/`). For each
   manifest: `validateTouches()` (declared-vs-actual files, both
   directions) and `checkEngineCompat()` run; any failure aborts the build
   before touching the compiler, with every failure printed together.
2. **Conflict detection.** `computeTouchSets()` expands each mod's
   `touches` into identifiers (class names, `asset:path`,
   `data:path#key` — see [Conflict Resolution](Conflict-Resolution) for
   why data is key-level). `detectConflicts()` pairwise-intersects every
   two mods' sets. Any equal-priority overlap aborts the build. Any
   different-priority overlap is recorded as a suppression (warned, not
   fatal).
3. **Cache key.** `computeCacheKey()` — for each enabled mod, hash the
   concatenated bytes of every file under its `src/`, `data/`, `assets/`
   folders (sorted by path), combine with `{id, version}`, sort by id, and
   also fold in a hash of every file under `engine/src` itself (fixed —
   used to omit this, so an `engine/src` change without a mod-set change
   could silently reuse a stale cache entry). This becomes the directory
   name under `build/merged-src/<key>/`. Any file change in any enabled
   mod, or in `engine/src` itself, produces a different key.
4. **Cache check.** If `build/merged-src/<key>/` already exists and is
   non-empty, it's reused as-is — no recopying, no recompiling from
   scratch (mxmlc still runs against it, but the merge step is skipped).
   Otherwise:
5. **Merge — src.** Copy `engine/src/` into `build/merged-src/<key>/`,
   then for each enabled mod **in ascending priority order** (lowest
   first), copy that mod's `src/` on top with force-overwrite. Ascending
   order means the highest-priority mod's files are copied *last*, so they
   win — matches the conflict system's "higher priority wins" rule.
6. **Merge — assets.** Same pattern, same priority order, onto
   `<merged-tree>/assets/`.
7. **Merge — data.** JSON files merge at the key level instead of
   full-file overwrite: for each enabled mod in priority order, each JSON
   file's parsed object is `Object.assign`'d onto an accumulator keyed by
   relative path (later/higher-priority mod's keys win on any actual
   overlap — though conflict detection should already have caught real
   key clashes before this point). Non-JSON or non-object data files fall
   back to a plain file copy. Result written to `<merged-tree>/data/`.
8. **Compile.** `mxmlc` invoked with `-swf-version=43 -target-player=11.1`
   against the merged tree's `Gazillionaire.as`, `-load-config+=air-config.xml`
   (Apache Flex 4.16.1 — the exact version the original shipped SWF was
   itself built with — with the HARMAN AIR SDK overlaid separately on top
   per `tools/fetch-sdk.sh`, not bundled), plus
   `[Frame(factoryClass="_Gazillionaire_mx_managers_SystemManager")]` on
   the document class and `-includes=mx.core.TextFieldFactory` — both
   required for the compiled SWF to actually boot, not just compile; see
   [Known Issues](Known-Issues) — output to
   `build/output/gazillionaire-modded.swf`, same output path regardless
   of whether mods were involved.

## Why this shape

- **Full-file replace, not patching**, for `src/`/`assets/`: line-level
  patches against a 156-file decompiled tree would be constantly breaking
  as the engine source gets cleaned up. Full-file replace is brittle in a
  different, more honest way — you own the whole file once you touch it —
  but it never silently misapplies.
- **Cache keyed on content, not just mod ids/versions**: editing a mod's
  files without bumping `version` still invalidates the cache correctly,
  since the hash covers actual file bytes — and since `engine/src` is
  hashed too, an engine change invalidates every mod's cache entry the
  same way.
- **Validation before conflict detection before compilation**: cheapest
  checks first. A mod with a typo'd `touches` entry fails in milliseconds,
  not after a multi-second `mxmlc` invocation.

## Source

- `tools/modloader/build.js` — orchestration, mxmlc invocation
- `tools/modloader/mods.js` — `loadEnabledMods`, `loadModManifest`,
  `computeTouchSets`, `detectConflicts`, `computeCacheKey`,
  `validateTouches`, `checkEngineCompat`
