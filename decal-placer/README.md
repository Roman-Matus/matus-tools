# Decal Placer

Labels, logos, warning signs and markings on your model, all inside Blender, no other programs. Choose a PNG, move
it over the model and it sticks to the surface; rotate and size it with the mouse wheel, mirror it to the other side,
recolour it. Then render it in Blender as placed, or save it your way: bake the decals into the model's colour
texture, or (Pro) build one decal mesh with its own atlas for any UV layout and export FBX if you need it.
Blender 4.5 and newer.

Two versions from one code base:

- **Decal Placer Lite** — free. The whole simple path: your images → place → colour → move, turn → render or bake. Lite-only documentation: [lite.md](lite.md).
- **Decal Placer Pro** — everything in Lite plus text decals, plates, wear, wrap round curves, arranging and arrays,
  sheet import, Cards + Atlas output, Check and FBX export.

![Decal Placer: the model as it is and with decals](images/01_model_vs_decals.jpg)

**Get Lite (free):** [Blender Extensions](https://extensions.blender.org/add-ons/decal-placer-lite/)
**Get Pro:** [Patreon](https://www.patreon.com/MatusTools/posts/decal-placer-pro-177935365) · [BlenderKit](https://www.blendkit.com/asset-gallery-detail/a5566cf8-7f43-4210-8270-f707fcbf8a61/) · [BlendSwap](https://blendswap.com/blend/36564) · **Watch:** [YouTube Short](https://www.youtube.com/shorts/8iNkcTKdRCA)

## Lite or Pro

| | Lite | Pro |
|---|:-:|:-:|
| Your own PNG / JPG decals, library with search, 50 starter decals | ✓ | ✓ |
| Place on the surface: wheel rotate, Ctrl+wheel size, A align to edge | ✓ | ✓ |
| Move (G), turn (R), resize (S), delete, duplicate placed decals | ✓ | ✓ |
| Mirror X / Y, several models in one scene | ✓ | ✓ |
| Original colours or Set Color, Opacity | ✓ | ✓ |
| Order of overlapping decals (Bring to Front / Send to Back) | ✓ | ✓ |
| Bake to Texture | up to 2048 | up to 8192 |
| Bake a model whose material has only a colour (no texture) | ✓ | ✓ |
| Bake a model whose Base Color is made of nodes (baked with Cycles first) | | ✓ |
| Flat decals: one card of 2 triangles | ✓ | ✓ |
| Planar decals: a 5 mm grid bent to gentle curves, flat parts merged | | ✓ |
| Wrap decals: bend round curves like stickers | | ✓ |
| Text decals in any font, one or two lines | | ✓ |
| Plates with rounded corners and corner dots | | ✓ |
| Age: faded, worn decals | | ✓ |
| Copy Look | | ✓ |
| Arrange: Align to Edge, Align, Distribute; Array | | ✓ |
| Import Sheet: one image with many decals cut into separate decals | | ✓ |
| Cards + Atlas: one decal mesh + atlas, any UVs, follows armature weights and shape keys | | ✓ |
| Check: decals over an edge, across a fold, too small, on shared UVs | | ✓ |
| Export FBX | | ✓ |

Scenes made in Lite open in Pro as they are: Lite decals are **Flat** decals and keep their mesh in Pro (one card of
2 triangles); switch them to Planar or Wrap in Pro when you want. When Pro is enabled, it switches Lite off on startup, and on its first run Pro
takes over the decals of the Lite library.

## Install

1. Download the zip: Lite (free) **[decal_placer_lite-1.1.2.zip](https://github.com/Roman-Matus/matus-tools/raw/main/decal-placer/download/decal_placer_lite-1.1.2.zip)**; Pro: the zip from your purchase
   (`decal_placer_pro-<version>.zip`). Do not unzip it.
2. Drag the zip into the Blender window and confirm.
   Or: Edit > Preferences > Get Extensions > the arrow menu at the top right > Install from Disk… > choose the zip.
3. In the 3D View press **N** and open the **Decal Placer** tab.

To update, install the new zip the same way and restart Blender. Your decal library is kept.
To remove: Edit > Preferences > Add-ons > Decal Placer > the arrow menu > Uninstall.

## Quick start

1. Select the model in the viewport: it becomes the **Model** at once (Place Decal also takes the selected model
   when the Model field is empty).
2. **Library**: click the picture and choose a decal. **Add Images** adds your own (several at once).
3. **Decal**: Original colours or **Set Color**; **Opacity**.
4. **Place Decal**: the decal follows the cursor on the surface. Left click drops it and takes the next one;
   right click or Esc finishes.
5. **Output**: with the model selected press **Build**. The decals are baked into the colour texture of the model
   (Pro: or built as Cards + Atlas). **Show Result** / **Edit Decals** switch between the result and the editable decals.

![Four panels in one tab: Library, Decal, Place, Output](images/03_pipeline.jpg)

## What a placed decal is

- Each placed decal is its own object, `MK_<name>`, in the **Decals** collection: a thin mesh card with your image
  in its material, 0.05 mm above the surface by default (**Surface Offset** in the Place panel).
  Lite: always a flat card of 2 triangles. Pro: three kinds of decal mesh, chosen in the Place panel:
  **Flat** (2 triangles, for flat panels), **Planar** (a 5 mm grid on the model at any Size, bent to gentle curves;
  flat stretches merge, a curve gets strips across the bend) and **Wrap** (a sticker round curves).
- Every decal is a child of its model: it moves, rotates and scales with the model.
- **Render in Blender** shows these cards as placed: nothing to build.
- **Build** turns them into one decal mesh with an atlas (**Cards + Atlas**) or paints them into the colour texture of
  the model (**Bake to Texture**); **Edit Decals** / **Show Result** switch between the cards and the built result.

## Placing and editing

| Key | While placing (Place Decal) or moving (G) |
|---|---|
| Wheel | Rotate |
| Ctrl + Wheel | Size |
| Shift | Fine steps |
| A | Align to the nearest edge of the model |
| Left click | Drop (placing: and take the next one) / confirm |
| Right click, Esc | Finish / cancel |

On a selected decal:

| Key | |
|---|---|
| G, Shift + E | Slide it on the surface with the same controls. It keeps the point where you grabbed it. |
| R | Turn it round its own normal (move the mouse round the decal). Ctrl: 15° steps. |
| S | Resize it (mouse away from / towards the decal). Ctrl: 0.1 steps. |
| X, Delete | Delete it with its mirrored copies. |
| Shift + D | Duplicate: a separate decal with its own mirrored copies. |

On other objects R, S, G and X are Blender's own.

- With decals selected, every setting in the panels changes them: colour, opacity, size, surface offset
  (Pro: age, plate, projection, text).
- Picking another decal in the Library with decals selected replaces their image and keeps their place, size and look.
- Size goes from 0.05 to 20 times the library size of the decal (a 60 mm decal: from 3 mm to 1.2 m).
- **Reset Shape** rebuilds a clean decal if it was bent by hand in Edit Mode.

## Overlapping decals

Where decals overlap, the higher one is on top. The order is the height of each decal above the surface
(**Surface Offset**), and the viewport, the bake and Cards + Atlas all follow it: what you see is what you get.

- A new decal dropped onto other decals lands just over them (0.05 mm higher). Decals that touch nothing keep the
  normal height.
- **Bring to Front** / **Send to Back** (Place panel) put the selected decals over / under the decals they overlap.
  Only heights change, in 0.05 mm steps; decals elsewhere on the model are not touched. When there is no room under
  the lowest one, the decals above it go up a little instead and keep their own order.
- Changing Surface Offset by hand changes the order too.
- Moving or duplicating a decal keeps its height: if it ends up under another decal, press Bring to Front.

## Library

| | |
|---|---|
| Starter pack | 50 decals made for Decal Placer (CC0): markers, visors, arrows, hazard stripes, warning signs and labels, service texts. White parts take the colour of Set Color. |
| Add Images | Your PNG / JPG / TGA / TIFF / WEBP. Background: keep as is, remove a plain background, or stencil by brightness. Real size from **Pixels per mm** (400 px at 4 px/mm = 100 mm); empty margins trimmed. |
| Search, All / Placed | Narrow the picture grid by name, or show only the decals placed in this scene. |
| Rename / Remove / folder | Rename or remove the chosen decal; the folder button opens the library folder. |
| Import Sheet (Pro) | One image with many decals: it opens in the Image Editor with a box round every decal. Click to select, Shift to add, M merges boxes, X deletes, drag on empty space for a new box, +/− change the join distance, Enter imports. |
| Library folder | Preferences > Add-ons > Decal Placer > Decal Library. Empty: a library inside the Blender user folder. |
| Projects keep their decals | Placed decal images are packed into the .blend. Pro restores missing decals into the Library automatically on file open; Lite shows a **Restore N from File** button in the Library panel. When the Library has another picture under the same name, the decal comes back as `name_2` and the project uses it. |

## Decal (look)

| Setting | |
|---|---|
| Original / Set Color | The colours of the image, or one colour. **Recolour White Only**: only the white parts take the colour, coloured parts keep their own. |
| Opacity | How see-through the decal is. Kept in the bake and the atlas. |
| Age (Pro) | An old sticker: faded colour and worn spots, more at the edges. The same in the viewport, the atlas and the bake. |
| Text (Pro) | Your text as a decal: one or two lines, any font (the library `_fonts` folder and common system fonts), height in mm, second line size and alignment. A text placed on the model is saved in the Library as a normal decal (`text_<YOUR_TEXT>`), ready for other models. Editing a placed text adds the new text; the one it had before stays in the Library. |
| Plate (Pro) | A plate under the decal: colour, margin, corner radius, corner dots with their size and colour. |
| Copy Look (Pro) | Select the decals to change, press it, click the decal to copy from. |

Opacity and Age live in the decal material: switch the viewport to Material Preview to see them.

## Place

| Setting | |
|---|---|
| Model | The model new decals go on. Selecting a model in the viewport puts it here; selecting a decal shows its model. Every decal remembers its own model, also when the model is renamed. |
| Mirror X / Y | Mirrored copies on the other side, in the model's own axes. They follow the original. **Readable**: mirrored texts read normally (off: copies keep the direction of the original — arrows, chevrons). The unlink button makes them separate decals. Mirror X, Mirror Y and Readable are off by default. |
| Size / Surface Offset | Size of new decals or of the selected ones; height above the surface in mm (also the order of overlaps). |
| Depth | How deep under the decal the bake reaches. **Auto** (default): 30 mm or 30 % of the longer side of the decal, shown next to the button. Auto off: set it by hand — more for big decals on strong curves, less for thin parts with something behind them. Each decal keeps its own. |
| Bring to Front / Send to Back | Order of overlapping decals, see above. |
| Flat / Planar / Wrap (Pro) | **Flat**: one flat card of 2 triangles, for flat panels. **Planar**: a card projected straight onto the surface: a 5 mm grid on the model at any Size, bent to gentle curves, flat stretches merged (a flat area = 2 triangles). Flat and Planar bake the same way, projected straight. **Wrap**: like a sticker, the decal lies on the surface and bends round curves; **Wrap Limit** says how far round a curve, **Bridge Gaps** lets it cross small gaps between parts. |
| Arrange (Pro) | **Align to Edge** turns decals parallel to the nearest edge; **Align** / **Distribute** put 3 or more on one line / evenly spaced. **Array**: a live row from one decal, count, gap and direction stay editable; Dissolve makes separate decals, Delete removes the row. |

## Output

| Setting | |
|---|---|
| Bake to Texture | The decals are painted into the colour texture of the model: no extra mesh. The texture is found in the material, or choose the file. No texture in the material: it is made from the material itself, plain colours exactly (each material paints its own faces); Pro also bakes a Base Color made of nodes with Cycles first (colour only). Each model is saved to its own `T_<model>_BaseColor_Decals.png`; the original texture is never changed. Planar decals are projected like engine decals: the image goes on every part under the decal (up to 5 cm above, **Depth** below), side walls stay clean. Resolution: Same as Source, 1024, 2048 (Pro: up to 8192). **Not for shared or mirrored UVs**: see [below](#shared-and-mirrored-uvs-no-bake-there). |
| Cards + Atlas (Pro) | Every model gets its own decal mesh, atlas (`T_<model>_Decals_Atlas.png`) and material: building one model never changes another. Works with any UV layout, mirrored UVs too. The atlas holds each different decal once, 6 px apart, turned 90° where it packs tighter, and is filled as far as the decals allow; small decals (fine text, small labels) get up to 15 % more pixels per mm, big plain ones up to 15 % fewer. Atlas: Auto (the smallest square or 2:1 size where every decal gets at least the density in px/mm, then filled) or a fixed square size. **Merge into Model** joins the decal mesh into the model; off, it is a separate object that follows the model: parent, armature weights, shape keys. |
| Edit Decals / Show Result | Switch between the editable decals and the built result. Show Result builds again when the decals changed. Bake to Texture: the model shows its own material `<material>_<model>_Decals` with the baked texture; Edit Decals puts the original material back (the copy stays in the file). The original material is never changed, so other objects with it stay as they are. |
| Folder | Where the textures, the atlas and the FBX are saved. Empty: a `decal_output` folder next to the .blend (unsaved file: the `output` folder of the decal library). The button at the end of the row opens the folder. |
| Check (Pro) | Lists decals that hang over an edge, cross a fold, are too small for the texture, or lie on shared UVs. Click one to select it. |
| Export FBX (Pro) | Each selected model with its decals (and armature) as `<model>_decals.fbx`. The textures it uses (atlas, baked texture, model maps) are copied next to the FBX: the folder can be moved or sent whole. |

The look of a decal is in the atlas pixels (Pro): the same decal with another Age, Opacity or Color takes one more
place in the atlas. Check lists such decals: give them the same look and they share one place.

Output works on the **selected** models: a model counts when the model, one of its decals or its built decal mesh is
selected. Build again replaces the earlier result, the decals are never doubled.

## Shared and mirrored UVs: no Bake there

Many models use **one texture area for several places**: the two mirrored halves of a symmetric model, copies of the
same part, UV islands stacked on top of each other. Bake to Texture paints the decal into the texture, so on such
UV islands the decal shows on **every** place that uses that area, and on a mirrored half it shows mirrored
(text reads backwards).

- **Decals on shared or mirrored UV islands cannot be baked correctly.**
- Mirror X / Y does not help there: both copies land on the same texture spot and print over each other.
- The add-on warns about it:

| Where | Warning |
|---|---|
| Output panel | `Shared UV N %` when the model has shared UV islands |
| Build report | `WARNING: N decals share texture space (mirrored / overlapping UVs)` with the names of those decals |
| Check (Pro) | `shared UV` next to each such decal |

- What to do: move these decals to parts that have their own place on the texture, give the model a UV map without
  overlaps (one island per place), render the decals in Blender as placed (nothing to bake), or (Pro) use
  **Cards + Atlas**: it works with any UV layout, mirrored UVs too.

## Tips

- Sizes are in millimetres, whatever units the scene uses.
- Apply the modifiers that change the model's shape before placing: decals sit on the mesh without them
  (the add-on warns you).
- A decal in the Solid view shows its image only; Material Preview shows opacity, colour and age.

![Up close: rendered in Blender, the decals as placed](images/02_up_close.jpg)

The Scout Robot in the images is shown for demonstration only, with its own decal set; it is not included with the
add-on. Scout Robot: concept, design, blueprints and 3D: Roman Matus. Made for Colonize Mars / Thrive Game Studio.
Shown with permission. © Thrive Game Studio.

Code: GPL-3.0-or-later. Starter decals: CC0-1.0.

[Release notes](CHANGELOG.md) · [Report a bug](https://github.com/Roman-Matus/matus-tools/issues/new/choose)

Blender is a registered trademark of the Blender Foundation. Matus Tools is not affiliated with or endorsed by the
Blender Foundation.
