# Mod Manifest Reference (`mod.json`)

Every mod folder under `mods/` needs exactly one `mod.json` at its root.

```json
{
  "id": "example-cheaper-fuel",
  "name": "Cheaper Fuel",
  "version": "1.0.0",
  "engineCompat": ">=0.1.0",
  "touches": {
    "classes": ["Market"],
    "data": ["balance/fuelPrices.json"],
    "assets": []
  },
  "priority": 0
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | string | yes | Unique identifier used in `mods/enabled.json` and all build/conflict output. Must match the folder discovery — the loader scans every immediate subdirectory of `mods/` (and one level deeper under `mods/_examples/`) for a `mod.json` whose `id` matches. |
| `name` | string | yes | Human-readable display name. Not used by tooling logic, just for humans reading build output. |
| `version` | string | yes | Free-form version string. Included in the build cache key, so bumping it invalidates the cache even if file content hashes happen to match. |
| `engineCompat` | string | yes | Only the `">=X.Y.Z"` form is supported. Checked against `engine/engine.manifest.json`'s `engineVersion` at build time — a mod requiring a newer engine than you have fails the build before compiling. |
| `touches.classes` | string[] | yes (can be empty) | Class names your mod overrides or adds, e.g. `"GameStrings"`. Must exactly match a file `src/<name>.as` in your mod folder — validated both directions (see below). |
| `touches.data` | string[] | yes (can be empty) | Relative paths under your mod's `data/` folder, e.g. `"balance.json"`. Conflict detection operates at the *JSON key* level for these, not the whole file — see [Conflict Resolution](Conflict-Resolution). |
| `touches.assets` | string[] | yes (can be empty) | Relative paths under your mod's `assets/` folder, e.g. `"109.png"`, mirroring the corresponding path under `engine/src/assets/`. |
| `priority` | number | yes | Higher wins on a collision. Two mods with **equal** priority touching the same thing is a hard build failure; **different** priority is a suppression (higher wins, warning printed, build continues). Default convention in the example mods is `0`. |

## Validation rules (enforced at build time, not just documented)

For every enabled mod, `tools/modloader/mods.js`'s `validateTouches()` runs
two checks per override kind (`classes`/`src`, `assets`, `data`):

1. **Declared but missing**: every entry in `touches.<kind>` must have a
   matching file on disk (`src/<Class>.as`, `assets/<path>`, or
   `data/<path>`). If not, the build fails naming the missing file.
2. **Present but undeclared**: every actual file under your mod's
   `src/`, `assets/`, or `data/` folder must appear in the matching
   `touches` list. If not, the build fails naming the undeclared file.

This closes a real gap: without direction (2), a mod could touch files it
never declared, which would let it silently collide with another mod
without the conflict system ever seeing it — defeating the whole point of
declaring `touches` in the first place.

`checkEngineCompat()` runs alongside these and is a hard failure too. All
validation failures for all enabled mods are collected and printed together
before the build aborts, so you see every problem in one pass instead of
fixing them one at a time.
