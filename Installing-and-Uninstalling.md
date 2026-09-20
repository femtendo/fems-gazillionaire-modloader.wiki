# Installing & Uninstalling

## Requirements

- A legitimate Steam copy of Gazillionaire (macOS; Windows path is a
  `--target` override, not yet exercised end-to-end).
- Java (for the JPEXS decompiler, dev-tool only) and the Apache Flex SDK
  (fetched automatically).

## Building

```
git clone https://github.com/femtendo/fems-gazillionaire-modloader.git
cd fems-gazillionaire-modloader
tools/fetch-sdk.sh                  # once — downloads the Flex/AIR SDK to tools/.sdk/ (gitignored)
node tools/modloader/build.js       # builds engine/src (+ any mods listed in mods/enabled.json)
```

Output lands at `build/output/gazillionaire-modded.swf` (also gitignored —
this is a local build artifact, never committed).

To build with mods, list their ids in `mods/enabled.json` (not committed —
this file is user-local) before running the build:

```json
["hello-world-example", "third-example"]
```

See [Modding Guide](Modding-Guide) for how mods combine and what happens on
conflicts.

## Installing (patching your local copy)

```
tools/installer/install.sh install
```

What it does, in order:
1. Locates your Steam install (default macOS path baked in; override with
   `--target /path/to/Gazillionaire.swf`).
2. **Hash-verifies** the target SWF against `engine/engine.manifest.json`'s
   `officialSwfSha256` — refuses to touch anything that doesn't match the
   known-good original.
3. Backs up the verified original to `Gazillionaire.swf.original-backup`
   — refuses to run again and clobber an existing backup.
4. Copies `build/output/gazillionaire-modded.swf` into place.
5. On macOS: patches `Info.plist` (opts out of Automatic/Sudden
   Termination) and `application.xml` (`<visible>true</visible>`, working
   around an AIR/AVM2 boot-visibility quirk on this platform), then
   re-signs the bundle ad hoc so the patched contents match its code
   signature.

## Uninstalling

```
tools/installer/install.sh restore
```

Copies the backup back over the target, reverts the `Info.plist`/
`application.xml` patches applied by `install` (macOS only), re-signs,
re-verifies the restored SWF's hash against the manifest (refuses to
restore a corrupted backup), and deletes the backup file. Restoring now
returns the bundle to a state that diffs byte-identical against a
pristine copy (previously it only reverted the SWF, silently leaving the
two patches in place).

## Safety notes

- The installer will **never** overwrite a file it can't verify the hash
  of, and never double-clobbers a backup.
- `tests/installer/install.test.sh` exercises all of this against synthetic
  fixture files — it never touches a real Steam install or a real SWF. Run
  it any time with `bash tests/installer/install.test.sh`.
