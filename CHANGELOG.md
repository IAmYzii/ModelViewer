# Changelog

The running version shows in the bottom-right corner of the window as
`v<version> build <n> (<commit>)`: `<n>` is the number of commits the build was
made from, `<commit>` the short hash, with a `+` when the tree had uncommitted
changes. Bump the version in `package.json`, `src-tauri/tauri.conf.json` and
both `Cargo.toml` files together.

## 0.6.0 – 2026-12-04

### Added
- Materials panel (`T`): the file's materials, each with the parts that use it,
  the textures it carries (with a small picture of each) and the ones it is
  missing. Click a material to select
  its parts, Alt+click to show only them.
- Shading, picked in the Materials panel: Flat (the base colour, unlit), RMA
  or CG Shading. RMA adds an RMA texture (roughness, metalness and
  ambient occlusion in R, G, B; each channel has an invert toggle, all three on
  by default, and a strength slider per channel; every strength slider
  shows its value) and an emissive
  texture with a strength slider; CG Shading adds
  a DDD texture (dirt, dust and damage masks in R, G, B, each drawn in its own
  colour and strength, tinted, multiplied or masks only, each invertible). A
  material can be switched out of the shading on its own, and the shader
  settings show only what the picked shading uses. "Show only" renders one
  of the textures alone and unlit, RMA and DDD with their channels in red,
  green and blue, or a single channel as a grey mask, to check a texture. Textures named `<base texture>_RMA`,
  `_DDD` and `_E` next to the model or in its texture folders are found and
  switched on by themselves, whatever their case and with or without a size
  tag such as `_1024`, also when the base texture itself is missing; the
  suffixes can be changed, and any image dropped onto a slot row (or anywhere,
  when its name says the slot) goes into that slot. The preset survives a
  reload of the file.
- Test model `test/ddd/crate.obj` with `crate_D`, `crate_RMA`, `crate_DDD` and
  `crate_E` textures for the preset.

## 0.5.0 – 2026-12-04

### Added
- Axis gizmo in the bottom-right corner: the world axes in red (X), green (Y)
  and blue (Z), each with a rotation ring whose arrowhead shows the positive
  turn. Clicking a ring turns the model 90° around that axis, Shift the other
  way. The Rot X / Y / Z buttons wear the same colours.
- A tag at the grid corner nearest the camera names the size of one square.
- Textures the file asks for and cannot find are listed in the Info panel. An
  image of that name dropped anywhere in the window goes into the material
  slots that asked for it (diffuse, normal, …); the extension may differ. The
  images stay in place when the file reloads.

### Changed
- An image dropped on a part textures every part that shares its material; an
  image dropped beside the model textures the parts that have no texture yet.
  Remove in the Info panel takes it off all of them again.

## 0.4.0 – 2026-12-03

### Added
- `.glb` files open: glTF binaries with embedded textures, Draco and meshopt
  compressed meshes included (the Draco decoder ships in the exe). KTX2 textures
  are not supported.
- `.usdz` files open, binary (USDC) and ASCII (USDA): meshes, UsdPreviewSurface
  materials and textures. The stage's `metersPerUnit` and `upAxis` are applied,
  so Z-up files come in upright and the Info panel reports metres; a stage
  without `metersPerUnit` counts as centimetres, USD's default.
- "Open with" and Explorer thumbnails cover the new types. An existing install
  shows the install prompt once more to register them.
- Test models: `test/Box.glb`, `test/BoxTextured.glb`, `test/Box-draco.glb`
  (Khronos glTF-Sample-Assets, CC0) and `test/cube.usdz`.

### Changed
- three.js 0.170 → 0.187. Its `FBXLoader` now turns Z-up files to Y-up on its
  own, so a rotation saved for such a file (X/Y/Z keys) may need redoing;
  PBR materials look slightly different.
- The UV checker and textures assigned by hand follow the UV orientation of the
  model's format (glTF stores textures top-down).

## 0.3.0 – 2026-11-25

### Added
- FBX 6.x binaries (what 3ds Max writes with the "FBX 6.1" preset) open:
  `fbx6.js` rewrites them as FBX 7 on the fly. Meshes, materials and textures
  carry over; animation does not.
- Explorer thumbnails for `.fbx` and `.obj`: the viewer saves a render on a
  file's first open and on the new Thumbnail button, and `ModelViewerThumbnail.dll`
  (`src-tauri/thumbnail`) serves it to the shell. `install.ps1` registers it.
- Version and build number in the corner of the window; this changelog.
- Prebuilt `ModelViewer.exe` and `ModelViewerThumbnail.dll` in `dist\`, so a
  clone installs with `install.ps1` alone; `npm run dist` refreshes them.
- First-run prompt: the app offers to install itself for the current user
  (copy, "Open with", thumbnail provider) and to update an older install.

### Fixed
- Explorer and the shell's thumbnail cache pick up new and replaced thumbnails
  at once instead of keeping the old picture until the file changes.

## 0.2.0 – 2026-11-24

- Desktop shell ported from Electron to Tauri: one small exe on WebView2.
- Models open in tabs; files opened while the app runs join as tabs.
- 1 m grid cells; the reference cube snaps to them.

## 0.1.0 – 2026-11-24

- First version: FBX/OBJ viewer with shading modes, wireframe overlay, parts
  panel, selection, info panel, explode, reload on file change and screenshots.
