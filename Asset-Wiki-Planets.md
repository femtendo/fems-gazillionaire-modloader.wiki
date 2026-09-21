# Planets Asset Catalog

Every planet's assets, in one place. Previously these were scattered across
[Main Game Assets](Asset-Wiki-Main-Game-Assets), [Ships and
Characters](Asset-Wiki-Ships-and-Characters), and [Resources
Folder](Asset-Wiki-Resources-Folder) — this page consolidates all of it, one
planet at a time, so re-skinning a single planet doesn't mean hunting across
three pages.

## How planet art is actually used

`internal function planet_image(param1:int, param2:int):String`
(`Gazillionaire.as` ~line 49971) is the only place that builds a
planet-surface asset path at runtime, by planet index (`param1`, 0–13) and a
"variant" (`param2`):

| Variant | Path built | Shown at | Status |
|---|---|---|---|
| 0 / omitted | `SWF/<PLANET>.SWF` | Planet-arrival view | **Live** — same bytes as the main-SWF icon and the resources-folder copy (see below) |
| 2 | `SWF/<PLANET>2.SWF` | Turn-start view (`frm_Travel6_image`, the only caller, always passes `2`) | **Live** |
| 3 | `PNG/<PLANET>3.PNG` | Nowhere — no caller passes `3` | **Dead code** in the shipped build |

### Three-way duplicate

For every planet, the main-SWF icon class, the loose level-1 `SWF/<PLANET>.SWF`,
and the pre-build `resources/<PLANET>1.SWF` source file are the same bytes.
Only one thumbnail is shown per planet below for this trio — overriding the
main-SWF icon class covers all three.

Vexx and Tilo each additionally have a second, decompiler-generated wrapper
class pointing at the same bytes (a build-tool artifact, not a fourth asset).

## Planet table

