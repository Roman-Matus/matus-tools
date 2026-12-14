# Lowpoly Baker — release notes

## 0.4.7 — code clean-up

- Code clean-up: removed unused helper wrappers, legacy `bl_info` block, and minor linter warnings (Ruff clean).
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk). Your scenes and settings stay as they are.

## 0.4.6 — faster UV packing, safer ray distances

- Faster: UV packing (Smart UV with Optimize UV on) is many times faster. On a rock with about 150 UV islands it took 25–50 s, now about 3 s. The gaps between islands are still at least the padding you set, and the islands fill the texture a little better than before.
- Fixed: Auto ray distances could come out far too large on a low poly with concave n-gons, for example faces around holes after a boolean. The distances are now measured on the real triangles of the low poly.
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk). Your scenes and settings stay as they are.

## 0.4.5 — bug fix

- Fixed: a scene saved with an older version where Engine was Unity, Godot or Other opened in 0.4.4 with Normals set to DirectX, so the normal map would bake with the wrong green channel. Normals that were never changed by hand now follow the Engine (Unreal → DirectX, the others → OpenGL); a choice you made yourself is kept.
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk).

## 0.4.4 — bug fix

- Fixed: with the default Engine (Unreal Engine) the normal map was baked as OpenGL (+Y), while Unreal expects DirectX (−Y). Normals now default to DirectX, and changing Engine sets them for you: Unreal → DirectX, Unity and Godot → OpenGL (Other keeps your choice). You can still switch Normals by hand.
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk). Scenes where you set Normals yourself keep your setting.

## 0.4.3 — bug fix

- Fixed: in the material Lowpoly Baker builds on the low poly, metal inside holes and bores looked almost black. The AO map was multiplied into the base color, so Cycles / EEVEE darkened those places twice. The AO map is still baked, exported and connected in the material, but it no longer darkens the preview color. Exported textures are not changed.
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk). Low polys baked with an older version: bake again, or set the Factor of the node "AO over Base Color" to 0.

## 0.4.2 — bug fix

- Fixed: single dark (black) triangles on fillets and hole rims after baking. Smart UV cut those spots into one-triangle islands smaller than a texture pixel, so the bake wrote nothing there. Tiny islands are now joined to a neighbouring island (the triangle keeps its shape), and anything still too small is scaled up before packing.
- New: after baking, the status line warns if any UV island got no baked pixel (for example with Keep UV or an old unwrap); the number is also saved in `bake_report.json`. Press Rebuild UV and bake again.
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk). Low polys made with an older version: press Rebuild UV, then bake again.

## 0.4.1 — bug fix

- Fixed: the main panel header (version, Help and Docs buttons) did not draw and printed `NameError: name 'bl_info' is not defined` to the console when the add-on was installed as an extension (Blender 4.2+). Baking and export were not affected.
- Update: install the new zip over the old one (Edit → Preferences → Get Extensions → Install from Disk).

## 0.4.0 — first public release

- Create Low Poly: Decimate or Voxel + Decimate to a triangle budget; Smart UV or Keep UV; Smooth, Smooth by Angle or Flat shading; pivot kept at the source origin.
- Bake High → Low: Base Color, Normal, AO, Roughness, Metallic, Height; OpenGL or DirectX normals; PNG 8/16-bit or EXR; material built on the low poly.
- Folded triangles left by the reduction get hard edges (and UV seams) automatically, so every corner has a valid tangent for the normal map.
- Auto Padding: the UV gap follows the bake resolution; islands always keep a gap from the texture border.
- Auto Ray Distances: the bake ray distances are measured from the two models.
- Bakes in a temporary scene, each into a new dated folder, with a bake report; Esc cancels cleanly.
- Export Low Poly: FBX, glTF Binary, glTF Separate or OBJ, with units and axes for Unreal Engine, Unity, Godot or Other; written next to the textures, pivot as the asset origin, a warning when the normal map format does not match the engine.
- Texture names follow the chosen engine, with the resolution in the name: Unreal Engine `T_Rock_2K_BC`, `_N`, ... and `SM_Rock.fbx`; Unity, Godot and Other in their own conventions.
- Asset preview: every export also renders `<model>_preview.png` (1024 px, transparent background, three-quarter view, baked material) into the asset folder.
