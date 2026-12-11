# Minecraft 3D (v0.3.4)

##   The NuMC 1.10 mod is NOT supported.
For use with the NuMC 1.10 mod, use this version instead: [Minecraft3D NuMC](https://github.com/DutchxRuben/Minecraft3D/releases)

> 🎬 **Watch it in action:** [Claude Reverse Engineered Two 3DS Games to Add Real 3D](https://youtu.be/o5iRKvXZEcY) (YouTube)

A Luma3DS 3GX plugin that adds real stereoscopic 3D to **Minecraft: New Nintendo 3DS
Edition** (USA and Europe) on the New Nintendo 3DS / New 3DS XL / New 2DS XL. The game never
shipped with working 3D on the update most people have; this plugin renders both eyes
with real per-pixel depth.

> **A MattVidPro project.** Made for the [MattVidPro YouTube channel](https://www.youtube.com/@MattVidPro): Claude AI built it, and Matt directed and tested it on a real New 3DS XL.

**In plain words:** Minecraft on the New 3DS never got 3D that works on the latest update. This mod turns it on, with comfort settings that keep it easy on the eyes. If your New 3DS already runs custom firmware (Luma3DS), installing it means copying one file to your SD card. Follow the Quick install steps below for your region.

## Features

- **Comfort 3D**: both eyes are drawn in the same frame with real per-pixel depth
  (30 fps lock by default), so the picture does not shimmer between eyes.
- **Depth presets**: Deep (default), Immersive (things can come out of the screen
  more), plus Normal, Gentle, Window and a Zero test preset.
- **Held frames instead of a flat fallback**: if a frame cannot be drawn in 3D, the
  last good stereo pair is repeated for a moment instead of flashing a flat 2D frame.
- **Experimental auto-flatten** (off by default): can drop to a flat plane when the
  game is running slowly.
- **Render distance control** with an option to automatically lower the distance while
  3D is on, plus leaf and far-fog options.
- **HUD size** (Normal / Small / Smaller). Small and Smaller also shrink menus
  (pause, inventory, chests), because the plugin cannot yet tell them from the HUD.
- **A/B swap** option (off by default).
- **C-stick preserved**: the game's own C-stick input keeps working.
- **Logging** to the SD card (`mc3d_log.txt`), with rotation, plus an optional
  on-screen stats display and CSV profile.

## Requirements

- New Nintendo 3DS / New 3DS XL / New 2DS XL with Luma3DS (plugin loader built in).
  The Old 3DS is not supported.
- **Minecraft: New Nintendo 3DS Edition** with the final update (game 1.9.19):
  **USA** (title ID `00040000001B8700`, update v9.12.0) or **Europe/Australia**
  (title ID `000400000017CA00`, update v9.11.0). Other regions and versions are not supported;
  the plugin verifies the game's code and stays idle on anything it does not know.

## Quick install

1. Download `Minecraft3D.3gx` from the [v0.3.4 prerelease](https://github.com/mattvideoproductions/Minecraft3D/releases/tag/v0.3.4).
   The same file covers both regions. Europe/Australia hardware testing is pending.
2. Copy it to `SD:/luma/plugins/<title ID>/Minecraft3D.3gx`, where
   `<title ID>` is `00040000001B8700` (USA) or `000400000017CA00` (Europe/Australia).
3. In the Rosalina menu (L + D-pad Down + SELECT), set "Plugin loader" to Enabled.
4. Launch Minecraft, push the 3D slider up, and press **SELECT** for the plugin menu.

Full instructions, the config file and building from source: see [INSTALL.md](INSTALL.md).
The [v0.3.3 test checklist](releases/v0.3.3/HOW_TO_TEST.md) covers the existing 3D features.

## Known issues

- Closing the plugin menu with SELECT can open the game's pause menu.
- Long lines in the plugin menu are clipped in the right eye.
- A render distance above 4 is refused: the game fills the memory it needs as soon as a
  world loads, so there is no safe room. The menu says what is really in use.
- HUD size Small / Smaller is experimental and also shrinks the pause menu, inventory and chests.

## Legal

This repository contains no game files; you need your own legally owned copy of
Minecraft: New Nintendo 3DS Edition. Minecraft 3D is a fan mod, not affiliated with
Mojang, Microsoft, Other Ocean Interactive or Nintendo. Minecraft is a trademark of
its respective owners.

The plugin's own code is MIT licensed (see [LICENSE](LICENSE)). The built `.3gx`
links CTRPluginFramework and libctru, which carry their own licenses.

## Credits

Developed by Claude (Anthropic's AI) as an AI-driven reverse-engineering project, with
Matt ([MattVidPro](https://www.youtube.com/@MattVidPro)) as project lead and hardware tester on a New 3DS XL.

Built with:

- [CTRPluginFramework](https://gitlab.com/thepixellizeross/ctrpluginframework) and 3gxtool (see upstream for license terms)
- [libctru](https://github.com/devkitPro/libctru) (zlib license)
- [devkitPro](https://devkitpro.org/) (devkitARM toolchain; licenses per component)
- [Luma3DS](https://github.com/LumaTeam/Luma3DS) plugin loader (see upstream for license terms)

Public community projects were read as background research only. No code from them is
included, but they helped orient the reverse engineering:

- [STBrian/LunaCore](https://github.com/STBrian/LunaCore) (MIT)
- [s4ammy/3DSMinecraft](https://github.com/s4ammy/3DSMinecraft) (MIT)
- [kejran/ctraft](https://github.com/kejran/ctraft) (MIT)
- [ENDERMANYK/Minecraft-3ds-shader](https://github.com/ENDERMANYK/Minecraft-3ds-shader) (MIT)

Not affiliated with Mojang, Microsoft, Other Ocean Interactive or Nintendo. No game
files are included; you need your own copy.
