# Tested Games

Games confirmed working with reshade-dlss5-linux. Each one lists the route it takes:

- **Native**: a D3D12 game with its own DLSS. Only this add-on is needed.
- **Standalone**: a D3D12 or D3D11 game without DLSS. This add-on plus iMMERSE Launchpad and
  ReShade's depth; no bridge. See the README's *Games without DLSS 5 support* section.
- **Bridge (substitute)**: a game without DLSS, through [dlss5-bridge](https://github.com/NIGos/dlss5-bridge)
  with `synth=1`, motion vectors from iMMERSE Launchpad (`ofa_grid=0`) and ReShade's depth. See the
  README's *Games without DLSS 5 support* section.

| Game | API | Route | Version | Tested on |
|---|---|---|---|---|
| High on Life | D3D12 | Native | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Dark Souls Remastered | D3D11 | Bridge (substitute) | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Devil May Cry HD Collection | D3D11 | Bridge (substitute) | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Dead Island 2 | D3D12 | Standalone | v0.4.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Scrap Mechanic | D3D11 | Standalone | v0.5.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |

## Notes per game

### High on Life

- Install beside the game executable in `Oregon/Binaries/Win64/`, with ReShade as `dxgi.dll`.
- Turn DLSS on in the game's settings.
- *Encoding → Auto* resolves to Linear BT.709.

### Dark Souls Remastered

- ReShade as `d3d11.dll`, with dlss5-bridge 1.4.12 (`synth=1`, `ofa_grid=0`, `unwrap=0`).
- Needs an `nvngx_dlss.dll` (3.1.13 or newer) copied in from another game.
- *Encoding → Auto* resolves to sRGB.

### Devil May Cry HD Collection

- Same setup as Dark Souls Remastered. One install covers DMC 1, 2 and 3, which share a folder.
- ReShade's **Performance Mode** and **Skip Loading Disabled Effects** must be off, or the bridge
  reports no depth buffer.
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

## Tips

- **D3D12 game without DLSS?** Use standalone mode; the bridge's substitute session outputs a
  black frame on a D3D12 game's own device under Proton.
- **Depth in only part of the screen?** The game renders below output resolution; see the depth
  scale settings in the README.
