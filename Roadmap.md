# Roadmap

## v0.5 — Mod Loader: done

- Decompile → organized `engine/src` → recompile pipeline (zero-mod
  baseline proven byte-identical in behavior).
- Mod package format: full-file class override, brand-new classes,
  asset drop-ins, key-level data merge.
- Conflict detection with priority-based suppression, validated against
  a real build (not just unit tests) for every override kind.
- Touches validation (both directions) and `engineCompat` checking —
  previously documented but unimplemented, now real and tested.
- Build caching keyed on mod content hashes.
- Installer/patcher: hash-verify, backup, install, restore.
- Full headless test coverage across all of the above — see
  [Testing](Testing).

## v0.9 — Multiplayer: not started

Built as `mods/_builtin/multiplayer/` — a first-class mod in the same
pipeline, declaring `touches.classes` on the turn/state-machine classes
documented in [Engine Architecture](Engine-Architecture). Any third-party
mod touching those same classes will conflict with it under the normal
conflict rules — accepted limitation, not a bug.

Planned work:

1. **Wire the turn state machine.** Replace "wait for local input from the
   next physical player" with "wait for a network message from the next
   remote player," reusing the existing hotseat state-application code
   wherever possible.
2. **Steamworks integration.** The decompiled source has **zero**
   `FRESteamWorks`/Steam SDK references — starting from nothing. Preferred
   path: rebuild FRESteamWorks against a current Steamworks SDK (Mac
   `.framework`/ANE, Windows `.dll`/ANE) using its existing cross-platform
   build scripts; test AppID 480 (Spacewar) if no real AppID exists yet.
   Fallback: hand-write a minimal ANE wrapping just
   `SteamMatchmaking`/`SteamFriends`/`SteamNetworkingMessages`. Either way,
   isolated behind one `SteamBridge.as` class.
3. **Mod-parity enforcement.** Build fingerprint = SHA-256 over sorted
   `(modId, modVersion, contentHash)` for all enabled mods, set as lobby
   metadata by the host, compared by joiners before completing the P2P
   handshake — mismatch rejected with a diff naming exactly which mod(s)
   differ.
4. **Testing.** Two-instance local test (lobby creation, invite, matching
   fingerprints, a full networked turn syncing state both directions),
   negative test for mismatched mod sets, cross-platform Mac+Windows test
   once the native piece exists.

## Known biggest risks going into v0.9

- Cross-platform native extension work is the single largest engineering
  risk in the project — spike Mac first via the FRESteamWorks rebuild
  path before attempting Windows or falling back to a hand-written ANE.
- No registered Steamworks AppID yet — develop against test AppID 480
  first.
