# Optional cleanup for lowHDmain, lowHDpartial and QoL

These steps apply to the **December 31, 2026** loose-folder packages. Close every D2R client first. Back up the complete mod folder outside the game directory. For a packed MPQ, make the changes in a fresh loose extraction before packing it again. Use one method per copy. Restore your originals before switching methods or updating. A new extraction reinstates the defaults.

## 1. Keep the map closed when joining

For any filler, including min and filler, switch off opening the automap automatically on entry in the game's settings. If the setting offers a choice, choose the closed state. Check by entering another game. This reduces visible map drawing. Opening the map later can still show prefilled tiles.

## 2. Stop preset discovery only

To keep symbols and directions but stop the extra preset reveal, begin in `mods/<name>/<name>.mpq/data`. Enable file extensions in Explorer. Rename **both** files below, adding z before the extension. If either destination already exists, stop and check your backup.

| Original | Disabled |
| --- | --- |
| `global/excel/lvlprest.txt` | `global/excel/lvlprestz.txt` |
| `global/excel/base/lvlprest.txt` | `global/excel/base/lvlprestz.txt` |

This removes the mod's extra AutoMap flags, including those for fixed areas. D2R still draws anything it normally reveals. Leave automap.txt and the town sprites alone. Restart with the same mod arguments and test a fresh game in an unvisited area. Previously discovered tiles can remain in a saved map. Do not delete saves. Reverse both renames to restore. Skip this step if using either full removal method below.

## 3. Disable the whole overlay

This includes step 2 and removes directional lines, extra wall information, monster and boss markers and related affix or immunity cues. Separate world-space entrance effects, party metadata, color changes and graphics reductions can remain. This does not turn the mod into vanilla or guarantee online safety.

### Manual method

Start from the unmodified release. Under the same data folder rename **all 19 files** together. Keep extensions visible. Never overwrite a pre-existing z file. A partial mix can make shaders and tables disagree. The manual method also restores normal missile lighting in main and partial, which can increase rendering work. To undo, close D2R and reverse all 19 renames.

| Original | Disabled |
| --- | --- |
| `hd/shaders/cs_light_bin_c.bin` | `cs_light_bin_cz.bin` |
| `hd/shaders/cs_light_grid_c.bin` | `cs_light_grid_cz.bin` |
| `hd/shaders/ps_global_attenuation_p.bin` | `ps_global_attenuation_pz.bin` |
| `hd/shaders/ps_ui_p.bin` | `ps_ui_pz.bin` |
| `hd/shaders/vs_ui_v.bin` | `vs_ui_vz.bin` |
| `global/excel/itemstatcost.txt` | `itemstatcostz.txt` |
| `global/excel/lvlprest.txt` | `lvlprestz.txt` |
| `global/excel/missiles.txt` | `missilesz.txt` |
| `global/excel/monstats.txt` | `monstatsz.txt` |
| `global/excel/monstats2.txt` | `monstats2z.txt` |
| `global/excel/skills.txt` | `skillsz.txt` |
| `global/excel/states.txt` | `statesz.txt` |
| `global/excel/base/itemstatcost.txt` | `itemstatcostz.txt` |
| `global/excel/base/lvlprest.txt` | `lvlprestz.txt` |
| `global/excel/base/missiles.txt` | `missilesz.txt` |
| `global/excel/base/monstats.txt` | `monstatsz.txt` |
| `global/excel/base/monstats2.txt` | `monstats2z.txt` |
| `global/excel/base/skills.txt` | `skillsz.txt` |
| `global/excel/base/states.txt` | `statesz.txt` |

### Optional PowerShell method

[Navigation.ps1](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/Navigation.ps1) checks this release's file hashes and refuses mismatches. Inspect the script first. Run it from its download directory with D2R closed. Choose one command. Substitute lowHDmain or QoL for lowHDpartial as needed. Add `-ModsRoot "D:\Games\Diablo II Resurrected\mods"` if installed elsewhere. Use the manual method if local policy prevents scripts.

```powershell
.\Navigation.ps1 -Mod lowHDpartial -Mode Off
.\Navigation.ps1 -Mod lowHDpartial -Mode Restore
```

For main and partial, Off keeps the original reduced-light rows in a short replacement missiles.txt and strips the appended marker rows. Seeing that one active filename after Off is expected. Restore checks the generated contents before removing it. QoL uses the ordinary fallback. If any check fails, restore from your backup or extract a clean copy. Do not combine the script with manual renames.

## Check the result

Enter a new game and open the map yourself. In a static area compare terrain you have not visited. After full removal, check that overlay lines and monster symbols are gone. Native icons and the game's own discovery rules remain. To minimize online risk, play without modifications.
