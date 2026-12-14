# Decal Placer — release notes

## 1.1.2

- **Lite:** removed all `bpy.app.handlers` and persistent timers for faster file loading, saving, and viewport performance.
- **Lite:** added **Update** button in the Place panel to re-conform decals and mirror groups after gizmo, N-panel, `Shift + D`, or Outliner edits (`G`, `R`, and `S` still update automatically).
- **Lite:** decal images are packed on placement and original materials are preserved while viewing **Show Result**; missing library decals are restored on demand via **Restore from File** in the Library panel.
- **Lite:** isolated internal operator, panel, and property names (`dpl.*`, `DPL_*`, `dpl_*`) so Lite is completely self-contained.
- **Pro:** updated compatibility with Lite 1.1.2 (automatically disables Lite on startup when Pro is enabled, and opens Lite scenes seamlessly).
- Deferred library initialization to add-on registration instead of module import.

## 1.1.0

- Projection **Depth** per decal (Place panel): **Auto** = 30 mm or 30 % of the longer side, or set by hand.
  Big decals on curved surfaces now bake whole (before: cut 3 cm below the decal).
- **Place Decal** uses the selected model when the Model field is empty.
- Button at the end of the **Folder** row opens the output folder. An unsaved file saves into the `output`
  folder of the decal library.
- Fix: decal pictures in the chooser were broken after the add-on was disabled and enabled again.
- Smaller decal material: a plain decal uses 3 nodes, nodes grouped in frames by part.
- Code clean-up: modules by purpose, Black, Ruff; Lite holds only the code it uses.
- Tags: Material, Paint (Mesh removed).

## 1.0.0 — first release

- Two versions: **Decal Placer Lite** (free) and **Decal Placer Pro**. Lite switches itself off when Pro is enabled;
  Pro takes over the Lite library and opens Lite scenes as they are.
- Your own PNG / JPG decals placed on the surface with the mouse: rotate, size, align to edge; move, turn,
  resize, delete, duplicate placed decals; mirror X / Y; several models in one scene.
- Starter pack of 50 decals: markers, visors, arrows, hazard stripes, warning signs and labels, service texts.
- Original colours or Set Color (white parts only), Opacity.
- Order of overlapping decals by their height above the surface, the same in the viewport, the bake and the atlas;
  Bring to Front / Send to Back.
- Bake to Texture: Lite up to 2048, Pro up to 8192.
- Bake warns about shared or mirrored UVs: the Output panel shows the share, Build lists every decal that would print
  on more than one place (also a decal alone on a mirrored half).
- Projects keep their decals: saving the .blend packs the decal images into it; opening it puts decals missing from
  the Library back there (another picture under the same name: the decal comes back as `name_2`).
- Pro: three kinds of decal mesh (Flat, Planar, Wrap round curves), text decals, plates with corner dots, Age, Copy Look, Arrange and Array, Import Sheet,
  Cards + Atlas (one atlas per model, tightly packed and filled; any UVs, armature weights, shape keys),
  Check, Export FBX.
- Pro: a text placed on the model is saved in the Library as a normal decal (`text_<YOUR_TEXT>`); editing it keeps
  the earlier text and drops only the in-between variants.
- Pro: Export FBX copies the textures it uses (atlas, baked texture, model maps) next to the FBX.
- Blender 4.5 and newer.
