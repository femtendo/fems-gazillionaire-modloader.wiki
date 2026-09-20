# Testing

Four self-contained test scripts, no test framework, no fixtures directory
— each is runnable directly and cleans up after itself.

```
node tests/modloader/conflicts.test.js
bash tests/modloader/build-integration.test.sh
bash tests/modloader/full-feature.test.sh
bash tests/installer/install.test.sh
```

## `tests/modloader/conflicts.test.js`

Pure-logic unit tests against `computeTouchSets`/`detectConflicts` with
synthetic in-memory manifests (no real files, no compiler). Covers:
disjoint mods (no conflict), equal-priority overlap (hard failure, both
mod ids + overlap named), different-priority overlap (suppression, winner
named), and that `data:`/`asset:` prefixes keep those namespaces from
colliding with class names.

## `tests/modloader/build-integration.test.sh`

Drives the **real** `build.js` (not just the pure logic) against the real
engine and real `mxmlc`. Covers:
- Two disjoint real mods (`hello-world-example` + `second-example`)
  building together, both overrides verified present in the merged tree,
  `engine/src/` verified untouched.
- A real equal-priority class conflict aborting the actual build, output
  naming both mods and the overlapping class.

## `tests/modloader/full-feature.test.sh`

The comprehensive one — every override kind and every guard rail, all
against the real build:

1. A 5-mod stack (class override + new class + asset override + two
   disjoint data mods) building clean in one pass; asserts the new class
   file, the asset bytes, and both data mods' merged keys are all actually
   present in the merged tree.
2. Rebuilding the identical set reports a cache hit.
3. Two mods setting the *same* data key, equal priority → real build
   hard-fails, output names the key.
4. Two mods overriding the same class at different priority → real build
   **succeeds**, and the higher-priority mod's file content is the one
   that survived in the merged tree (not just a unit-tested code path).
5. A mod with an undeclared extra file → real build rejects it before
   compiling, naming the file.
6. A mod declaring an `engineCompat` the current engine doesn't satisfy →
   real build rejects it, naming the mismatch.

Temp fixture mods for the negative-path cases (3, 5, 6) live under
`mods/_examples/_*` during the run only — cleaned up via a glob in the
script's exit trap, never committed.

## `tests/installer/install.test.sh`

Exercises `tools/installer/install.sh` against synthetic fixture files in
a `mktemp -d` sandbox — never a real Steam install, never a real SWF.
Covers: hash-verified install (backup + patch), refusing a second install
over an existing backup, restore reversing the patch and removing the
backup, and refusing to install when the target's hash doesn't match the
manifest.

## What isn't automated yet

Actually launching the patched game and eyeballing that a mod's change is
visible — the test suite proves the *mechanism* (right bytes land in the
right place, compiler accepts them), not that the in-game result looks
right. Done manually, not automated: zero-mod boot and a single mod's
actual gameplay effect (`hello-world-mod`'s string override) have both
been confirmed live on a real Steam install. **Not yet done, manual or
automated: launching a build with two or more mods stacked together** —
`build-integration.test.sh`/`full-feature.test.sh` prove multi-mod
*compiles* merge correctly, but nobody's launched the resulting SWF yet.
Worth doing before shipping a real content mod that stacks with others.
