<img width="5120" height="1440" alt="202612~2" src="https://github.com/user-attachments/assets/7051da36-ae4d-48df-9a0b-515610921270" />

# cod2wide

**Ultrawide and super-ultrawide fix for Call of Duty 2 (single player).**
Correct aspect ratio, centered HUD, wider FOV and far less pop-in at 21:9, 32:9 and other wide resolutions.

`cod2wide` is a small `d3d9.dll` proxy. It patches the game **in memory** while it runs and changes no game files.


## Screenshots

5120x1440 (32:9), vanilla on the left, cod2wide on the right.

<table> <tr> <th>Before (vanilla)</th> <th>After (cod2wide)</th> </tr> <tr> <td width="50%"><img width="100%" alt="Before 1" src="https://github.com/user-attachments/assets/c611f545-5917-4ce5-a60a-e3ac728ecb38" /></td> <td width="50%"><img width="100%" alt="After 1" src="https://github.com/user-attachments/assets/f0ca1f88-5474-4b18-9946-026a9e709846" /></td> </tr> <tr> <td width="50%"><img width="100%" alt="Before 2" src="https://github.com/user-attachments/assets/52828701-87e9-41c3-8b48-2f08400f4edb" /></td> <td width="50%"><img width="100%" alt="After 2" src="https://github.com/user-attachments/assets/91c2f7a3-0a3d-453c-b920-3e95681526f3" /></td> </tr> <tr> <td width="50%"><img width="100%" alt="Before 3" src="https://github.com/user-attachments/assets/5d08b27b-7605-49df-8d0b-367f79444d00" /></td> <td width="50%"><img width="100%" alt="After 3" src="https://github.com/user-attachments/assets/be218bba-54d6-4ee7-852e-4f21dd302886" /></td> </tr> <tr> <td width="50%"><img width="100%" alt="Before 4" src="https://github.com/user-attachments/assets/934c8547-365f-4c99-b1f3-e867ffe50f50" /></td> <td width="50%"><img width="100%" alt="After 4" src="https://github.com/user-attachments/assets/d9afad75-05de-4d6f-bca1-43c5ab2390cb" /></td> </tr> </table>


---

## Features

| Problem in vanilla CoD2 | What cod2wide does |
|---|---|
| "Auto" aspect ratio stops at 16:9, so the picture is stretched at 21:9/32:9 | Uses the real `width / height` of your resolution |
| HUD sits in the far corners of the screen | Keeps the HUD in a centered area (16:9 by default, configurable) |
| FOV stuck at 80 | Configurable FOV (90 by default), re-applied after level loads and checkpoints |
| Heavy pop-in at wide FOVs, objects "load in" when aiming down sights | Corrects the LOD scaling and unlocks the LOD settings |
| Far-away scenery (trees, rocks, buildings) vanishes or pops in | Optional: turns off distance culling for static models |

## Download & install

1. Download the latest release ZIP from [Releases](https://github.com/0xtRx/cod2wide/releases).
2. Copy `d3d9.dll` and `cod2wide.ini` into your Call of Duty 2 folder (the folder with `CoD2SP_s.exe`).
   Steam: right-click the game -> *Manage* -> *Browse local files*.
3. In the game, set *Options -> Graphics -> Aspect Ratio* to **Auto** (console: `r_aspectRatio auto`).

**Uninstall:** delete `d3d9.dll` and `cod2wide.ini`.

## Configuration (`cod2wide.ini`)

```ini
[display]
aspect_fix=1          ; real aspect ratio from your resolution
hud_aspect=16:9       ; HUD area: 16:9, 21:9, ... or 0 for full screen width
hud_safe_area=1.0     ; part of that area the HUD may use (0.9 = extra margin)

[lod]
static_model_cull=0   ; 0 = far scenery never disappears, 1 = game default

[values]
cg_fov=90             ; field of view (game default 80, max 160)
r_lodScale=0.2        ; lower = high-detail models further out, 0 = always max
r_lodBias=-1000       ; 0 .. -1000, more negative = more detail
r_highLodDist=10000   ; -1 = model default

[debug]
log=0                 ; 1 = write cod2wide.log for troubleshooting
```

The LOD settings can also be changed live in the console (`~`).
Suggested `r_lodScale`: about **0.2** for 32:9 and **0.35** for 21:9.

## Compatibility

- **Single player only.** 
- **Tested with:** the Steam version at 5120x1440.
- **Other versions:** every code patch checks the original bytes first. If they don't match, that patch turns itself off and the game runs normally. FOV and LOD settings still work, because they are found by name.
- **Antivirus:** the DLL is unsigned, so Windows Defender or other may flag it.

## How it works

Call of Duty 2 (2005, IW engine 2.0) splits the game into the exe (game logic, packed) and a renderer DLL, `gfx_d3d_x86_s.dll`. The renderer loads `d3d9.dll` from the game folder first, so a proxy DLL there runs after the exe has unpacked itself.

**Aspect ratio:** `R_SetVidAspect` (gfx `+0x11670`) switches on `r_aspectRatio`. The "auto" case only picks 4:3, 16:10 or 16:9, so 32:9 becomes 16:9. cod2wide replaces that case (20 bytes) with `aspect = width / height`. It patches inside the `Direct3DCreate9` hook, because the renderer calls `Direct3DCreate9` before it computes the aspect ratio. It re-applies the patch whenever `vid_restart` reloads the renderer.

**HUD:** `ScrPlace_SetupViewport` (exe `0x440B70`) places left- and right-aligned HUD elements at the edges of a centered safe area of `safeH * width`. The HUD calls it with a hardcoded `1.0f` at three places; cod2wide writes `hud_aspect / screen_aspect` there (0.5 for 16:9 on 32:9).

**LOD and pop-in:** the renderer multiplies `r_lodScale` and `r_lodBias` by `tan(fovX/2) / tan(40 degrees)`. The game was tuned for an 80-degree horizontal FOV at 4:3; at 32:9 with FOV 90 the horizontal FOV is about 139 degrees, which makes the factor about 3.2. cod2wide removes the cheat protection from the LOD dvars and lowers the minimum of `r_lodScale` so this can be compensated.

**Distance culling:** static models are hidden when `distance * lodScale + lodBias > cullDist`. cod2wide turns the two conditional jumps (gfx `+0x9525`, `+0x9616`) into "always visible".

**dvars:** the engine's `dvar_t` (0x24 bytes: name, flags, type, value, latched, reset, min, max, ...) is located by name in memory. Cheat flag `0x80` is cleared, and values or limits from the ini are applied and re-applied if the game resets them.

## License

Free to use and share. This project contains no game code or game files.
Call of Duty is a trademark of Activision; this project is not affiliated with or endorsed by Activision.

<a href="https://www.buymeacoffee.com/0xtRx" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>
