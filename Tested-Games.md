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
