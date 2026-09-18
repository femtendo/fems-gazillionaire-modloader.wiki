# Engine Architecture & Full Class Tree

Expert reference for anyone planning a total conversion. This covers where
everything lives in `engine/src` (all 156 files, categorized), then the
actual turn/state-machine and market/economy mechanics you'll be hooking
into.

## Overview

The game's logic lives entirely in `engine/src` — a source tree derived
from the shipped `Gazillionaire.swf` (Adobe AIR wrapper, single compiled
AS3 SWF) via JPEXS decompilation, then reorganized and fixed up into a
maintained codebase. Every class is **top-level with no package nesting**
(`package { public class Foo { ... } }`), so class name maps directly to
filename — `Foo` is always `engine/src/Foo.as`. This matters for modding:
your `touches.classes` entries and `src/<Name>.as` paths never need a
package prefix.

`tools/` contains the build pipeline (turns `engine/src` + enabled mods
into a runnable patch) and the installer (applies it to a local Steam
install, hash-verified with backup/restore). See
[Build Pipeline Internals](Build-Pipeline-Internals) for how the merge
actually works.

## The full file tree

Of 156 `.as` files, **11 contain actual game logic**. The other 145 are
decompiler output for embedded assets (icons, planet art, UI chrome,
localization bundles, cursor/theme graphics) with no logic worth reading —
listed here for completeness so you can rule a file out at a glance rather
than opening it.

### Game logic (11 files — everything else is asset plumbing)

| File | What it is |
|------|------------|
| `engine/src/Gazillionaire.as` | App entry point — all UI frames + game logic (~106K lines, ~5.2MB) |
| `engine/src/GameType.as` | Master game-state container (turn, players, market, weather, stock) |
| `engine/src/PlayerType.as` | Per-player state (cash, cargo, ship, crew, warehouse) |
| `engine/src/OpponentType.as` | Per-opponent (AI) state |
| `engine/src/GameStrings.as` | Localization string table |
| `engine/src/CustomPreloader.as` | App preloader UI |
| `engine/src/LoadScreen.as` | Loading screen (fade in/out timer) |
| `engine/src/_Gazillionaire_FlexInit.as` | Flex framework bootstrap |
| `engine/src/GradientBarSkin.as` | Custom UI skin |
| `engine/src/GradientTrackSkin.as` | Custom UI skin |
| `engine/src/CustomComboBoxSkin.as` | Custom UI skin |

### Everything else, by category (145 files)

<details>
<summary>All 145 asset/decompiler-support files, grouped (click to expand)</summary>


**CSS/theme asset loader** (56)

