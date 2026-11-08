# Tested Games

Games confirmed working with reshade-dlss5-linux. Each one lists the route it takes:

- **Native**: a D3D12 game with its own DLSS. Only this add-on is needed.
- **FSR3**: a D3D12 game using AMD FSR 3.1 or newer. Only this add-on is needed: depth and
  motion vectors come from the game's FSR call.
- **Standalone**: a D3D12, D3D11 or Vulkan game without DLSS. This add-on plus iMMERSE Launchpad and
  ReShade's depth; no bridge. See the README's *Games without DLSS 5 support* section.

| Game | API | Route | Version | Tested by | Tested on |
|---|---|---|---|---|---|
| High on Life | D3D12 | Native | v0.10.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Control | D3D12 | Native | v0.10.0 | [@Endebert](https://github.com/Endebert) | RTX 4090 · Proton |
| Elden Ring | D3D12 | not reported | v0.10.0 | [@Endebert](https://github.com/Endebert) | RTX 4090 · Proton |
| Dark Souls Remastered | D3D11 | Standalone | v0.5.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Devil May Cry HD Collection | D3D11 | Standalone | v0.5.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Dead Island 2 | D3D12 | Standalone | v0.4.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Scrap Mechanic | D3D11 | Standalone | v0.5.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Detroit: Become Human | Vulkan | Standalone | v0.10.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Windrose | D3D12 | Native DLSS / FSR3 | v0.11.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Civilization VII | D3D12 | FSR3 | v0.11.0 | [@Endebert](https://github.com/Endebert) | RTX 4090 · Proton |
| Schedule I | D3D11 | Standalone | v0.11.0 | [@RianGoossens](https://github.com/RianGoossens) | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |

## Notes per game

### High on Life

- Install beside the game executable in `Oregon/Binaries/Win64/`, with ReShade as `dxgi.dll`.
- Turn DLSS on in the game's settings.
- *Encoding → Auto* resolves to Linear BT.709.
- Both *Model resolution* settings work, and switching between them live. The game renders a
  1114x627 region inside a 1116x628 DLSS input (dynamic resolution); *Render* handles that.

### Control

- Reported by @Endebert (RTX 4090, Proton), both *Model resolution* settings. *Render* measured
  87 FPS against 74 FPS with *Full* at 2560x1440 (120 FPS with the pass off).
- The DLSS input texture isn't flagged for writing; *Render* writes it anyway under Proton and
  logs a warning, which is expected.


### Windrose

- Works with both upscalers: switching between DLSS and FSR3 in-game switches the source, each
  with its own motion vectors.
- Launch options: `PROTON_FORCE_NVAPI=1 WINEDLLOVERRIDES="dxgi=n,b" %command%`.

### Schedule I

- ReShade as `dxgi.dll`, launch options `PROTON_FORCE_NVAPI=1 WINEDLLOVERRIDES="dxgi=n,b" %command%`,
  plus iMMERSE Launchpad.
- In Generic Depth, select the screen-sized depth buffer manually: automatic selection can pick
  the 2048x2048 shadow map.
- Depth is not reversed; the default depth settings work.

### Dark Souls Remastered

- ReShade as `d3d11.dll`. No bridge and no `nvngx_dlss.dll`.
- *Encoding → Auto* resolves to sRGB.

### Devil May Cry HD Collection

- ReShade as `d3d11.dll`. One install covers DMC 1, 2 and 3, which share a folder.
- ReShade's **Performance Mode** and **Skip Loading Disabled Effects** must be off.
- In Generic Depth, select the 1920x1080 depth buffer (the game's render resolution).

### Dead Island 2

- No launch options needed; ReShade as `dxgi.dll` in `DeadIsland/Binaries/Win64/`, no bridge and
  no `nvngx_dlss.dll`. *Standalone → Auto* takes over about 10 s into gameplay.
- Unreal Engine uses reversed depth: set `RESHADE_DEPTH_INPUT_IS_REVERSED=1`.
- In Generic Depth, select the depth buffer with the **most vertices**. Two screen-sized buffers
  can show the same draw calls; the vertex count tells them apart. Never the 4096x4096 shadow map.
- FSR 2 works: set `RESHADE_DEPTH_INPUT_X_SCALE` and `RESHADE_DEPTH_INPUT_Y_SCALE` to 1 / the
  render scale (2 for Performance, 1.5 for Quality) and keep dynamic resolution off.
- *Encoding → Auto* resolves to sRGB.

### Scrap Mechanic

- ReShade as `d3d11.dll` in `Release/`, beside `ScrapMechanic.exe`. Keep the game's own
  `d3dcompiler_47.dll`.
- No bridge and no `nvngx_dlss.dll`.
- Pass Count 4 at 2560x1600 works on a 12 GB GPU.

### Detroit: Become Human

- ReShade as a Vulkan layer, set up as in the README's *Vulkan games under Proton*: a native
  `vulkan-1.dll` beside `DetroitBecomeHuman.exe`, launch options `WINEDLLOVERRIDES="vulkan-1=n" %command%`,
  and `ReShade64.json` registered under `HKLM\Software\Khronos\Vulkan\ImplicitLayers` in the
  prefix (app id 1222140).
- No bridge and no `nvngx_dlss.dll`.
- Set `RESHADE_DEPTH_INPUT_IS_REVERSED=1` and `RESHADE_DEPTH_INPUT_IS_UPSIDE_DOWN=1`.
- The game always draws at the desktop's resolution; its resolution setting only changes the
  scene's. Set **Model resolution → Render** (v0.9.0) and the model runs at the scene's
  resolution, so lowering the setting (e.g. to 2560x1440 on a 4K screen) is a real performance
  gain while the UI stays sharp. *Full* runs it on the whole 4K frame. Don't use
  gamescope to force a lower resolution: on KDE Wayland with NVIDIA it crashed the desktop.

## Tips

- **D3D12 game without DLSS?** Use standalone mode; the bridge's substitute session outputs a
  black frame on a D3D12 game's own device under Proton.
- **Depth in only part of the screen?** The game renders below output resolution; see the depth
  scale settings in the README.
