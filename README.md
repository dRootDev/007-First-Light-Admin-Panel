# Admin Panel for 007 First Light

![Admin Panel for 007 First Light](https://i.ibb.co/RpxYQ4S1/4568.png)

A clean admin menu for **007 First Light**, for mouse and controller. Singleplayer only.

Cheats, ESP, a companion who fights for you, outfits, weapons and teleporting, all from one in-game panel.

**Version:** 1.4.1 | **Tested on:** game version 1.4.1.0 (Steam) | **No game files changed**

## Download

### [Download Admin Panel v1.4.0](https://github.com/dRootDev/007-First-Light-Admin-Panel/releases/tag/v1.4.0)

Open the link and download the mod `.zip` under **Assets**.

> The "Source code" files under Assets are made by GitHub and do not contain the mod. This repository only has the finished mod files, not the source code.

### Why is it on GitHub?

This mod was first released on [Nexus Mods](https://www.nexusmods.com/007firstlight/mods/250). New versions are now on GitHub. This is because the automatic virus scan on Nexus put v1.4.0 in quarantine. It is a false positive: none of the files contain a virus. The Nexus page still has the older v1.2.0.

## Installation

1. Close the game.
2. Open your game folder: `Steam\steamapps\common\007 First Light\Retail`
3. Copy `version.dll` and the `scripts` folder from the zip into it. `version.dll` goes next to `007FirstLight.exe`.
4. Start the game from Steam. The menu loads by itself a few seconds after the game window opens.
5. Open the menu:

| Device | Buttons |
|---|---|
| Keyboard | **F1** |
| PlayStation controller | **R1 + D-pad down** |
| Xbox controller | **RB + D-pad down** |

You can change these on the **Settings** page.

**Updating:** copy the new files over the old ones. You can delete `ModelChanger.txt`, `EntityHashes.txt` and `WeaponHashes.txt` in `Retail\scripts`. They are not used any more.

## Features

### Player
- **Cheats:** Infinite Health, Infinite Instinct, Infinite Gadgets, Infinite Ammo, Stealth Mode, One Hit Kill, Force License to Kill, No Recoil and No Reload
- **Save cheats:** the cheats you had on are on again next time (can be turned off)
- **Live bars** for health, instinct, battery and chemical

### ESP
- Boxes, bones, nameplates and lines to every NPC
- Labels for enemies, civilians and your companion, each with its own color
- Distance, health bar and a range slider

### Gameplay tools
- **Model Changer:** change your look or the look of a nearby NPC. About 400 characters
- **NPC Spawner:** spawn almost 400 characters, up to 10 at once, and remove them again
- **Companion:** spawn a character with a gun who follows you and fights for you
- **Weapon Giver:** 52 guns
- Lists with pictures, groups, search and favourites

### World
- **Game speed** from 0.1x to 2.0x
- **Teleport** forward, to mission waypoints or to your own saved spots

### More
- Hotkeys for the cheats, and a small HUD
- 6 menu colors or your own, and an interface size slider
- Debug page with a live log

## Good to know

- Not every character and weapon is tested one by one.
- Civilians can't be shot, also with Force License to Kill on.
- You can have one companion at a time. He is gone after you load a checkpoint or a new level.
- The four Deluxe Edition outfits stay locked unless you own the Deluxe Edition DLC.
- Other game versions and frame generation (FSR / DLSS) are not tested.
- **Make a save before big changes.** Changing NPCs, spawning characters or giving weapons can confuse missions.

## Antivirus warning

Windows Defender or another antivirus can mark `adminpanel.dll` as a threat and delete it. The menu changes the game's memory while you play. Some harmful programs do that too, so antivirus programs can react to it.

If the file was removed and you want to use the mod:

1. Open **Windows Security > Virus & threat protection > Protection history**.
2. Find the entry for `adminpanel.dll` and choose **Actions > Restore**.

Only download the mod from this page or from its [Nexus Mods page](https://www.nexusmods.com/007firstlight/mods/250).

## Troubleshooting

**The menu does not show up**
1. Wait a few seconds after the game window opens, then press **F1**.
2. Check that `version.dll` is next to `007FirstLight.exe` in `Retail`.
3. Check that `adminpanel.dll` is in `Retail\scripts`. If it is gone, see the antivirus part above.
4. Open `Retail\scripts\loader.log`. It says if the menu files were found.

**A feature does not work**
- Check your game version on **Settings > About**. A game update can break features.

**The game crashes**
- Remove `version.dll` and start the game again. If it still crashes, the menu is likely not the cause.

**Your settings act strange**
- Close the game and delete `Retail\scripts\config.ini`.

## Uninstall

Close the game. Delete `version.dll` from `Retail`, and these from `Retail\scripts`: `adminpanel.dll`, `config.ini`, the `.txt` files, the `pictures` folder, and all `.log` and `.dmp` files.

## Credits

- [Dear ImGui](https://github.com/ocornut/imgui) by Omar Cornut (MIT)
- [MinHook](https://github.com/TsudaKageyu/minhook) by Tsuda Kageyu (BSD 2-Clause)
- Inter font by Rasmus Andersson, and Font Awesome 6 Free icons (SIL OFL 1.1)