- `engine/src/_class_embed_css_Assets_swf_976127064___brokenImage_658189327.as`
- `engine/src/_class_embed_css_Assets_swf_976127064_mx_skins_cursor_BusyCursor_487872263.as`
- `engine/src/_class_embed_css_Assets_swf_976127064_mx_skins_cursor_DragCopy_806051697.as`
- `engine/src/_class_embed_css_Assets_swf_976127064_mx_skins_cursor_DragLink_806313702.as`
- `engine/src/_class_embed_css_Assets_swf_976127064_mx_skins_cursor_DragMove_806339277.as`
- `engine/src/_class_embed_css_Assets_swf_976127064_mx_skins_cursor_DragReject_681200837.as`
- `engine/src/_class_embed_css_b_x2_dn_swf_77392359_80761093_dataClass.as`
- `engine/src/_class_embed_css_b_x2_dn_swf_77392359_80761093.as`
- `engine/src/_class_embed_css_b_x2_mo_swf_335978239_175555539_dataClass.as`
- `engine/src/_class_embed_css_b_x2_mo_swf_335978239_175555539.as`
- `engine/src/_class_embed_css_b_x2_up_swf_565934968_340354117_dataClass.as`
- `engine/src/_class_embed_css_b_x2_up_swf_565934968_340354117.as`
- `engine/src/_class_embed_css_b_x2_up_swf_565934968_340354118_dataClass.as`
- `engine/src/_class_embed_css_b_x2_up_swf_565934968_340354118.as`
- `engine/src/_class_embed_css_b_x3_dn_swf_1820202694_745722986_dataClass.as`
- `engine/src/_class_embed_css_b_x3_dn_swf_1820202694_745722986.as`
- `engine/src/_class_embed_css_b_x3_mo_swf_2078788574_683813778_dataClass.as`
- `engine/src/_class_embed_css_b_x3_mo_swf_2078788574_683813778.as`
- `engine/src/_class_embed_css_b_x3_up_swf__1986221993_1815107817_dataClass.as`
- `engine/src/_class_embed_css_b_x3_up_swf__1986221993_1815107817.as`
- `engine/src/_class_embed_css_f_empty_swf__416068855_1574736089_dataClass.as`
- `engine/src/_class_embed_css_f_empty_swf__416068855_1574736089.as`
- `engine/src/_class_embed_css_f_endblue_swf_1667013489_1828896639_dataClass.as`
- `engine/src/_class_embed_css_f_endblue_swf_1667013489_1828896639.as`
- `engine/src/_class_embed_css_f_endred_swf_735613634_1127775762_dataClass.as`
- `engine/src/_class_embed_css_f_endred_swf_735613634_1127775762.as`
- `engine/src/_class_embed_css_f_fillblue_png__944102544_696470983.as`
- `engine/src/_class_embed_css_f_fillred_png_97191697_987149254.as`
- `engine/src/_class_embed_css_f_full_swf_392505595_2100659351_dataClass.as`
- `engine/src/_class_embed_css_f_full_swf_392505595_2100659351.as`
- `engine/src/_class_embed_css_gripper_up_png__1147833896_1566397784.as`
- `engine/src/_class_embed_css_mac_close_down_png_1810215554_222415538.as`
- `engine/src/_class_embed_css_mac_close_over_png_912220596_2027733068.as`
- `engine/src/_class_embed_css_mac_close_up_png_978951483_2125766469.as`
- `engine/src/_class_embed_css_mac_max_dis_png_383647856_1603147588.as`
- `engine/src/_class_embed_css_mac_max_down_png_209894422_1077444074.as`
- `engine/src/_class_embed_css_mac_max_over_png__688100536_1285742312.as`
- `engine/src/_class_embed_css_mac_max_up_png_1611922383_1155782463.as`
- `engine/src/_class_embed_css_mac_min_dis_png__293784738_393350258.as`
- `engine/src/_class_embed_css_mac_min_down_png_684320488_895589496.as`
- `engine/src/_class_embed_css_mac_min_over_png__213674470_948261914.as`
- `engine/src/_class_embed_css_mac_min_up_png__211045599_1953174353.as`
- `engine/src/_class_embed_css_win_close_down_png_1345060949_1964794325.as`
- `engine/src/_class_embed_css_win_close_over_png_447065991_1526848935.as`
- `engine/src/_class_embed_css_win_close_up_png__1922087986_1039254206.as`
- `engine/src/_class_embed_css_win_max_dis_png__402670723_233731217.as`
- `engine/src/_class_embed_css_win_max_down_png_1603822249_191957175.as`
- `engine/src/_class_embed_css_win_max_over_png_705827291_772282149.as`
- `engine/src/_class_embed_css_win_max_up_png__76010718_1667118254.as`
- `engine/src/_class_embed_css_win_min_dis_png__1080103317_951229137.as`
- `engine/src/_class_embed_css_win_min_down_png_2078248315_608071429.as`
- `engine/src/_class_embed_css_win_min_over_png_1180253357_1655963331.as`
- `engine/src/_class_embed_css_win_min_up_png__1898978700_2122316684.as`
- `engine/src/_class_embed_css_win_restore_down_png_858281023_9501489.as`
- `engine/src/_class_embed_css_win_restore_over_png__39713935_485649921.as`
- `engine/src/_class_embed_css_win_restore_up_png_1550027320_1865955528.as`

