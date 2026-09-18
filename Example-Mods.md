# Example Mods

All six live under `mods/_examples/` in the repo. None are enabled by
default — copy an id into your own `mods/enabled.json` to try one. Each
demonstrates exactly one feature in isolation so you can see the mechanism
without noise.

| Folder | Mod id | Demonstrates |
|--------|--------|---------------|
| `hello-world-mod` | `hello-world-example` | Overriding an existing class (`GameStrings`) — changes the "Your Cash" label string. |
| `second-example-mod` | `second-example` | A second, disjoint class override (`LoadScreen`) — used to prove mod *stacking* works, not just single-mod builds. |
| `third-example-new-class` | `third-example` | Adding a brand new class (`ModWelcomeBanner`) that has no counterpart in the base engine. |
| `fourth-example-asset-override` | `fourth-example` | Overriding a drop-in asset — replaces `engine/src/assets/109.png`. |
| `fifth-example-data-a` | `fifth-example` | Ships `data/balance.json` setting `fuelPriceMultiplier`. |
| `sixth-example-data-b` | `sixth-example` | Ships `data/balance.json` setting `startingCash` — combines with `fifth-example`'s file via key-level merge (see [Conflict Resolution](Conflict-Resolution)). |

## Try the full stack

```json
["hello-world-example", "third-example", "fourth-example", "fifth-example", "sixth-example"]
```

into `mods/enabled.json`, then `node tools/modloader/build.js`. This exact
combination is exercised headlessly by
`tests/modloader/full-feature.test.sh`, which additionally verifies:

- the new class actually lands in the merged source tree
- the asset override's bytes match exactly in the merged tree
- both data mods' keys land in one merged `balance.json`
- a second build of the same set reports a cache hit instead of rebuilding

## Reading order if you're building your first mod

1. `hello-world-mod` — simplest possible override, read `mod.json` +
   `src/GameStrings.as` side by side with `engine/src/GameStrings.as`.
2. `third-example-new-class` — see how little a new class needs.
3. `fourth-example-asset-override` — note the `assets/109.png` path exactly
   mirrors `engine/src/assets/109.png`.
4. `fifth-example-data-a` + `sixth-example-data-b` together — the one case
   where two mods legitimately share a file.

Then read the [Modding Guide](Modding-Guide) for the full rules and the
[Mod Manifest Reference](Mod-Manifest-Reference) for every `mod.json`
field.
