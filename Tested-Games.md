# Tested Games

Games confirmed working with reshade-dlss5-linux. Each one lists the route it takes:

- **Native**: a D3D12 game with its own DLSS. Only this add-on is needed.
- **Bridge (substitute)**: a game without DLSS, through [dlss5-bridge](https://github.com/NIGos/dlss5-bridge)
  with `synth=1`, motion vectors from iMMERSE Launchpad (`ofa_grid=0`) and ReShade's depth. See the
  README's *Games without DLSS 5 support* section.

| Game | API | Route | Version | Tested on |
|---|---|---|---|---|
| High on Life | D3D12 | Native | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Dark Souls Remastered | D3D11 | Bridge (substitute) | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Devil May Cry HD Collection | D3D11 | Bridge (substitute) | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |
| Dead Island 2 | D3D11 (forced with `-dx11`) | Bridge (substitute) | v0.3.0 | RTX 5070 Ti Laptop · CachyOS · proton-cachyos-slr |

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

- The game is D3D12 and has no DLSS. Under Proton the bridge's substitute DLSS outputs a black frame
  on a D3D12 game's own device, so force the game's D3D11 renderer with the launch option `-dx11`.
  The bridge then uses its separate D3D12 device, as in the other D3D11 games.
- ReShade can stay as `dxgi.dll`; it hooks D3D11 through DXGI.
- Turn **FSR 2 off** and keep the resolution scale at 100%. With an upscaler on, the game renders
  depth into only part of the depth buffer and the bridge's inputs no longer line up.
- Unreal Engine uses reversed depth: set `RESHADE_DEPTH_INPUT_IS_REVERSED=1`.
- In Generic Depth, select the screen-sized depth buffer, not the 4096x4096 shadow map.

## Tips

- **D3D12 game without DLSS?** Many Unreal Engine games still ship the D3D11 renderer; try
  `-dx11` (or `-d3d11`) in the launch options and run it through the bridge as a D3D11 game.
