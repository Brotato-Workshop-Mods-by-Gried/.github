# Brotato Workshop Mods by GriEd

Quality-of-life and UI mods for [Brotato](https://store.steampowered.com/app/1942280/Brotato/),
built with Godot 3 and [ModLoader](https://github.com/GodotModding/godot-mod-loader) 6.3.0.
All mods are published on the Steam Workshop under the namespace **GriEd**.

📦 **Steam Workshop collection:** [More Stats](https://steamcommunity.com/sharedfiles/filedetails/?id=3846927719)

## Mods

| Mod | What it does | Game | Workshop | Repo |
|---|---|---|---|---|
| **Tab Manager** | Base mod for extra tabs in the stats panel (shop, level-up screen, pause menu, end of run). Other mods register their tabs through it; in co-op the tabs become extra carousel pages. Adds nothing visible on its own. | 1.2.0.4 | [3845451096](https://steamcommunity.com/sharedfiles/filedetails/?id=3845451096) | [brotato-tab-manager](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager) |
| **Mutation Log** | Adds a *Mutations* tab that lists the current round's mutations (Primal Dread): removed maluses, effects copied onto the Tumor, better-tier replacements. Works on its own and uses Tab Manager if it's installed. | 1.2.0.3, 1.2.0.4 | [3844296898](https://steamcommunity.com/sharedfiles/filedetails/?id=3844296898) | [mutation-log](https://github.com/Brotato-Workshop-Mods-by-Gried/mutation-log) |

### Planned

- **Effective Player Stats**: shows the stat values that actually apply in a run (needs Tab Manager)
- **Co-op Stats**: stats for co-op runs (needs Tab Manager)

## For mod authors

Want to add your own tab to the stats panel? Use **Tab Manager** as a dependency
and register your tab with one call, so it won't clash with other mods' tabs. See the
[Tab Manager README](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager#readme) for the API.

## Repositories

- [`brotato-tab-manager`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-tab-manager): source of `GriEd-TabManager`
- [`mutation-log`](https://github.com/Brotato-Workshop-Mods-by-Gried/mutation-log): source of `GriEd-MutationLog`
- [`brotato-workshop-mod-workspace`](https://github.com/Brotato-Workshop-Mods-by-Gried/brotato-workshop-mod-workspace): release zips, Steam change notes, Workshop texts and plans for upcoming mods

## Feedback

Found a bug or have an idea? Open an issue in the mod's repo, or leave a comment
on its Steam Workshop page.

<sub>Brotato is made by Blobfish. These are fan-made mods and are not affiliated with Blobfish.</sub>