**Flex localization ResourceBundle** (10)

- `engine/src/en_US$collections_properties.as`
- `engine/src/en_US$components_properties.as`
- `engine/src/en_US$containers_properties.as`
- `engine/src/en_US$controls_properties.as`
- `engine/src/en_US$core_properties.as`
- `engine/src/en_US$effects_properties.as`
- `engine/src/en_US$layout_properties.as`
- `engine/src/en_US$skins_properties.as`
- `engine/src/en_US$styles_properties.as`
- `engine/src/en_US$utils_properties.as`

**Framework/decompiler-support class** (3)

- `engine/src/_Gazillionaire_mx_managers_SystemManager.as`
- `engine/src/_mx_skins_spark_PanelBorderSkinWatcherSetupUtil.as`
- `engine/src/LoadScreen_LoadScreenGraphic.as`

**Icon asset loader** (12)

- `engine/src/Gazillionaire_BoyHandUpIconClass.as`
- `engine/src/Gazillionaire_BoyIconClass.as`
- `engine/src/Gazillionaire_CrewIconClass.as`
- `engine/src/Gazillionaire_GirlHandUpIconClass.as`
- `engine/src/Gazillionaire_GirlIconClass.as`
- `engine/src/Gazillionaire_InsureNoIconClass.as`
- `engine/src/Gazillionaire_InsureYesIconClass.as`
- `engine/src/Gazillionaire_LampOffIconClass.as`
- `engine/src/Gazillionaire_LampOnIconClass.as`
- `engine/src/Gazillionaire_PickUpIconClass.as`
- `engine/src/Gazillionaire_WarehouseClosedIconClass.as`
- `engine/src/Gazillionaire_WarehouseIconClass.as`

**MXML-embedded asset loader** (35)

- `engine/src/Gazillionaire__embed_mxml_b_circle_swf_437016774_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_b_circle_swf_437016774.as`
- `engine/src/Gazillionaire__embed_mxml_Frame_help3_swf_987142362_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_Frame_help3_swf_987142362.as`
- `engine/src/Gazillionaire__embed_mxml_i_arrow_swf_203146964_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_i_arrow_swf_203146964.as`
- `engine/src/Gazillionaire__embed_mxml_i_bank_png_875063226.as`
- `engine/src/Gazillionaire__embed_mxml_i_crew_png_2098755320.as`
- `engine/src/Gazillionaire__embed_mxml_i_explore_png_947232998.as`
- `engine/src/Gazillionaire__embed_mxml_i_file_png_1206360646.as`
- `engine/src/Gazillionaire__embed_mxml_i_fuel_png_1476944570.as`
- `engine/src/Gazillionaire__embed_mxml_i_girl_png_1595436922.as`
- `engine/src/Gazillionaire__embed_mxml_i_help_png_1222090056.as`
- `engine/src/Gazillionaire__embed_mxml_i_insure_no_png_1159808676.as`
- `engine/src/Gazillionaire__embed_mxml_i_lamp_off_png_1406397126.as`
- `engine/src/Gazillionaire__embed_mxml_i_loan_png_2145939130.as`
- `engine/src/Gazillionaire__embed_mxml_i_market_png_76276998.as`
- `engine/src/Gazillionaire__embed_mxml_i_money_png_204001112.as`
- `engine/src/Gazillionaire__embed_mxml_i_planet_swf_630432904_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_i_planet_swf_630432904.as`
- `engine/src/Gazillionaire__embed_mxml_i_stock_png_2011449636.as`
- `engine/src/Gazillionaire__embed_mxml_i_supply_png_613147836.as`
- `engine/src/Gazillionaire__embed_mxml_i_target_swf_976591674_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_i_target_swf_976591674.as`
- `engine/src/Gazillionaire__embed_mxml_i_tax_png_1808686438.as`
- `engine/src/Gazillionaire__embed_mxml_i_warehouse_png_623462182.as`
- `engine/src/Gazillionaire__embed_mxml_i_zinn_png_2098754180.as`
- `engine/src/Gazillionaire__embed_mxml_stars_bg_main_swf_835323288_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_stars_bg_main_swf_835323288.as`
- `engine/src/Gazillionaire__embed_mxml_stars_main_swf_1623989498_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_stars_main_swf_1623989498.as`
- `engine/src/Gazillionaire__embed_mxml_TILO1_SWF_1460587624_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_TILO1_SWF_1460587624.as`
- `engine/src/Gazillionaire__embed_mxml_VEXX1_SWF_1452207462_dataClass.as`
- `engine/src/Gazillionaire__embed_mxml_VEXX1_SWF_1452207462.as`

