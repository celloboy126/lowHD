# lowHD + D2R QoL

**A huge thank-you to Balance/taste12 on Inven.** His revolutionary work and creative genius made this possible. We all use AI to modify shader binaries, test ideas, and fine-tune how things work. The original idea had to come from a human, and that spark came from Balance.

## December 31, 2026 · lowHD and QoL

[Get the five ZIPs](https://github.com/celloboy126/lowHD/releases/tag/v2026.12.31) · [Cleanup instructions](https://github.com/celloboy126/lowHD/blob/main/CLEANUP.md) · [Multigate](https://github.com/celloboy126/D2R-Multigate-Launcher)

Extract the folder named after the mod under D2R's mods folder and launch with `-mod lowHDpartial -txt`, substituting the exact package name. A correct example ends in `mods/lowHDpartial/lowHDpartial.mpq/modinfo.json`. Close the game and move an old customized installation aside before extracting. Mixing old overrides with new ones can restore removed effects or break the map. Check the release checksums before personal edits.

### Graphics and readability

Main and partial reduce particle detail, especially flames and repeated effects, and use lighter town assets. Main removes more scene detail. Partial keeps more collision boundaries visible and addresses dark surfaces, overly bright rock and ice, and the Act I campfire. Character model substitutions that could hide heads or bodies at a different graphics setting were rolled back. Check character selection and shapeshifts on your own settings. The lighter town map assets also reach min and filler. Filler retains intentional effect omissions.

Main, partial and QoL use a single player-information panel with a pastel purple middle line for party members. Hostile and unpartied colors remain distinct. Main and partial use the newer entrance markers. QoL omits the added world-space entrance chevrons and auras. If a symbol is unclear, check the area name or actual entrance before following it. No fixed FPS or RAM savings are promised.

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

Use these ZIP assets, **not GitHub's automatic source-code archives**. The [Multigate launcher](https://github.com/celloboy126/D2R-Multigate-Launcher) bundles the same verified mod contents and offers installation tools.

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
