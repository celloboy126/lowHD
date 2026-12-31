# lowHD + D2R QoL

## December 31, 2026 · lowHD and QoL

[Get the five ZIPs](https://github.com/celloboy126/lowHD/releases/tag/v2026.12.31) · [Cleanup instructions](https://github.com/celloboy126/lowHD/blob/main/CLEANUP.md) · [Multigate 0.19.0](https://github.com/celloboy126/D2R-Multigate-Launcher/releases/tag/v0.19.0)

Install one package per client. Extract the folder named after the mod under D2R's mods folder and launch with `-mod lowHDpartial -txt`, substituting the exact package name. A correct example ends in `mods/lowHDpartial/lowHDpartial.mpq/modinfo.json`. Close the game and move an old customized installation aside before extracting. Mixing old overrides with new ones can restore removed effects or break the map. Check the release checksums before personal edits.

### Graphics and readability

Main and partial reduce particle detail, especially flames and repeated effects, and use lighter town assets. Main removes more scene detail. Partial keeps more collision boundaries visible and addresses dark surfaces, overly bright rock and ice, and the Act I campfire. Character model substitutions that could hide heads or bodies at a different graphics setting were rolled back. Check character selection and shapeshifts on your own settings. The lighter town map assets also reach min and filler. Filler retains intentional effect omissions.

Main, partial and QoL use a single player-information panel with a pastel purple middle line for party members. Hostile and unpartied colors remain distinct. Main and partial use the newer entrance markers. QoL omits the added world-space entrance chevrons and auras. If a symbol is unclear, check the area name or actual entrance before following it. No fixed FPS or RAM savings are promised.

## Choosing a mod and using the automap

| Package | Best fit | Navigation in this release |
| --- | --- | --- |
| lowHDmain | Active play with substantial scene and effect reductions | Map overlay, symbols and in-world entrance cues |
| lowHDpartial | Active play with more terrain, walls and objects retained | Map overlay, symbols and in-world entrance cues |
| QoL | A mostly original HD presentation with targeted interface changes | Map overlay and symbols, without the added in-world chevrons and auras |
| lowHDfiller | A secondary client that needs little visual detail | No new navigation overlay |
| lowHDmin | A minimal client where visual information is a low priority | No new navigation overlay |

**For a filler using any of the five mods, turn off automatic automap opening on game entry in D2R's in-game settings.** Leave the map closed when the client is just occupying a slot. That avoids drawing the map and its visible layers on every frame. Background effects and other game work can still run. A support character that needs to navigate should use the normal centered map at readable brightness. Multigate may open it during travel.

**Online use carries risk.** Main, partial and QoL can reveal information outside the ordinary display. Treat those builds as uncharted territory for online play. The author considers min and filler lower risk based on experience with graphics reductions. Past experience cannot establish what Blizzard will permit. No version, file rename or launcher setting guarantees account safety. Use the unmodified game if you need to avoid mod-related risk.

[How to remove navigation or stop static areas filling in on entry](https://github.com/celloboy126/lowHD/blob/main/CLEANUP.md) · [Download all five packages](https://github.com/celloboy126/lowHD/releases/tag/v2026.12.31)

## How navigation works

**The navigation mod does not read D2R process memory.** It runs without Multigate. It ships as replacement game data and compiled graphics shaders loaded by D2R. There is no companion scanner opening the game process, reading character structures, following pointers or querying a server for the map. Like every shader, these programs read data in graphics resources supplied by the game. That distinction matters because the renderer can contain useful information that the ordinary interface never shows.

### Three different things you see on the map

1. **Preset geometry.** D2R builds levels from authored map pieces. The two copies of `global/excel/lvlprest.txt` in these mods enable the `AutoMap` field on additional presets. When D2R instantiates one of these pieces, it can put its geometry on the automap immediately. A fixed level can consequently look explored on arrival. In a generated level, the effect depends on which pieces the game has instantiated. The town tile artwork and the automap drawing rules are separate from this flag.
2. **Directions and destination symbols.** The modified light-processing passes use scene information supplied to the GPU. They recognize the camera and landing area, test candidate map layouts against observations, and use level-specific rules for rooms, connections, entrances and exits. For supported layouts, the shader code can infer a procedural map seed from the scene and reproduce relevant room-generation decisions. It can then predict a target before that target is visible. Known static targets use stored layout information. Observed waypoint locations and transitions between areas can refine the result. A direction line points toward a target. It does not guarantee a walkable path through the intervening terrain.
3. **Monsters, bosses and combat cues.** The monster, skill, stat, state and missile tables work together. Extra marker effects encode recognizable signals in the scene's light data. The shader looks for those signals and groups them by position. The resulting overlay uses dots and symbols for enemies, bosses, affixes and immunity information. The boss glyph replaces the old letter label. These indicators depend on the game supplying the corresponding scene data. An empty patch of map is no guarantee that it is safe.

### How the picture reaches the screen

The compute overrides `cs_light_bin_c.bin` and `cs_light_grid_c.bin` participate in the game's tiled lighting pipeline. The navigation work is folded into this pipeline. It writes compact records into space in the graphics buffers and retains limited history so a result can survive between frames. The lighting and attenuation stages carry the signals forward. The UI vertex and pixel shaders handle placement and drawing, translating map-relative positions into the current view and rendering the lines, markers and symbols. The five shader overrides must match the marker tables. Mixing versions can leave misleading symbols or missing effects.

For example, a fixed area can already have walls drawn because of its preset flags while a predicted exit is still being resolved. Conversely, the overlay can point through a blank part of a generated map. A monster dot is a separate observation again. Closing the automap hides its display. It does not undo preset discovery or unload the shaders. Removing only the preset overrides leaves the directional and monster systems installed.

**Limits.** An ambiguous landing, difficulty, changed game build, nonstandard layout, map scale or another mod replacing the same resources can produce a wrong direction or missing marker. Expect a short settling period after transitions. Verify the actual entrance before committing to it. Navigation here is the mod's display feature. Multigate's support travel is a separate feature that observes rendered window images, checks landmarks, and sends movement and interaction inputs.

Navigation was inspired by **gjy991229 on GitHub**. Other inspirations include Balance/taste12 and the contributors credited in each mod's modinfo file.

## Earlier releases and reference

## December 17 update

Refreshed all five mod packages, with recognition fixes and lower rendering overhead in main, partial and QoL.

## December 9 update

Multigate 0.18.17 fixes cold follower joins with empty game-name/password fields, improves background BO waypoint travel and help-panel join retries, and sends mass waypoint travel once. It also improves capture sharing and automatic tomb recognition and removes the experimental far-tele hotkey.

The mod release includes [d2r_downscale.py](https://github.com/celloboy126/lowHD/blob/main/d2r_downscale.py), a texture-downscaling utility with additional experimental functions. Review notes are included directly in the file; those notes do not change its behavior. Keep backups and review the options before processing a mod. The lightweight MPQ Converter remains included; lowHDpartial has demonstrated improved performance in true MPQ form in the author's testing.


Diablo II: Resurrected mods by **celloboy126** on jsp, Nexus Mods and Traderie.

**[한국어 설치 및 문제 해결 안내](README.ko.md)**


## December 6 update

Fresh lowHD/QoL packages are bundled with Multigate 0.18.0. This update improves visual recognition, make/join reliability, navigation configuration, and lowHDpartial town surfaces and character-selection scenery. QoL restores the original in-game panels while retaining its quick make/join lobby, and omits redundant stock assets when layered over extracted data.

Scouting builds on recent groundbreaking work by Balance/taste12 on Inven on the Summoner arrow. Thanks to their work and the wider modding community.

- **MPQ tool:** the release includes the lightweight D2R MPQ Converter for packing/unpacking mod folders. **lowHDpartial has demonstrated improved performance in true MPQ form** in the author's testing; results depend on hardware and setup. Close D2R before converting/swapping a mod and retain a backup.
- **Support travel** uses ordinary waypoint clicks by default. The experimental Loot Filter travel shortcut is currently broken.
- Restart D2R after replacing mods. Keep partial on the lowest graphics settings. Preserve existing mod overrides when copying extracted assets.


## Download the mods

**Last updated: December 31, 2026.** Open the **[latest mod release](https://github.com/celloboy126/lowHD/releases/latest)** and download a ZIP under **Assets**, or use these direct links:

| Download | Purpose | Updated |
| --- | --- | --- |
| [lowHDmain.zip](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDmain.zip) | Main performance variant | December 31, 2026 |
| [lowHDfiller.zip](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDfiller.zip) | Filler accounts | December 31, 2026 |
| [lowHDmin.zip](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDmin.zip) | Minimal visuals | December 31, 2026 |
| [lowHDpartial.zip](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDpartial.zip) | More retained game visuals | December 31, 2026 |
| [QoL.zip](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/QoL.zip) | Original graphics with QoL improvements | December 31, 2026 |

Use these ZIP assets, **not GitHub's automatic source-code archives**. The [0.19.0 launcher](https://github.com/celloboy126/D2R-Multigate-Launcher/releases/latest) bundles the same verified mod contents and offers installation tools.

## November 12 refresh

lowHDpartial ships nine empty cinematic video files and seven empty companion audio files. The optional extracted-data copy preserves these files, avoiding approximately 2.15 GiB of duplicate media. The lowHD shaders and in-game audio assets are unchanged by this edit. Use the lowest graphics preset with lowHDpartial. The bundle also includes current main and partial Catacombs waypoint files and the min menu/layout fixes.

## Visual badges and this refresh

All five variants include HUD/panel recognition markers and paired rectangular player-count markers. Main, partial and QoL also include the current seed badges; filler and min intentionally omit them. Restart D2R after updating to reload cached layouts and textures.

Main includes conservative 128×128 native-mip hair-control textures. Filler now uses the same HUD transparency as main, exposing the existing count markers. The launcher still performs screen-based recognition without game-memory access or injection.

## What is included

lowHD reduces visual content to lower resource use, particularly for multiple D2R accounts. Main, filler, min and the new partial package include the author-supplied shader `.bin` files; QoL includes only the targeted shaders needed for its added visuals. These are the current shader-inclusive packages, not older NOSHADERS archives.

QoL preserves normal audio and cinematics and the original HD graphics apart from its targeted visual improvements: a gentler Thunderstorm effect without the full-screen flash, increased unique-monster saturation, and targeted visual recognition support. It includes player metadata, fast exit to lobby, make/join controls, automatic lobby game-name focus and full arrow-key game-menu navigation. The fresh mods also accept **Enter** to open the lobby from online character selection.

## Installation

1. Download a variant from the links above.
2. Extract it into D2R's `mods` folder. For example: `mods/lowHDmain/lowHDmain.mpq/modinfo.json`.
3. Launch with `-mod lowHDmain`, replacing the name for another variant.

Optional: append **`-ns`** to prevent sound from loading, particularly for filler/min accounts. Main and partial also support **`-txt`** for reduced missile particles.

Preserve custom edits: move or rename an existing mod folder before manually extracting an update. In the launcher, disable automatic bundled-mod replacement if you maintain your own changes. Its normal fresh-install action refuses a conflicting name; its explicitly permitted update action can replace the installed bundled mods after games close.

Optional low-graphics presets are in each lowHD package's `optimal_settings` folder. The launcher can apply low or standard graphics/save-path settings and import movement keybindings; existing saved graphics/key files are preserved by the creation-only import. See the [original Nexus instructions](https://www.nexusmods.com/diablo2resurrected/mods/1054?tab=description) for manual setup and screenshots. After a game patch, download the author's compatible package; changing `data/global/dataversionbuild.txt` alone does not establish compatibility.

## Verification and download counts

Each release includes **catalog.json** and **SHA256SUMS.txt**. Archive paths satisfy the launcher's strict installer, and every file is verified against the reviewed mod folders. The standalone ZIPs are byte-for-byte identical to the packages embedded in launcher 0.18.0.

GitHub records each release asset's `download_count` in the [public release API](https://api.github.com/repos/celloboy126/lowHD/releases?per_page=100). These are download requests, not unique people or installations. Repeated downloads count again; installing an already bundled mod does not download another GitHub asset. No country tracking or launcher telemetry is added for these counts.

## Credits and contact

Original credits inside the packages are retained. Inspired by Gimli's TinyMod, [miniS](https://www.caimogu.cc/post/2345582.html) by [老司机阿猫](https://www.caimogu.cc/user/560236.html) on Caimogu, and numerous modders on Inven. By celloboy126, with Codex.

[Launcher and documentation](https://github.com/celloboy126/D2R-Multigate-Launcher) · [Discord: celloboy126](https://discord.com/users/754143383978508379)

## Optional extracted assets for partial

The 0.17.0 launcher can copy missing extracted assets into **lowHDpartial only**. Install partial, extract game data using the launcher, then use **Copy extracted data into lowHDpartial** under lowHD / QoL mods. Existing files, zero-byte overrides and the partial build marker are preserved. Keep using `-mod lowHDpartial`. Expect substantial additional disk space; the confirmation shows the actual amount. Mod updates replace the expanded folder, so refresh extracted data and repeat the copy afterward.

[Lightweight MPQ converter/editor](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/D2RMPQConverter.zip) · [Custom mod make/join guide](https://github.com/celloboy126/D2R-Multigate-Launcher/blob/HEAD/docs/CUSTOM-MOD-MAKE-JOIN.md)