**Planet asset data class** (14)

- `engine/src/Gazillionaire_PlanetBass1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetFrac1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetHork1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetLoro1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetMira1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetNosh1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetOoom1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetPyke1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetQueg1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetStye1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetTilo1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetVexx1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetXeen1Class_dataClass.as`
- `engine/src/Gazillionaire_PlanetZile1Class_dataClass.as`

**Planet asset loader** (14)

- `engine/src/Gazillionaire_PlanetBass1Class.as`
- `engine/src/Gazillionaire_PlanetFrac1Class.as`
- `engine/src/Gazillionaire_PlanetHork1Class.as`
- `engine/src/Gazillionaire_PlanetLoro1Class.as`
- `engine/src/Gazillionaire_PlanetMira1Class.as`
- `engine/src/Gazillionaire_PlanetNosh1Class.as`
- `engine/src/Gazillionaire_PlanetOoom1Class.as`
- `engine/src/Gazillionaire_PlanetPyke1Class.as`
- `engine/src/Gazillionaire_PlanetQueg1Class.as`
- `engine/src/Gazillionaire_PlanetStye1Class.as`
- `engine/src/Gazillionaire_PlanetTilo1Class.as`
- `engine/src/Gazillionaire_PlanetVexx1Class.as`
- `engine/src/Gazillionaire_PlanetXeen1Class.as`
- `engine/src/Gazillionaire_PlanetZile1Class.as`

**Style registration (CSS-like, no logic)** (1)

- `engine/src/_Gazillionaire_Styles.as`

</details>

## Turn / game-state classes

These four are the core state-machine classes driving the turn-based
economy:

| Class | Role |
|-------|------|
| `GameType` | Master game-state container. Holds turn counter, player/opponent arrays, commodity rates/prices/availability per planet, weather, news, auction state, stock-price trends, difficulty, level, and all `activate*` feature-unlock flags. Serializes/deserializes to `ByteArray` for save/load. |
| `PlayerType` | Per-player state: cash, cargo tons/capacity, commodity stock (`comS`) and purchase-price (`comPP`) per slot, current planet, ship, crew, fuel, loan/zinn, warehouse arrays, share-price array, history, facility fees, bankruptcy flag, `turnTaken` flag, `quick*` shortcut booleans. |
| `OpponentType` | Per-opponent (AI) state: `netWorth`, planet, travel time, `turnTaken`, commodity tags, ship tons, cash, IQ, history, facility data, share array. |
| `GameStrings` | Localization string table — all UI text looked up by key via `getString(key)`. |

### Turn advancement

Driven entirely by `frm_Travel3_load()` in `Gazillionaire.as` (~line
66994) — the single end-of-turn / next-turn dispatcher:

