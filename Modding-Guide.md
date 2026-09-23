# Modding Guide

A mod is a folder under `mods/` containing a manifest (`mod.json`) plus any
source, data, or asset overrides it needs. This framework supports total
conversions — replace any class wholesale, add entirely new classes, swap
art/audio, or layer in balance data — not just numeric tweaks.

## Layout

```
mods/your-mod-name/
  mod.json
  src/...           # full-file class replacements or brand new classes
  data/...          # JSON value overrides, merged at the key level
  assets/...        # drop-in replacement art/audio (compiled in)
  loose-assets/...  # drop-in replacement art/audio (loaded from disk at runtime)
```

You don't need all three subfolders — a mod that only overrides one class
just needs `src/`.

## The override kinds

### `src/` — classes

This engine's AS3 classes all live at the top level with **no package
nesting** (every file starts with a bare `package { ... }`), so a class
named `Foo` is always `src/Foo.as` — no `com/foo/Bar.as`-style paths to get
wrong.

- **Overriding an existing class**: put a full replacement at
  `src/ExistingClassName.as`. This is a whole-file replace, not a patch —
  copy the original from `engine/src/`, edit what you need, keep the rest
  intact. (Full-file replacement was chosen over line-patching specifically
  so total-overhaul mods aren't fighting brittle diffs against a
  156-file decompiled tree.)
- **Adding a new class**: put a file at `src/YourNewClass.as` that has no
  counterpart in `engine/src/`. It compiles into the merged tree
  automatically. Nothing in the base game will *call* it unless something
  else references it — either another mod's overridden class, or (for
  built-in engine hooks) a future engine version — but the mechanism itself
  needs no special-casing: new files just merge in like anything else.
  See the `third-example` mod for a minimal working example.

### `assets/` — art & audio

Paths mirror `engine/src/assets/` exactly — `assets/109.png` overrides
`engine/src/assets/109.png`. This works because Flex resolves an AS3
class's `[Embed(source="assets/...")]` tag relative to *that source file's
own directory*, and mod assets get merged into the same `assets/`
subdirectory the engine's classes already point at. See `known-issues.md`
in the repo for the one real gotcha here (embed path resolution bit the
original engine-organization pass once already).

### `loose-assets/` — art & audio loaded from disk at runtime (v0.5.1)

Some assets (ships, named NPCs, opponent portraits, and their paired sound
effects) aren't compiled into the game at all — the game loads them from
disk by filesystem path at runtime. `assets/` can't reach these; use
`loose-assets/` instead, mirroring the game's own `Resources/` layout —
e.g. `loose-assets/SWF/SHIP1.png` overrides the first ship's art,
`loose-assets/SWF/ZINN2_N.gif` overrides an animated NPC, and
`loose-assets/MP3/ZINN.mp3` overrides its paired dialogue audio (plain
passthrough, no conversion needed). You never need to know the original's
pixel dimensions — the build auto-fits your image. An animated GIF's loop
count controls whether the in-game animation loops forever or plays once;
frame timing is preserved as closely as the output's frame rate allows.
Filenames are matched case-insensitively against the [Asset Wiki](Asset-Wiki)'s
catalog. Declare every file under `touches.looseAssets` in `mod.json`, same
validation rules as `touches.assets`. Converting these (and vector
`assets/`) overrides requires `ffdec` and `ffmpeg` on the build machine —
see [Known Issues](Known-Issues). Like any other asset override, changes
only reach your actual game install after re-running the installer.

See the [Asset Wiki](Asset-Wiki) to find which override kind a given asset
needs — most now support `loose-assets/`, one category (loose pre-build
resources) is not overridable at all since it's not loaded by the shipped
game.

### `data/` — JSON balance/config

Full-file replace would make two mods that both want to tweak difficulty
knobs fight for the same file even when they touch completely different
settings. So `data/*.json` files are the one exception to the "whole file"
rule: they **merge at the top-level key**. Two mods can both ship
`data/balance.json` as long as they set different keys — see
`fifth-example-data-a` / `sixth-example-data-b` for a working pair. If two
mods set the *same* key, that's a real conflict (see
[Conflict Resolution](Conflict-Resolution)), regardless of whether the
values happen to match.

Note: nothing in the current decompiled engine *reads* external JSON at
runtime yet — all game balance is still hardcoded in the AS3 classes
themselves. The data-merge mechanism is real and tested, but today it's
infrastructure for mods that ship their own data-reading code (or for
future engine work that externalizes balance values) rather than something
the stock engine consumes. A full class override remains the way to change
hardcoded values today.

## `mod.json`

See the [Mod Manifest Reference](Mod-Manifest-Reference) for the full field
list. Minimal example:

```json
{
  "id": "your-mod-id",
  "name": "Your Mod Name",
  "version": "1.0.0",
  "engineCompat": ">=0.1.0",
  "touches": {
    "classes": ["SomeClassName"],
    "data": ["balance.json"],
    "assets": ["some-icon.png"],
    "looseAssets": ["SWF/SHIP1.png"]
  },
  "priority": 0
}
```

`touches` must list **every** class, data file, and asset your mod
overrides or adds — this is both how the conflict system decides whether
two mods clash, and how the build catches mistakes. Validation runs both
directions at build time:

- A file declared in `touches` that doesn't actually exist → build fails,
  naming the missing file.
- A file that exists in your `src/`/`data/`/`assets/` but isn't declared →
  build fails, naming the undeclared file.

This means a mod **can't** silently touch something it didn't declare —
which matters because undeclared touches would otherwise let two mods
clobber the same file without the conflict system ever noticing.

`engineCompat` is checked against `engine/engine.manifest.json`'s
`engineVersion` at build time. Only the `>=X.Y.Z` form is supported. A mod
that needs a newer engine than you have fails the build immediately with a
clear message, instead of compiling against — and possibly silently
breaking on — an engine it wasn't written for.

## Enabling mods

List enabled mod ids in your local `mods/enabled.json` (never committed —
it's per-install) and run the build:

```json
["hello-world-example", "third-example", "fourth-example"]
```

```
node tools/modloader/build.js
```

Mods that touch disjoint things combine automatically, no prompts. Mods
that collide either hard-fail the build (equal priority) or the
higher-priority mod's file silently wins with a warning naming what got
suppressed (different priority) — full details in
[Conflict Resolution](Conflict-Resolution).

Builds are cached by content hash of all enabled mods' `src/`, `data/`, and
`assets/` folders — an unchanged mod set reuses the merged source tree
instead of recopying/recompiling. See
[Build Pipeline Internals](Build-Pipeline-Internals).

## Multiplayer compatibility (planned)

Not built yet — see [Roadmap](Roadmap). Once it exists, the built-in
multiplayer mod will touch the turn/state-machine classes documented in
[Engine Architecture](Engine-Architecture); any third-party mod touching
those same classes will conflict with multiplayer by the same rules as any
other mod collision. Everyone in an online session will need to run an
identical mod set — mismatches rejected on join via a build fingerprint.

## Worked examples

Read [Example Mods](Example-Mods) for a walkthrough of the six mods under
`mods/_examples/`, one per feature — copy whichever is closest to what
you're building.
