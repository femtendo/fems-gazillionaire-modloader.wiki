# 👾 fems-gazillionaire-modloader

A fan-made mod loader and online multiplayer patch for
**Gazillionaire**. 

**!!!NOTICE!!!**

`This project ships no original game code, art, or audio — it requires a legitimate Steam copy, verifies your installation before touching it, and always keeps a backup.`

The game is an Adobe AIR app wrapping a single compiled ActionScript 3 SWF,
with no documented mod API and no data-file modding path. This project
decompiled that SWF, reorganized it into a maintained source tree
(`engine/`), and built tooling to recompile it with mods layered on top —
so modders can do full overhauls (new mechanics, art, balance, entirely new
classes) rather than just config tweaks.

## Status

**v0.5 — Mod Loader: TESTING.** Decompile → organized engine source →
recompile pipeline, mod package format (class/asset/data overrides + new
classes), conflict detection with priority overrides, build caching, and
an installer/patcher with hash verification and backup/restore. The
compiled build boots to the real game on a real Steam install, with mods
applied — confirmed live, not just via headless tests. See
[Known Issues](Known-Issues) for what that took to fix, and the
[Roadmap](Roadmap) for what's next (mod stacking through a real build is
the next thing to verify, ahead of starting multiplayer).

## Where to start

- **Playing / installing:** [Installing & Uninstalling](Installing-and-Uninstalling)
- **Writing a mod:** [Modding Guide](Modding-Guide) → [Mod Manifest Reference](Mod-Manifest-Reference) → [Example Mods](Example-Mods)
- **Understanding how mods combine:** [Conflict Resolution](Conflict-Resolution)
- **Digging into the decompiled game itself:** [Engine Architecture & Full Class Tree](Engine-Architecture) — the full 156-file tree, categorized, plus the turn/state-machine and market/economy reference. Start here if you're planning a total conversion.
- **How the build actually works:** [Build Pipeline Internals](Build-Pipeline-Internals)
- **Running the test suites:** [Testing](Testing)
- **What's still rough:** [Known Issues](Known-Issues)

Repo: https://github.com/femtendo/fems-gazillionaire-modloader

Have fun and report issues!
