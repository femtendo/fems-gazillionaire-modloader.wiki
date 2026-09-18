# Conflict Resolution

## The model

Every enabled mod's `touches` expands into a set of identifiers — one per
overridden/added class, asset, and (for data) JSON key. For every pair of
enabled mods, the build checks whether their identifier sets intersect.

- **No overlap** → mods are disjoint, combine automatically, no warning.
- **Overlap, equal `priority`** → hard failure. Build aborts before
  compiling, naming both mod ids and every overlapping identifier.
- **Overlap, different `priority`** → suppression. Build continues; the
  higher-priority mod's file wins, and a warning names the loser and what
  was suppressed.

This is symmetric pairwise comparison across however many mods you have
enabled — not just two-at-a-time in isolation.

## Classes and assets: whole-file granularity

`touches.classes` and `touches.assets` identifiers are the class/asset name
itself (`"GameStrings"`, `"asset:109.png"`). Two mods both touching
`GameStrings` conflict **regardless of what they actually change inside the
file** — there's no content diffing for these, by design. Full-file
replacement means there's no meaningful way to auto-merge two different
rewrites of the same class anyway, so the conflict system doesn't pretend
to try.

## Data: key granularity (the one exception)

`touches.data` is different. `computeTouchSets()` reads each mod's actual
JSON file and expands the identifier to one per top-level key:
`"data:balance.json#fuelPriceMultiplier"` instead of just
`"data:balance.json"`. Two mods that both declare `touches.data:
["balance.json"]` but set different keys are **disjoint** — no conflict,
both merge into the same output file. Two mods setting the *same* key
**do** conflict, following the same equal/different-priority rule as
everything else.

This isn't a special case bolted onto the conflict algorithm — the same
generic pairwise-intersection check just runs against finer-grained
identifiers for data. No separate code path for "data conflicts."

## Example: disjoint stacking (no conflict)

```
fifth-example/data/balance.json:  { "fuelPriceMultiplier": 0.75 }
sixth-example/data/balance.json:  { "startingCash": 10000 }
```

Both enabled together → merged `data/balance.json` has both keys. Verified
by `tests/modloader/full-feature.test.sh`.

## Example: real key conflict (hard failure)

```
mod-a/data/balance.json: { "fuelPriceMultiplier": 0.5 }
mod-b/data/balance.json: { "fuelPriceMultiplier": 0.9 }
```

Both at priority `0` → build aborts naming both mods and
`fuelPriceMultiplier`.

## Example: priority suppression (real build, not just a warning)

Two mods both overriding `ModWelcomeBanner` — one at priority `0`, one at
priority `5`. The build **succeeds**, prints
`<high-priority-id> (higher priority) suppresses <low-priority-id> on:
ModWelcomeBanner`, and the merged source tree contains the
priority-5 mod's version of the file. Verified in
`tests/modloader/full-feature.test.sh` by literally checking which mod's
string constant survived in the merged tree.

## Multiplayer (planned)

The built-in multiplayer mod (not yet built — see [Roadmap](Roadmap)) will
touch the turn/state-machine classes documented in
[Engine Architecture](Engine-Architecture). Any third-party mod touching
those same classes will conflict with it under these exact same rules —
an accepted limitation of the model, not a bug to work around later.