| Planet | Lore | Icon (main-SWF class = level-1 SWF = resources-folder SWF) | Level-2 SWF (turn-start view) | Level-3 PNG (dead code) |
|---|---|---|---|---|
| **Vexx** (`planet_0`) | Capital planet, seat of the Imperial Magistrate | ![thumb](assets/planets/139.png)<br>`Gazillionaire_PlanetVexx1Class` | ![thumb](assets/planets/vexx2.swf.png)<br>`VEXX2.SWF` | ![thumb](assets/planets/vexx3.png)<br>`VEXX3.PNG` — ringed rocky/metallic planet |
| **Pyke** (`planet_1`) | L-Tech engine manufacturer world | ![thumb](assets/planets/171_Gazillionaire_PlanetPyke1Class_dataClass.png)<br>`Gazillionaire_PlanetPyke1Class` | ![thumb](assets/planets/pyke2.swf.png)<br>`PYKE2.SWF` | ![thumb](assets/planets/pyke3.png)<br>`PYKE3.PNG` |
| **Mira** (`planet_2`) | Capital of the Kukubian religion | ![thumb](assets/planets/173_Gazillionaire_PlanetMira1Class_dataClass.png)<br>`Gazillionaire_PlanetMira1Class` | ![thumb](assets/planets/mira2.swf.png)<br>`MIRA2.SWF` | ![thumb](assets/planets/mira3.png)<br>`MIRA3.PNG` |
| **Stye** (`planet_3`) | Financial hub, home of the Traders' Union | ![thumb](assets/planets/105_Gazillionaire_PlanetStye1Class_dataClass.png)<br>`Gazillionaire_PlanetStye1Class` | ![thumb](assets/planets/stye2.swf.png)<br>`STYE2.SWF` | ![thumb](assets/planets/stye3.png)<br>`STYE3.PNG` |
| **Loro** (`planet_4`) | Vacation / pleasure planet | ![thumb](assets/planets/88_Gazillionaire_PlanetLoro1Class_dataClass.png)<br>`Gazillionaire_PlanetLoro1Class` | ![thumb](assets/planets/loro2.swf.png)<br>`LORO2.SWF` | ![thumb](assets/planets/loro3.png)<br>`LORO3.PNG` |
| **Zile** (`planet_5`) | Mr. Zinn's home planet | ![thumb](assets/planets/92_Gazillionaire_PlanetZile1Class_dataClass.png)<br>`Gazillionaire_PlanetZile1Class` | ![thumb](assets/planets/zile2.swf.png)<br>`ZILE2.SWF` | ![thumb](assets/planets/zile3.png)<br>`ZILE3.PNG` |
| **Frac** (`planet_6`) | Voyager's Insurance headquarters | ![thumb](assets/planets/133_Gazillionaire_PlanetFrac1Class_dataClass.png)<br>`Gazillionaire_PlanetFrac1Class` | ![thumb](assets/planets/frac2.swf.png)<br>`FRAC2.SWF` | ![thumb](assets/planets/frac3.png)<br>`FRAC3.PNG` |
| **Tilo** (`planet_7`) | Gambler's planet | ![thumb](assets/planets/148.png)<br>`Gazillionaire_PlanetTilo1Class` (+ duplicate wrapper class) | ![thumb](assets/planets/tilo2.swf.png)<br>`TILO2.SWF` | ![thumb](assets/planets/tilo3.png)<br>`TILO3.PNG` |
| **Queg** (`planet_8`) | Smuggler's haven | ![thumb](assets/planets/125_Gazillionaire_PlanetQueg1Class_dataClass.png)<br>`Gazillionaire_PlanetQueg1Class` | ![thumb](assets/planets/queg2.swf.png)<br>`QUEG2.SWF` | ![thumb](assets/planets/queg3.png)<br>`QUEG3.PNG` |
| **Xeen** (`planet_9`) | Junkyard / mechanic's planet | ![thumb](assets/planets/138_Gazillionaire_PlanetXeen1Class_dataClass.png)<br>`Gazillionaire_PlanetXeen1Class` | ![thumb](assets/planets/xeen2.swf.png)<br>`XEEN2.SWF` | ![thumb](assets/planets/xeen3.png)<br>`XEEN3.PNG` |
| **Ooom** (`planet_10`) | Fortune-teller's planet | ![thumb](assets/planets/110_Gazillionaire_PlanetOoom1Class_dataClass.png)<br>`Gazillionaire_PlanetOoom1Class` | ![thumb](assets/planets/ooom2.swf.png)<br>`OOOM2.SWF` | ![thumb](assets/planets/ooom3.png)<br>`OOOM3.PNG` |
| **Hork** (`planet_11`) | Media capital | ![thumb](assets/planets/115_Gazillionaire_PlanetHork1Class_dataClass.png)<br>`Gazillionaire_PlanetHork1Class` | ![thumb](assets/planets/hork2.swf.png)<br>`HORK2.SWF` | ![thumb](assets/planets/hork3.png)<br>`HORK3.PNG` |
| **Bass** (`planet_12`) | Stock-analyst playground | ![thumb](assets/planets/85_Gazillionaire_PlanetBass1Class_dataClass.png)<br>`Gazillionaire_PlanetBass1Class` | ![thumb](assets/planets/bass2.swf.png)<br>`BASS2.SWF` | ![thumb](assets/planets/bass3.png)<br>`BASS3.PNG` |
| **Nosh** (`planet_13`) | Fuel depot planet | ![thumb](assets/planets/166_Gazillionaire_PlanetNosh1Class_dataClass.png)<br>`Gazillionaire_PlanetNosh1Class` | ![thumb](assets/planets/nosh2.swf.png)<br>`NOSH2.SWF` | ![thumb](assets/planets/nosh3.png)<br>`NOSH3.PNG` |

### Resources-folder duplicates (not shown above)

Every planet also has a `resources/<PLANET>1.SWF` pre-build source file,
byte-identical to the "Icon" column above. Overriding the main-SWF icon class
already covers it — there's no separate file for a mod to touch here.

## Overriding planet art

To re-skin a planet, replace at least:

1. The main-SWF icon class (`Gazillionaire_Planet<Name>1Class`, and for
   Tilo/Vexx also the duplicate wrapper class) via `mods/<mod>/src/` — the
   arrival-view icon.
2. The level-2 `SWF/<PLANET>2.SWF` file — the turn-start view. This one is
   loaded by filesystem path rather than `[Embed]`, so it needs the loose-SWF
   override pipeline described in [Known Issues](Known-Issues), not the
   `src/`-based class override.

The level-3 `PNG/<PLANET>3.PNG` files are dead code in the current build and
can be skipped.
