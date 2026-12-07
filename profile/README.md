# Brotato Workshop Mods by GriEd

Quality-of-life and UI mods for [Brotato](https://store.steampowered.com/app/1942280/Brotato/),
built with Godot 3 and [ModLoader](https://github.com/GodotModding/godot-mod-loader) 6.3.0.
All mods are published on the Steam Workshop under the namespace **GriEd**.

📦 **Steam Workshop collection:** [More Stats](https://steamcommunity.com/sharedfiles/filedetails/?id=3846927719) (the stats-tab mods)

## Mods

| Mod | What it does | Version | Game | Workshop | Repo |
|---|---|---|---|---|---|
| **Tab Manager** | Base mod for extra tabs in the stats panel (shop, level-up screen, pause menu, end of run). Other mods register their tabs through it; in co-op the tabs become extra carousel pages. Adds nothing visible on its own. | [1.0.4](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager/releases/tag/v1.0.4) | 1.2.0.4, 1.2.0.5 / 1.2.0.6 | [3845451096](https://steamcommunity.com/sharedfiles/filedetails/?id=3845451096) | [brotato-tab-manager](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager) |
| **Mutation Log** | Adds a *Mutations* tab that lists the current round's mutations (Primal Dread): removed maluses, effects copied onto the Tumor, better-tier replacements. Works on its own and uses Tab Manager if it's installed. | [1.1.1](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-mutation-log/releases/tag/v1.1.1) | 1.2.0.3, 1.2.0.4, 1.2.0.5 / 1.2.0.6 | [3844296898](https://steamcommunity.com/sharedfiles/filedetails/?id=3844296898) | [brotato-mutation-log](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-mutation-log) |
| **Co-op Stats** | Adds a *Co-op Stats* page in co-op that shows how the team's stats combine into the numbers the game uses: enemy count / HP / damage, material value, consumable and crate chances, curse and evolution (DLCs). Tooltips with formulas and each player's part. Needs Tab Manager. | [1.0.1](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-coop-stats/releases/tag/v1.0.1) | 1.2.0.4, 1.2.0.5 / 1.2.0.6 | [3847284521](https://steamcommunity.com/sharedfiles/filedetails/?id=3847284521) | [brotato-coop-stats](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-coop-stats) |
| **Effective Player Stats** | Adds an *Effective Player Stats* tab that shows what your stats really mean: effective HP and damage taken, healing per second, harvesting, your shop's tier chances from Luck, caps; in solo also material and crate chances and enemy scaling. Tooltips with formulas and your numbers. Needs Tab Manager. | [1.0.0](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-effective-player-stats/releases/tag/v1.0.0) | 1.2.0.4, 1.2.0.5 / 1.2.0.6 | [3851880779](https://steamcommunity.com/sharedfiles/filedetails/?id=3851880779) | [brotato-effective-player-stats](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-effective-player-stats) |
| **Random Tile Marker** | Colors the *?* (random character) tile in character selection like a character tile: Danger 0–5 background and Nightmare border show the average difficulty your unlocked characters have beaten on the selected map (rounded down). Works on its own; not part of the More Stats collection. | [1.0.0](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-random-tile-marker/releases/tag/v1.0.0) | 1.2.0.5 / 1.2.0.6 | [3852579101](https://steamcommunity.com/sharedfiles/filedetails/?id=3852579101) | [brotato-random-tile-marker](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-random-tile-marker) |

## For mod authors

Want to add your own tab to the stats panel? Use **Tab Manager** as a dependency
and register your tab with one call, so it won't clash with other mods' tabs. See the
[Tab Manager README](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager#readme) for the API.
Design guidelines for tabs (layout, controller focus, tooltips) are in the
[workspace repo](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-workshop-mod-workspace/blob/main/tab-manager/guidelines/DESIGN_GUIDELINES.md).

## Repositories

- [`brotato-tab-manager`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager): source of `GriEd-TabManager`
- [`brotato-mutation-log`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-mutation-log): source of `GriEd-MutationLog`
- [`brotato-coop-stats`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-coop-stats): source of `GriEd-CoopStats`
- [`brotato-effective-player-stats`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-effective-player-stats): source of `GriEd-EffectivePlayerStats`
- [`brotato-random-tile-marker`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-random-tile-marker): source of `GriEd-RandomTileMarker`
- [`brotato-workshop-mod-workspace`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-workshop-mod-workspace): release zips, Steam change notes, Workshop texts and plans for upcoming mods

## Feedback

Found a bug or have an idea? Open an issue in the mod's repo, or leave a comment
on its Steam Workshop page.

<sub>Brotato is made by Blobfish. These are fan-made mods and are not affiliated with Blobfish.</sub>