1. Sets `g.isMidTurn = false`, increments `g.playerTurnCounter`.
2. If `playerTurnCounter >= playerNumberOf + opNumberOf` (everyone has
   acted this round):
   - Resets `playerTurnCounter = -1`, increments `g.turn`.
   - Resets every player's/opponent's `turnTaken` flag.
   - Runs end-of-turn calculations, in order:
     `frm_Travel3_stockMarket()` → `frm_Travel3_newsEvent()` →
     `frm_Travel3_travel()` → `frm_Travel3_auction()` →
     `frm_Travel3_economicChange()` → `frm_Travel3_commodityAvailable()` →
     `frm_Travel3_commodityPrice()` → randomize `fuelCost` per planet →
     `frm_Travel3_gameEvents()` (turn > 4) →
     `frm_Travel3_opponentEvents()` (turn > 4) → recalc every
     player's/opponent's `netWorth` → `frm_Travel3_history()` →
     `frm_Travel3_winCheck()`.
   - Recurses into `frm_Travel3_load()` for the next player's turn screen.
3. Otherwise: reads `g.playerOrder[playerTurnCounter]`, advances to that
   player/opponent's turn screen.

### Player turn flow (within one player's turn)

`frm_PlayerTurn_load()` (shows current player, checks turn limit) →
`frm_PlayerTurn_continue()` (on "continue" click) →
`frm_PlayerTurn2_enter()` (action phase) → `frm_PlayerTurn2_continue()`
(after actions, → ship selection) → `frm_ChooseShip_load()` /
`frm_ChooseShip2_confirm_selection()` / `frm_ChooseShip3_continue()` (per
player) → after the last player: `g.player = 0`, shows `frm_PlayerTurn`
for the next turn, which eventually calls `frm_Travel3_load()` again.

### Key `GameType` fields

- `g.turn` — current turn (1-based) · `g.player` — current player index (0-based)
- `g.playerNumberOf` / `g.opNumberOf` — player count / opponent count (always 6)
- `g.playerOrder[]` — turn order (player indices 0–5, opponent indices 6–11)
- `g.playerTurnCounter` — turns completed this round · `g.isMidTurn`
- `g.winner` / `g.winningPoint` — win tracking
- `g.comR[planet][cat][item]` / `comP[...]` / `comA[...]` — commodity rate / price / availability
- `g.stockPrice[planet][turn]` / `stockTrend[planet]` / `stockCrash[planet]`
- `g.activateTurn` … `g.activateStock` — tutorial/feature unlock thresholds (1–17)

### Key `PlayerType` fields

- `g.p[i].cash`, `.cargoTons`/`.cargoCapacity`, `.comS[cat][item]`/`.comPP[cat][item]`
- `.planet`/`.planetLast`, `.playerShip` (1–12), `.bankrupt`, `.turnTaken`
- `.warehouse[planet][cat][item]`, `.share[planet]`
- `.netWorth` = cash + stock×share + savings − loan − zinnLoan

## Market / economy logic

No separate `Market`/`Cargo`/`Ship` classes exist — the decompilation
inlined all of this as methods on `Gazillionaire.as` operating on
`GameType`/`PlayerType` fields:

