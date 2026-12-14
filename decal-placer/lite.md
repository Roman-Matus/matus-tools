# Decal Placer Lite

Free. Labels, logos, warning signs and markings on your model, all inside Blender, no other programs. Choose a PNG,
move it over the model and it sticks to the surface; rotate and size it with the mouse wheel, mirror it to the other
side, recolour it. Then render it in Blender as placed, or bake the decals into the model's own colour texture.
Blender 4.5 and newer.

![Decal Placer Lite: the model as it is and with decals](images/lite_01_model_vs_decals.jpg)

## Install

1. Download the zip: **[decal_placer_lite-1.1.2.zip](https://github.com/Roman-Matus/matus-tools/raw/main/decal-placer/download/decal_placer_lite-1.1.2.zip)** (1.1 MB). Do not unzip it.
2. Drag the zip into the Blender window and confirm.
   Or: Edit > Preferences > Get Extensions > the arrow menu at the top right > Install from Disk… > choose the zip.
3. In the 3D View press **N** and open the **Decal Placer** tab.

To update, install the new zip the same way and restart Blender. Your decal library is kept.
To remove: Edit > Preferences > Add-ons > Decal Placer Lite > the arrow menu > Uninstall.

## Quick start

1. Select the model in the viewport: it becomes the **Model** at once (Place Decal also takes the selected model
   when the Model field is empty).
2. **Library**: click the picture and choose a decal. **Add Images** adds your own (several at once).
3. **Decal**: Original colours or **Set Color**; **Opacity**.
4. **Place Decal**: the decal follows the cursor on the surface. Left click drops it and takes the next one;
   right click or Esc finishes.
5. **Output**: render the scene in Blender as it is, or select the model and press **Build**: the decals are baked
   into the colour texture of the model. **Show Result** / **Edit Decals** switch between the baked result and the
   editable decals.

![Four panels in one tab: Library, Decal, Place, Output](images/lite_03_pipeline.jpg)

## What a placed decal is

- Each placed decal is its own object, `MK_<name>`, in the **Decals** collection: a flat mesh card of 2 triangles
  with your image in its material, 0.05 mm above the surface by default (**Surface Offset** in the Place panel).
- Every decal is a child of its model: it moves, rotates and scales with the model.
- **Render in Blender** shows these cards as placed: nothing to build.
- **Build** (Bake to Texture) paints them into the colour texture of the model; **Edit Decals** / **Show Result**
  switch between the cards and the baked result.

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
| Shift + D | Duplicate: a separate decal with its own mirrored copies (press **Update**, or move with G / R / S, to split its mirror group). |

On other objects R, S, G and X are Blender's own.

- With decals selected, every setting in the panels changes them: colour, opacity, size, surface offset.
- Picking another decal in the Library with decals selected replaces their image and keeps their place, size and look.
- Size goes from 0.05 to 20 times the library size of the decal (a 60 mm decal: from 3 mm to 1.2 m).
- **Reset Shape** rebuilds a clean decal if it was bent by hand in Edit Mode.
- **Update** (Place panel): press it after moving decals with the gizmo or the N panel, after `Shift + D` of a mirrored decal, or after deleting one decal of a mirrored pair in the Outliner. `G`, `R` and `S` do it by themselves.

## Overlapping decals

Where decals overlap, the higher one is on top. The order is the height of each decal above the surface
(**Surface Offset**), and the viewport and the bake both follow it: what you see is what you get.

- A new decal dropped onto other decals lands just over them (0.05 mm higher). Decals that touch nothing keep the
  normal height.
- **Bring to Front** / **Send to Back** (Place panel) put the selected decals over / under the decals they overlap.
  Only heights change, in 0.05 mm steps; decals elsewhere on the model are not touched.
- Changing Surface Offset by hand changes the order too.
- Moving or duplicating a decal keeps its height: if it ends up under another decal, press Bring to Front.

## Library

| | |
|---|---|
| Starter pack | 50 decals made for Decal Placer (CC0): markers, visors, arrows, hazard stripes, warning signs and labels, service texts. White parts take the colour of Set Color. |
| Add Images | Your PNG / JPG / TGA / TIFF / WEBP. Background: keep as is, remove a plain background, or stencil by brightness. Real size from **Pixels per mm** (400 px at 4 px/mm = 100 mm); empty margins trimmed. |
| Search, All / Placed | Narrow the picture grid by name, or show only the decals placed in this scene. |
| Rename / Remove / folder | Rename or remove the chosen decal; the folder button opens the library folder. |
| Library folder | Preferences > Add-ons > Decal Placer Lite > Decal Library. Empty: a library inside the Blender user folder. |
| Projects keep their decals | The image of every placed decal is packed into the .blend on placement. When decals of an opened file are missing from your Library, the Library panel shows **Restore N from File** to put them back there (when the Library has another picture under the same name, the decal comes back as `name_2` and the project uses it). |

## Decal (look)

| Setting | |
|---|---|
| Original / Set Color | The colours of the image, or one colour. **Recolour White Only**: only the white parts take the colour, coloured parts keep their own. |
| Opacity | How see-through the decal is. Kept in the bake. |

Opacity lives in the decal material: switch the viewport to Material Preview to see it.

## Place

| Setting | |
|---|---|
| Model | The model new decals go on. Selecting a model in the viewport puts it here; selecting a decal shows its model. Every decal remembers its own model, also when the model is renamed. |
| Mirror X / Y | Mirrored copies on the other side, in the model's own axes. They follow the original. **Readable**: mirrored texts read normally (off: copies keep the direction of the original — arrows, chevrons). The unlink button makes them separate decals. Mirror X, Mirror Y and Readable are off by default. |
| Size / Surface Offset | Size of new decals or of the selected ones; height above the surface in mm (also the order of overlaps). |
| Depth | How deep under the decal the bake reaches. **Auto** (default): 30 mm or 30 % of the longer side of the decal, shown next to the button. Auto off: set it by hand — more for big decals on strong curves, less for thin parts with something behind them. Each decal keeps its own. |
| Bring to Front / Send to Back | Order of overlapping decals, see above. |
| Update | Put decals back on the surface and update mirror groups after gizmo, N-panel, `Shift + D`, or Outliner edits. |

Decals are flat cards (2 triangles), lifted over the highest point of the surface under them: best on flat areas.
On a curve the card stays flat and its edges stand off the surface; the bake still projects the image straight onto it.

## Output

| Setting | |
|---|---|
| Render in Blender | The decals render as placed: nothing to build. |
| Bake to Texture | The decals are painted into the colour texture of the model: no extra mesh. The texture is found in the material, or choose the file; a material with only a colour (no texture) gets a texture made from that colour, each material painting its own faces. Each model is saved to its own `T_<model>_BaseColor_Decals.png`; the original texture is never changed and is always the base, so decals never pile up. Decals are projected like engine decals: the image goes on every part under the decal (up to 5 cm above, **Depth** below), side walls stay clean. Resolution: Same as Source (up to 2048), 1024, 2048. **Not for shared or mirrored UVs**: see [below](#shared-and-mirrored-uvs-no-bake-there). |
| Edit Decals / Show Result | Switch between the editable decals and the baked result. Show Result bakes again when the decals changed. The model shows its own material `<material>_<model>_Decals` with the baked texture; Edit Decals puts the original material back (the copy stays in the file). The original material is never changed, so other objects with it stay as they are. |
| Folder | Where the baked textures are saved. Empty: a `decal_output` folder next to the .blend (unsaved file: the `output` folder of the decal library). The button at the end of the row opens the folder. |

Output works on the **selected** models: a model counts when the model or one of its decals is selected.
Building again replaces the earlier result.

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

- What to do: move these decals to parts that have their own place on the texture, give the model a UV map without
  overlaps (one island per place), or render the decals in Blender as placed (nothing to bake).

## Tips

- Sizes are in millimetres, whatever units the scene uses.
- Apply the modifiers that change the model's shape before placing: decals sit on the mesh without them
  (the add-on warns you).
- A decal in the Solid view shows its image only; Material Preview shows opacity and colour.

![Up close: rendered in Blender, the decals as placed](images/lite_02_up_close.jpg)

The Scout Robot in the images is shown for demonstration only, with its own decal set; it is not included with the
add-on. Scout Robot: concept, design, blueprints and 3D: Roman Matus. Made for Colonize Mars / Thrive Game Studio.
Shown with permission. © Thrive Game Studio.

Code: GPL-3.0-or-later. Starter decals: CC0-1.0.

[Report a bug](https://github.com/Roman-Matus/matus-tools/issues/new/choose) ·
[Support the development on Patreon](https://www.patreon.com/MatusTools)

Blender is a registered trademark of the Blender Foundation. Matus Tools is not affiliated with or endorsed by the
Blender Foundation.