| Method | ~Line | Role |
|--------|-------|------|
| `frm_Market_buy_sell(param1:int)` | 54703 | Dispatches buy vs. sell based on whether the player already holds the commodity |
| `frm_Market_buy()` | 54739 | Checks cash/capacity/availability; updates `comS`, `comPP`, `cargoTons`, `comA`; calls `subtract_cash()` |
| `frm_Market_sell()` | 54797 | Updates `cash`, `cargoTons`, `comA`, `comS`, `comPP`; accumulates `sellingProfit` |
| `frm_ShipInfo_load()` | 56199 | Ship info screen (size/fuel/crew/engine/passenger/cargo/fuel use) |
| `frm_ShipInfo_size()` / `_larger()` / `_fuel_tank()` / `_crew()` / `_engine()` / `_passenger()` / `_cargo()` / `_fuel_use()` | 53994–54051 | Ship modification actions |
| `select_player_ship(param1:int, param2:int)` | 50486 | Assigns ship specs (passengerCapacity, crew, fuelCapacity, cargoCapacity, engine) |
| `frm_ChooseShip_load()` / `_choose_ship()` / `_confirm_selection()` / `_continue()` | 50343–50701 | Ship selection UI flow |
| `frm_Travel1_move_ship(param1:TimerEvent)` | 63036 | Ship movement between planets |
| `frm_Travel3_opponentBuySell(param1:int)` | 67382 | Opponent buy/sell |
| `frm_Travel3_opponentBuysEngine(param1:int)` | 67675 | Opponent engine upgrade |
| `frm_Travel3_opponentBuyShip(param1:int)` | 67711 | Opponent ship purchase |
| `frm_Travel3_auctionShip()` | 70073 | Auction ship selection |
| `frm_Stock_buy()` / `frm_Stock_sell()` | 53750 / 53793 | Stock market buy/sell |
| `frm_Travel3_stockMarket()` / `_commodityAvailable()` / `_commodityPrice()` / `_economicChange()` / `_gameEvents()` / `_opponentEvents()` / `_winCheck()` | — | End-of-turn calculations, see turn-advancement order above |
| `bankrupt_player(param1:int)` | 48564 | Marks a player bankrupt (`netWorth = -10,000,000,000`) |
| `subtract_cash(param1:int, param2:Number)` | — | Decrements a player's cash |

**Commodity model:** 7 planets × 3 categories × 6 items = 126 slots. Each
has a rate (max), price-per-ton, and available quantity. Buying reduces
availability and increases the player's stock; selling returns stock to
the market and pays out `(current price − purchase price) × tons`.

**Ship model:** 12 ship types (indices 1–12), fixed specs per type
(passenger capacity, crew, fuel capacity, cargo capacity, engine class),
assigned via `select_player_ship()`.

**Warehouse model:** per-player, per-planet: `warehouse[planet][cat][item]`
(tons), `warehouseGoodsValue[planet][cat][item]` (value),
`warehouseT[planet]` (total tons).

## Steam bridge — currently empty

**Zero references** to `FRESteamWorks`, `ExtensionContext`, or any Steam
SDK class anywhere in the 156 decompiled files. The only existing
network/external integration is a custom PHP server: `navigateToURL` to
`/makeSharedGame.php` for shared-game creation, and
`load_online_game()`/`frm_LoadGame_online_autosave()` saving/loading
Base64-encoded `ByteArray` state via `username`/`password`/`game_id`/
`game_turn` params. Local save uses
`SharedObject.getLocal("LavamindGazillionaireSaveData")`.

This means multiplayer (see [Roadmap](Roadmap)) starts from nothing on the
networking side — either rebuilding FRESteamWorks against a current
Steamworks SDK, or hand-writing a minimal native extension.

## Decompilation cleanup already done

Two real fixes were needed to get a clean recompile (both already applied,
documented here so you know what to expect if you're touching these
areas):

- `GradientBarSkin.as` / `GradientTrackSkin.as` used the `mx_internal`
  namespace without importing/declaring it — JPEXS doesn't reconstruct
  that automatically. Fixed with an explicit
  `import mx.core.mx_internal; use namespace mx_internal;`.
- Assets referenced by `[Embed(source="assets/...")]` must live under
  `engine/src/assets/`, not a sibling `engine/assets/` — Flex resolves
  relative `Embed` paths against the *source file's* directory. This is
  also why mod `assets/` overlays land at `<merged-tree>/assets/`, not
  anywhere else — see [Build Pipeline Internals](Build-Pipeline-Internals).

42 wrapper classes also carried a vestigial
`[Embed(source="/_assets/assets.swf", symbol="symbolNN")]` class-level tag
left over from the original compiled symbol registration; harmless to
delete since each one loads its real bytes from a sibling `_dataClass`
companion instead. Full list and the handful of exceptions (blank
placeholder fill-color sprites with no `_dataClass` companion) are in
`docs/known-issues.md` in the repo — see [Known Issues](Known-Issues).
