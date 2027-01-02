# Blisk Scatter for Unreal Engine

Blisk Scatter places and paints objects in your level: grass, plants, trees, rocks, fences, Blueprints and decals. You pick the assets, and then where they go: on meshes and landscapes, inside an outline that you draw, along a spline, or under a brush. Settings and masks decide how dense the objects are, how big, which way they turn and where they stop. The layers stay editable: change a setting or a surface, and the objects follow.

- [Privacy: what Blisk Scatter stores and what it sends](Privacy.md)
- Bug reports and feature requests: [Issues](https://github.com/pbrgle1/BliskScatter-docs/issues) (see the end of this page)

## Requirements

- Unreal Engine 5.8 or 5.9 on Windows (64-bit).
- No other plugin is needed.

### With Blisk Library

Blisk Library is a separate product. Blisk Scatter works without it. When both are installed:

- A **Library** button is at the top of the tools in the Blisk panel.
- You can drag assets from the Library onto Scatter's layer list, asset tiles, drop box, zone buttons and **Replace** tiles. Blisk Library copies them into your project first.
- In the Library, **Add to Blisk Layer** adds assets to the active layer, or makes a new one.
- On an asset tile, the right-click menu has **Replace with ... (Blisk Library)**, which uses the asset selected in the Library.
- A preset that names assets which are not in your project gets them from your Library, if the Library has them.
- A **Blisk Wind** actor also steers the wind of the plant materials that the Library makes.
- An AI agent that uses both can search your Library and make layers with what it finds.

## Getting started

A first lawn or forest:

1. Switch on the plugin (**Edit > Plugins > Blisk Scatter**) and restart the editor.
2. Click **Blisk** on the level editor's toolbar and choose **Open Scatter**. The Blisk panel opens.
3. Click the **Scatter** tool. To cover a mesh or a landscape, select it in the level first.
4. Click the **Lawn** or the **Forest** preset in the panel. In a level that has layers already, the presets show while the tool waits for assets; you can also use **+ Layer > From a Preset**. You can drop your own assets in the box instead of using a preset.
5. If you had nothing selected, click points on the ground around the area. Press **Enter**, or click the first point, to close the outline. The area fills.

Then change **Spacing** and **Scale** in the tab **Settings**, and press **Esc** when you are done with the tool.

## The Blisk panel

On the left is a column of tools:

| Tool | What it does |
|---|---|
| **Paint** | Paints assets onto surfaces with a brush. |
| **Scatter** | Fills an outline that you draw, or covers meshes and landscapes. |
| **Path** | Places assets along a spline. |
| **Edit** | Picks single objects to move, turn, scale or delete. |
| **Replace** | Swaps selected level objects for a mix of assets. |

Click a tool again, or press **Esc**, to go back to selecting. A blue button is the tool that is on. A blue outline around a button means that no tool is on, and shows the kind of the active layer.

Beside the tools, from top to bottom:

- The **Layers** list, with **+ Layer**.
- The active layer's name, with **Mask** (the mask preview) and the gear (view options), and the zone buttons when **Zones** is on.
- The layer's assets as tiles, or a drop box while it has none.
- The layer's lists (**Material**, **Splines** or **Outlines**, **Surfaces**, **Exclude areas**) and, for Scatter layers, **Paint**, **Erase** and **Paint outside**.
- The layer's settings in tabs: **Settings**, **Objects**, **Masks**, **Edge & Size**, **Zones** (Scatter layers only), **Output** and **All**. **All** shows every section in one list, with a search field.
- A line with the number of objects and the time of the last update. Click it to see all the layer's numbers.

The gear menu has **Thumbnails** or **List**, **Tile Size**, **Readable Names**, **Keep Top in Place** (only the settings scroll), **Collapse All** and **Expand All** for the tab **All**, and **Blisk Settings...** (see Settings of the plugin).

## Layers

A layer holds assets, the place they go to, and settings. There are three kinds, shown by the icon before the name:

- **Paint** layer: objects painted with the brush.
- **Scatter** layer: covers the chosen surfaces, or fills one or more drawn outlines.
- **Path** layer: objects along one or more splines.

Make a layer with a tool (drop assets in its box), or with **+ Layer**:

- **New ... Layer**: another layer for the tool you have on.
- **Empty Layer**: selected meshes and landscapes become its surfaces; with nothing selected it is a Paint layer.
- **Scatter on Material...**: see Scatter on a material below.
- **From a Preset**.

You can also drop assets on a layer's row to add them to it, or on the empty space of the list to make a new layer.

In the list:

- The **eye** hides or shows the layer and its objects in the editor.
- The **lock** freezes the layer: settings, painting, erasing and moved surfaces do not change its objects. Click again to unlock.
- **Double-click** a name to rename the layer.
- **Right-click** a layer for **Rename**, **Duplicate**, **Lock** or **Unlock**, **Delete**, **Save as Preset...**, **Apply Preset** and **Attach to Material**. A layer that scatters on a material also has **Stop Scattering on Material**.
- Drag the grip under the list to make it taller. Double-click the grip to fit the layers again.

**Delete** removes the layer and everything it placed. Undo brings it back.

## Assets and their settings

A layer takes **static meshes**, **actor Blueprints** and **decal materials**. Other assets are left out, and Blisk says so. The placed copies are called objects.

Drag assets from the Content Browser onto the tiles. When a layer gets its first assets, Blisk picks a **Spacing** (on a Path layer, a **Distance**) from their size, unless you changed it already. Tall meshes (1.5 m and more) and Blueprints stand upright.

Each tile has a **Weight** and the number of its objects. While the brush paints, each tile also has a tick box: untick assets to paint with the others only. Click a tile to open its settings in the tab **Objects**. Right-click a tile for **Zone** (with Zones on), **Edge Placement** (Scatter layers), **Position** (Path layers), **Browse to Asset**, **Replace with ...** and **Remove**.

With **Readable Names** on, `SM_EuropeanBeech_02` shows as "European Beech 02". Point at an asset to see its full name.

| Setting | What it does |
|---|---|
| **Enabled** | Off: the asset is not placed. The others do not move into its spots. |
| **Weight** | How often the asset is picked. 2 is twice as often as 1; 0 is never. |
| **Scale Multiplier** | Makes this asset bigger or smaller than the layer's sizes. |
| **Own Scale Range** | This asset uses its own **Scaling** and sizes. |
| **Own Rotation** | This asset uses its own rotation settings. |
| **Mirror** | Flips the object (**X**, **Y**, or **Random** for half of them). Meshes need Nanite for this; a warning on the tile says when it is off. |
| **Edge Placement** | **Anywhere**, **Near Edges** or **Away from Edges**. |
| **Zone** | The zone of the asset, or 0 for every zone. |
| **Position** | Path layers: **Along the Spline**, **Start** or **End**. |
| **Max Count** | The most copies of this asset. 0 is no limit. |

**Blueprints** are placed as one actor each. They are much heavier than mesh objects, so keep their number moderate. **Max Spawned Actors** (tab **Output**, 2000 to start with) limits them.

**Decals** have **Decal Size**, **Decal Depth**, **Decal Sort Order** (higher is drawn on top) and **Decal Output**: **Component** is light, **Actor** makes one decal actor for each, which you can select and move.

## Scatter

A Scatter layer fills in one of two ways:

- **Surfaces**: it covers meshes and landscapes. Select them in the level and press **+** under **Surfaces**, or drag them there from the Outliner.
- **Outlines**: it fills areas that you draw. With surfaces too, objects go only on those surfaces, inside the outlines. Without surfaces, they go on any ground with collision below the outline.

### Outlines

The **Outlines** list has **Draw**, **Copy Spline** and **Follow Spline**:

- **Draw**: click points on the ground. **Enter** or a click on the first point closes the outline. **Backspace** removes the last point.
- **Copy Spline**: copies the splines selected in the level into outlines that you can edit. Plain spline actors are removed (Undo brings them back).
- **Follow Spline**: the outline follows a spline in the level and changes with it.

With the layer selected, drag a point to move it, **Alt**-drag a point to add one, and press **Delete** to remove the selected point. **Corner Smoothing** (tab **Settings**) rounds the corners. Several outlines are all filled; where they overlap, the overlap is filled once.

### Exclude areas

**Exclude areas** keep parts of the fill empty. Draw them, or copy or follow splines, like outlines. Painting still works inside them while **Paint outside** is on.

To keep objects away from something modelled (a path, a flower bed), use the **Proximity** mask instead. To let Blisk's outlines, splines and brush pass through an actor (a roof above a garden), right-click it in the level and choose **Exclude from Blisk**.

### Paint and Erase

The buttons **Paint** and **Erase** under the layer's lists change one Scatter layer by hand.

- While the brush is on, a **green** grid on the ground shows where you painted, and a **red** grid where you erased. Unreal's orange selection outline is hidden meanwhile, so that you see the grid also on a lawn.
- **Shift** with **Paint** clears only what you painted; the scatter stays.
- **Shift** with **Erase** brings the scatter back where you erased.
- Erased spots stay empty when the layer updates.
- The broom beside **Paint** removes everything painted. The broom beside **Erase** brings back everything erased.
- **Paint outside**: on, the brush can add objects anywhere. Off, painted objects stay inside the outline and out of exclude areas.

The brush settings are **Brush** (Paint or Erase), **Radius**, **Strength** and **Only Fill Surfaces**. Under **Filters** you choose what the brush lands on: **Landscape**, **Static Meshes**, **BSP**, **Foliage** and **Translucent** (the last two are off to start with).

## Path

A Path layer places assets along splines. Click the **Path** tool, drop assets, and click points on the ground. **Enter** or **Esc** finishes; click the first point to close the spline into a loop.

The **Splines** list has **Draw**, **Copy Spline** and **Follow Spline**, as for outlines. Copy and follow also take a spline of another tool, for example a road. With one spline picked in the list, **Draw** continues it. Right-click a row for more, such as **Redraw** and **Unlink**.

### Spacing

**Mode**:

- **By Distance**: an object at every **Distance**.
- **By Count**: a fixed **Count**, spread evenly over the spline.
- **Fit**: each object starts where the one before it ends, by its own length. For fences, kerbs and rails. **Gap** is the space between them; below 0 they overlap.

**Stretch** (By Distance and Fit, off to start with) makes the objects reach both ends: by distance, the distance changes a little; with Fit, the objects get a little longer or shorter.

### Facing and slope

**Facing** says which way the objects turn: **None**, **Along the Spline**, **Next Object**, **Previous Object** or **Chosen Objects** (each turns toward the nearest of the objects you choose, for example benches toward a fountain). A new Path layer has random rotation off, so Facing works; **Yaw** turns the objects from there. **Length Axis** says which side of an object lies along the spline; **Auto** takes the longer side.

**Follow Slope** tilts the objects with the line, by **Slope Align**. Without it, **Surface Align** tilts them with the ground, while **Snap to Surface** is on.

**Snap to Surface** (off to start with) drops the objects onto the ground below the spline. Off, they sit on the spline itself.

### Sides, rows and levels

Under **More settings**:

- **Horizontal Offset** moves the objects sideways: plus is right of the drawing direction. Open it for **Both Sides**, **Turn Other Side**, **Number of Offsets** (more rows), **Row Spacing**, **Height** (steps), **Keep Center** and **Vary Rows**.
- **Vertical Offset** moves the objects up or down. Open it for **Both Sides**, **Number of Offsets** (more levels), **Level Spacing**, **Keep Center** and **Vary Levels**.

### Start and end pieces

Right-click a tile > **Position** > **Start** or **End**, for example a post at the start of a fence and a gate at its end. Under **More settings**, **Start Count** and **End Count** say how many positions at each end use them; **Turn Start Pieces** and **Turn End Pieces** turn them by 180 degrees. A closed spline has no ends, so these assets are not placed on it.

### Order and randomness

The assets take turns in list order. With **Random Order** on, each object picks an asset at random, by weight. **Random Spacing** (not with Fit), **Random Horizontal Offset**, **Probability** and **Yaw Variation** loosen the line. These four and **Length Axis** are under **More settings**.

## Paint

The **Paint** tool makes a Paint layer. Drop assets, then click and drag on any surface. **Shift** erases. **[** and **]** change the brush size. The brush settings are the same as in Paint and Erase above. **Spacing** of the layer also sets how close painted objects stand. **Strength** below 1 builds up the density as you paint over a spot again.

To add single strokes to a Scatter layer, use that layer's own **Paint** button, not the **Paint** tool.

## Edit

The **Edit** tool picks single objects of any layer.

- Click an object to pick it. **Shift**-click adds, **Ctrl**-click adds or removes.
- Move, turn or scale with the gizmo (**W**, **E**, **R**). The last picked object carries the gizmo.
- **Delete** removes the picked objects.
- The buttons **Drop to Ground**, **Delete** and **Reset Edits** work on the picked objects only.

Edits stay when the layer updates. Locked layers cannot be edited. In the tab **Output**, **Reset Edits** and **Drop Edits to Ground** work on all edits of the layer.

If the fill changes so much that an edited object has no spot any more, the panel says so. **Lock** keeps edits safe.

## Replace

**Replace** swaps level objects for a mix of assets, for example placeholder boxes for trees, cars or chairs. It does not need a layer.

1. Select the objects in the level. **Select all like these** takes every object with the same mesh or Blueprint.
2. Under **Replace with**, add meshes or Blueprints (drop them, or select them in the Content Browser and click **+**). Objects dragged in from the Outliner are copied as they are.
3. Set the share of each under its tile. **Even split** gives all the same share.
4. Click **Replace**. Ctrl+Z undoes it in one step.

Settings: **Size** (**Keep scale**, **Match height**, **Asset's size**) and **Random turn**. Under **More settings**: **Place at** (**Automatic**, **Pivot**, **Bottom centre**), **Size variation**, **Stand upright**, **Exact counts**, **Result** (**Separate objects**, or **One instanced group**, which is light for thousands of objects) and **Seed** (blank gives a new mix each time).

Landscapes, volumes and Blisk layers are not replaced.

## Settings, tab by tab

A setting that does not apply to a layer's kind is hidden. Point at a setting to see what it does.

### Settings

A Path layer shows its own settings first, such as **Mode**, **Distance** and **Facing**. Its **More settings** are in groups: **Offsets**, **Spacing**, **Sides and height**, **Facing and slope** and **Number of objects**. See [Path](#path).

- **Spacing** (not on Path layers): the closest distance between two objects. Smaller is denser. With the **Rows** pattern it is the distance within a row.
- **Scale**: the smallest and the largest random size. 1 is the original size. A new layer starts with 1 and 1, so all objects have their own size; for example 0.8 and 1.2 make them vary.
- **Rotation**, **Random**: each object is turned another way. Off: **Yaw**, give or take **Yaw Variation**.
- **Surface Align**: 0 stands the objects upright, 1 tilts them with the ground.
- **Probability** (Scatter): the chance that each spot gets an object.
- **Corner Smoothing** (with an outline, and on Path layers): rounds the corners of the outline or the spline.
- **Seed**: another number gives another arrangement. **Shuffle** picks one for you.

**More settings** holds the rest. Its row names what you changed there.

- Outlines: **Pattern** (**Natural** or **Rows**), **Row Spacing**, **Row Direction** (**Along Longest Edge** or **Angle**), **Row Angle**, **Staggered**, **Random Spacing** (0 is a regular grid), **Outline Falloff** and **Outline Shrink** (objects thin out and get smaller toward the outline).
- **Scaling**: **Uniform**, **Free**, **Lock XY**, **Lock XZ** or **Lock YZ**.
- **Yaw Step** (turn in steps, for example 90), **Max Tilt**, **Tilt X**, **Tilt Y**.
- **Pivot Mode** (which part of the object touches the ground), **Sink** and **Randomize Sink**, **Vertical Offset**.
- **Max Count**: a safety limit on the objects of the automatic fill (200 000 to start with).
- **White Noise** (surfaces): places points purely at random.
- **Overhang Check**: removes objects that would stick out over a ledge.
- **Keep Objects Apart**: removes one of two objects whose footprints overlap. Lower **Footprint** (for example 0.3) keeps only the trunks apart. The layer gets thinner, so you may want a smaller Spacing.

### Objects

The settings of each asset (see above). When an asset is set to **Near Edges** or **Away from Edges**, **Edge Band** shows below: **Distance** is the width of the band, **Breakup** makes it wander. A closed mesh, for example a box as the floor, has no open borders: draw an outline there. The edges are the outlines, the exclude areas, what Proximity masks remove, the image mask's border (with **Border Is an Edge**) and the open borders of the surfaces.

### Masks

Masks decide where objects can appear. **Masks Affect Painted** (on to start with) applies them to painted objects too.

| Mask | What it does |
|---|---|
| **Proximity** | Distance to other objects. Add rules with **Add Selected Actors** or **Add Blisk Layer**. |
| **Landscape Layer** | Only where the picked paint layers of the landscape are painted. |
| **Slope** | An **Angle** range (0 is flat ground, 90 a wall), with **Fade at Steep End** and **Fade at Flat End**. A new Scatter layer has it on, from 0 to 80 degrees, so that a floor that is a box gets objects on its top only. For a wall, switch it off. |
| **Height** | A height **Range**, with **Fade at Top** and **Fade at Bottom**. With **Relative** on, 0 is the lowest ground and 1 the highest. |
| **Surface Borders** | **Away from Edges** or **Near Edges** of the surfaces' open borders. Only for layers with surfaces. |
| **Noise** | Natural patches: **Patch Size**, **Breakup**, **Softness**, **Stretch**, **Direction**, **Warp** and more. |
| **Image** | Only where an image is light: **Texture**, **Channel**, **Threshold**, **Softness**, **Invert**, **Border Is an Edge**, **Ignore Gaps Up To**. |
| **Clumps** | Tight groups with gaps between them: **Clump Spacing**, **Clump Radius**, **Softness**. |

A **Proximity** rule has a **Mode**:

- **Exclude**: no objects within **Distance**.
- **Keep Near**: objects only within **Distance**.
- **Keep Inside** and **Exclude Inside**: seen from above, inside or outside the footprint of the chosen objects. A plot closed in all around by them (a fence) counts as inside.

**Min Distance** turns a distance rule into a band. **Measure From** is **Shape** (the real surface and spline), **Bounds** or **Pivot**. A Blisk layer in the list counts object by object; its **Footprint** (for example 0.2) measures from the trunks instead of the crowns. Two layers cannot measure from each other.

**Mask**, beside the layer's name, previews a mask on the ground: **All Rules** (green where objects can appear, red where a rule removes them), **Noise**, **Image Mask**, **Scale from Image**, **Zones** and **Edge Band**.

### Edge & Size

**Edge Trim** is described below. On Paint and Path layers this section is called **Cut Out Objects**.

**Size**:

- **Match Sizes**: makes all objects as big as the **Average**, the **Largest**, the **Smallest** or a set **Size** first.
- **Min Width**, **Max Width**: width as a share of the height (with Uniform Scaling).
- **Scale Sort**, **Scale Sort Dither**: the biggest sizes go to the biggest assets.
- **Shrink Near Masks**: objects get smaller next to the spots that a rule removed.
- **Scale Near Objects**: smaller or bigger close to chosen actors.
- **Fit Inside Edges**: squeezes objects sideways so they do not cross an edge, and removes those that would get too thin (**Remove Below**). It changes no material, so it works for meshes and Blueprints. **Footprint Shape** is **Round** or **Box**.
- **Scale from Image**: brighter pixels give taller objects, as real heights or between Min and Max Scale. **Invert** gives the tallest objects where the image is dark. With Between Min and Max Scale, make **Min Scale** smaller than **Max Scale**: a new layer starts with 1 and 1, and then the image changes nothing.

### Zones

Zones split one Scatter layer by a colour map: a planting plan, or a built-in zone map. Each zone has its own assets and density, for example lawn, flowers and gravel.

- Switch **Zones** on, pick the **Map** and the **Number of Zones** (1 to 10). Zone 1 is the largest.
- **Blend** mixes neighbouring zones at their borders.
- Each zone has **Name**, **Density**, and an optional grey **Pattern** with **Threshold**, **Softness** and **Invert**.
- The zone buttons above the tiles (**All**, then one for each zone) show one zone's assets and mark it on the ground. Assets you drop while one is shown go into that zone. Right-click a button for **Rename Zone...** and **Split Zone into Own Layer**.
- If you lower the number of zones, Blisk asks where the assets of the lost zones should go.

### Output

Buttons:

- **Regenerate**: reads the surfaces again and rebuilds every object.
- **Bake** and **Release Actors**: see Sharing and packaging.
- **Update All Cells** (World Partition only).
- **Clear Painted** (Paint layers).
- **Reset Edits** and **Drop Edits to Ground**.
- **Save as Preset...**

Settings:

| Setting | What it does |
|---|---|
| **Instance Type** | **HISM** (best for many objects) or **ISM**. |
| **Cull Start Distance**, **Cull End Distance** | Objects fade out and are hidden far from the camera. 0 is off. |
| **Enable Collision** | Off to start with. On costs performance. |
| **Cast Shadow**, **Receive Decals** | As named. |
| **Wind Distance**, **Shadows Ignore Wind** | Save performance with materials that use Blisk Wind. |
| **Max Spawned Actors** | The limit for Blueprints and decal actors. |
| **Split Output into Cells**, **Cell Size** | See Large worlds. |
| **Auto Update** | On: the layer updates by itself. |
| **Locked** | The same as the lock in the Layers list. |

Below them, **Stats** shows the number of objects, the time of the last update and the layer's status text.

## Images and patterns

The **Image** mask, **Zones** and **Scale from Image** read a texture that lies on the ground. The **Patterns** button beside a texture offers 50 built-in ones, and all of them repeat without a visible seam:

- **Shapes**: mostly black and white, for masks, for example patches, spots, stripes and leaves.
- **Soft greys**: many greys, for sizes and density, for example hills, clouds and domes.
- **Zone maps**: 2 to 8 colours, for example drifts, beds with an edge, stone rows and bands.

**Invert** swaps dark and bright (Image mask, a zone's pattern and Scale from Image).

**Placement** says where the image lies:

- **Fit to Layer**: stretched over the layer.
- **World Position**: at **Origin** with a **Size**, for example a map that matches your terrain. **Tile** repeats it.
- **Fit to Actor**: over a landscape or terrain mesh. **Alignment** is **Pixels on Vertices** or **Corners on Corners**.
- **Repeat**: every **Repeat Every** metres or centimetres over the ground, turned by **Turn**. **Stretch** makes each copy longer or shorter along its own X and Y.

**Cell Blending** (with **Repeat**) hides the repeat: the image lies in random cells, each turned and moved its own way. **Cell Size** sets how big they are and **Cell Edge Blend** how far they blend into each other. Set **Cell Random Turn** to 0 for patterns with a direction, such as streaks. In zone maps the cells meet at a sharp border, which the zones' **Blend** softens.

Seen from above, the image's left edge is at the smallest X and its top edge at the smallest Y. **Rotate 90**, **Flip X**, **Flip Y** and **Shift** (under the advanced arrow) correct the position. For real heights, use a 16-bit PNG or an EXR.

## Edge Trim

Edge Trim cuts meshes cleanly, pixel by pixel, at an edge: grass at a paving, a lawn around stepping stones. It cuts static mesh assets, not Blueprints or decals.

Click **Switch On**. **Switch Off** takes the cut away again.

**Mode** (Scatter layers; the names follow what the layer has):

- **Trim to Surface**, **Trim to Outline** or **Trim to Outline and Surfaces**: cut at the borders of mesh surfaces, at the outline, and at exclude areas.
- **Cut Out Objects**: cut away where the chosen objects are, seen from above.
- Both together.

Paint and Path layers only cut out objects. **Trim at Outline** off lets objects reach past the outline and cuts at the surfaces only. **Edge Offset** above 0 lets objects reach past the edge; below 0 they stop short. **Pixel Size** (2 cm to start with) and **Max Resolution** (4096 to start with) set the detail of the cut.

### What it does to your materials

- Switch On adds a small cutting step to the master materials of the layer's meshes. The panel names them before you click. Other objects that use them look the same as before.
- An opaque material becomes masked. It renders a little slower, also on Nanite meshes.
- A material from a plugin, from Unreal Engine itself or from Blisk's shared materials is not changed. Blisk makes a copy in `/Game/Blisk/EdgeTrim/Materials` and trims the copy.
- Save your project after you switch it on or off.
- **Switch Off** removes the step exactly, unless another trimmed layer uses the material. **Clean Up Materials** finds materials that still have the step although no layer in this level uses it, and offers to restore them.

The cut is stored as a texture in `/Game/Blisk/EdgeTrim`.

### Limits

- Translucent materials, and materials that are not normal surface materials, cannot be trimmed.
- A read-only material, or one that is open in the Material Editor, may have to be made writable or closed first.
- The borders of a landscape are not trimmed. With a landscape among the surfaces, the borders of the mesh surfaces are not trimmed either.
- A Packed Level Blueprint of a trimmed layer shows its objects without the cut.

## Presets

A preset is a layer's assets and settings. Twelve come with Blisk Scatter:

| Preset | What you get |
|---|---|
| **Lawn** | Short grass patches. |
| **Lawn Edge** | Small grass clumps set close, for the border of a lawn. |
| **3D Grass** | Very dense single grass sprigs, also on upright faces. Use it on small areas. |
| **Meadow** | Meadow patches with some tall grass. |
| **Wild Grass** | Tall, medium and short wild grass in zones. |
| **Wildflowers** | Flowers and grass in patches and zones. |
| **Flower Bed** | Mixed plants in zones, fitted inside the edges. |
| **Forest** | Trees inside, bushes along the edges. |
| **Trees & Rocks** | Trees, bushes and rocks. |
| **Street Trees** | Trees in rows inside an outline that you draw, or one row along a spline with the **Path** tool. |
| **Car Park** | Cars in rows inside an outline that you draw. |
| **Picket Fence** | Fence panels along a spline, with a post at the start and a gate at the end. |

A preset sets assets and settings. The tool you have on, or the layer, decides where they go. Except 3D Grass and Picket Fence, they have the **Slope** mask on, so that a floor that is a box gets objects on its top only. Three presets bring their own tool: **Picket Fence** starts a Path layer, **Car Park** and **Street Trees** start an outline.

- **Start a layer**: click a preset in the panel, or **+ Layer > From a Preset**. It covers the meshes and landscapes you selected; with nothing selected, you draw an outline (with the **Path** tool on a spline; with the **Paint** tool on you paint).
- **Change a layer**: right-click it > **Apply Preset**. Surfaces, outlines and painted objects stay.
- **Your own**: right-click a layer > **Save as Preset...**. It is saved in `Documents\Blisk\Presets` and is there in every project. Surfaces, outlines, painted objects and references to level objects are not saved.
- Right-click a preset tile to set a picture; your own presets can also be renamed and deleted. **Show in Explorer** opens the folder.

**Sample assets.** When you use a preset, in a level or on a material, the sample assets it uses are copied into your project, into `/Game/Blisk/Scatter/Samples`, and saved. You can change the copies as you like.

A preset of yours that uses assets of another project needs them in the project where you use it. Without them, those assets are left out and Blisk names them (with Blisk Library, it gets them from your Library).

## Scatter on a material

A material can scatter objects by itself: wherever it is used on a mesh or a landscape, Blisk keeps a layer on those faces.

- In the Content Browser: right-click a material > **Scatter on Material** > a preset.
- From a layer: right-click it > **Attach to Material**.
- Or **+ Layer > Scatter on Material...**.

Save the material: the settings are stored in it, so they work for everyone who opens the project with Blisk Scatter. Instances made from the material do the same. Materials of plugins and of Unreal Engine are not changed; use a copy in your project.

The layer is named after the preset, with "(material)". It follows where the material is used: assign or remove the material, and the objects come or go. You can change the layer's settings like any other.

To stop: **Stop Scattering on Material** (the Content Browser menu, the layer's right-click menu or the bin in the **Material** box). Deleting the layer stops it too. A layer with painted or edited objects, or a locked one, is kept as an ordinary layer when you stop from the material.

The sample ground materials `MI_BliskGround_Lawn`, `MI_BliskGround_Meadow` and `MI_BliskGround_Gravel` scatter on their own. To see them in the Content Browser, switch on **Show Plugin Content**.

## Blisk Wind

The sample grass moves in the wind. To set the wind of a level, add a **Blisk Wind** actor from **Place Actors** (search for it). Turn it: the arrow is the wind direction. It has **Wind** (on or off), **Strength**, **Gustiness**, **Gust Size** and **Gust Speed**. Without the actor there is a light breeze. **Wind** off stops all movement of Blisk's objects, which is faster, for example for still renders.

## Large worlds and World Partition

- **Split Output into Cells** holds the layer's meshes and decals in one actor for each square of **Cell Size** (128 m to start with). Only squares that changed are rewritten, so painting stays quick on large layers.
- In **World Partition** levels this is always on, and each cell loads and unloads by itself. **Runtime Grid** and **HLOD Layer** say how the cells and placed Blueprints load and look from far away.
- A layer updates only the cells whose area is loaded. **Update All Cells** loads the layer's whole area and updates every cell. You can unload the region again after you save.
- For speed: larger **Spacing** where nobody looks closely, **Cull End Distance** for grass, **Wind Distance**, meshes instead of Blueprints, and Nanite meshes.
- **Max Count** (200 000 to start with) is a safety limit for one layer. The panel says when a layer reaches it.

## The showcase level

**Blisk > Open Showcase Level** opens a level with small example gardens in three rows (**PLACE**, **CONTROL**, **REFINE**) and the presets. Click a garden's layer in the panel to see how it is set up. The level is part of the plugin: to keep changes, save it under a new name in your project.

## Sharing and packaging

### On a computer without Blisk Scatter

The layers need the plugin. Without it, Unreal cannot load them, and the objects they draw are missing. Do not save the level there. Keep Blisk Scatter on for everyone who works on the project, or bake the layers first.

### Bake

**Bake** (tab **Output**) replaces a layer with plain Unreal Engine actors:

- all its mesh objects in one actor named `<layer>_Baked`, with one instanced mesh component for each mesh (or for each mesh and cell);
- each decal component as a Decal Actor;
- Blueprints and decal actors stay where they are, as ordinary actors;
- the layer and its output cells are removed.

After that you cannot change the objects with Blisk. Undo brings the layer back. Bake first updates the layer (a locked layer is baked as it is). In World Partition, the whole area must be loaded (**Update All Cells**), and the baked meshes are one actor, not cells.

Some things still use files of the plugin after Bake, so keep the plugin on if your level has them:

- materials with the Edge Trim cutting step;
- the sample grass materials (wind), also the copies in your project;
- the **Blisk Wind** actor;
- materials with Scatter on Material, and sample assets that were not copied into your project.

### Release Actors

**Release Actors** hands the placed Blueprints and decal actors to the level as ordinary actors, which you can edit one by one. The layer stops placing those assets (their **Enabled** is switched off). Meshes stay in the layer. A locked layer must be unlocked first. In World Partition, the whole area must be loaded.

### Packaged games

A packaged game keeps the objects, not the layers' editing data. Leave Blisk Scatter switched on in the project: it has a small runtime part that the game needs. You cannot change layers in the game.

## AI agents (Experimental)

An AI agent of your own, one that can use MCP servers, can work with Blisk Scatter in your open project: it looks at the level, makes and changes layers, draws splines, makes flat ground and takes pictures of the level. This is off until you switch it on, for each project.

1. **Blisk > Blisk Settings...**, then **AI agents (Experimental)** in the list on the left.
2. Switch on **Let AI agents use Blisk in this project**.
3. Follow the page. If Unreal's plugin is off, **Switch On and Restart** switches on **Unreal MCP** and **EditorToolset**, two plugins that come with Unreal Engine, in this project. Then start the server, write the set-up file for your agent (**Write Set-up File**), and copy a first prompt. An agent that is not in the list can add the server's address as an HTTP server.

While an agent works, a message shows each step, with **Pause** and **Undo Last Change**. Ctrl+Z works too. Wind, zones and Edge Trim are yours to set.

Unreal may run its server also while this switch is off: agents can then use Unreal's own tools, but not Blisk's. The page shows that, with **Stop**.

The server has no password: while it runs, every program on your computer can use it. Agents can change your level and project, with Blisk's tools and with Unreal's own. Save first, and stop the server when you do not need it. See [Privacy](Privacy.md) for what an agent reads.

## Settings of the plugin

**Blisk > Blisk Settings...** opens one window with the settings of all your Blisk products. The gear menu of the Scatter panel has it too. The settings of Blisk Scatter are on the page **Brush and splines** (the same are in **Edit > Editor Preferences > Plugins > Blisk Scatter**). Changes apply right away.

- **Brush Opacity**: how see-through the brush sphere is.
- **Spline Look**: **Blisk** (thick, with round points) or **Simple** (thin, like the engine's own splines). When hundreds of splines are in view, Blisk draws their points as small squares, so that the viewport stays fast.

Blisk Scatter adds nothing to the Project Settings.

## Known limits

- A Packed Level Blueprint of a layer with Edge Trim shows its objects without the cut.
- A locked layer that is copied in a partly loaded World Partition level gets only the loaded squares.
- A spawned actor (a Blueprint or decal actor) that you delete with the **Delete** key comes back at the next update. Use the **Edit** tool or **Erase**.
- The border of an area that Proximity treats as closed in can be off by up to one grid cell.
- Nanite meshes are measured from their fallback mesh in Proximity masks.
- Two outlines that share exactly the same edge leave a small gap.
- Mirrored copies of a mesh without Nanite are drawn inside out.

## Troubleshooting

The panel shows these messages above the layer's settings.

| Message | What to do |
|---|---|
| **No assets yet** | Drop assets on the tiles. |
| **Draw the outline** | Press **Draw** and click points around the area. |
| **Draw the spline** | Click points on the ground with the **Path** tool. |
| **No surfaces to cover** | Select meshes or a landscape and press **+** in **Surfaces**, or draw an outline. |
| **Nothing below the outline** | Only surfaces with collision count. Give the ground collision. |
| **None of the layer's surfaces is inside the outline** | Move the outline, or add the right surface. |
| **The Slope mask leaves out these surfaces** | They are too steep, for example a wall. Switch off **Masks > Slope**, or raise its **Angle**. |
| **Hit Max Count** | Raise **Max Count** (under **More settings**) or increase **Spacing**. |
| **Surfaces too dense; triangle cap reached** | Use fewer or simpler surfaces. |
| **This layer is locked** | Unlock it in the Layers list. |
| **Waiting for meshes to finish building** | Wait. The layer fills when Unreal is ready. |
| **Objects were not placed: Max Spawned Actors** | Raise **Max Spawned Actors** (tab **Output**). |
| **Many Blueprint objects slow the editor down** | Use meshes where you can. |
| **Cells ... keep their objects in place** | Click **Update All Cells**. |
| **... also keeps away from this layer** | Two layers measure from each other. Remove one of the two rules. |
| **Hand edits lost their object** | The fill changed. Undo, or lock the layer after you edit. |
| **Image Mask / Scale from Image / Zones: pick ...** | Pick the texture, zone map or actor that the message names. |
| **Zones: some assets are set to a zone the layer does not have** | Right-click the tile > **Zone**. |

Edge Trim shows its own messages in its section, for example **add objects to cut out** or **nothing to trim to**, and names a material that cannot be trimmed.

Other cases:

- **Objects float or sink**: set **Pivot Mode** to **Bounds Bottom**.
- **Objects also stand on the sides or the underside** of a surface that is a closed box: switch on **Masks > Slope**, for example 0 to 60 degrees.
- **A wall stays empty**, or gets objects on its top edge only: switch off **Masks > Slope** (a new Scatter layer has it on).
- **The brush does nothing**: check that the layer is unlocked, that at least one asset is ticked to paint with, that the **Filters** allow the surface, and that no mask removes the spot. On a wall, use a **Paint** layer, or switch off **Masks > Slope**.
- **Nothing changes**: check **Auto Update** and **Locked** (tab **Output**).

## Keyboard and mouse

| Input | What it does |
|---|---|
| **Esc** | Ends the drawing; again, turns the tool off. In Edit, first lets go of the picked objects. |
| **Enter** | Finishes drawing (an outline closes). |
| **Backspace** | While drawing: removes the last point. |
| Click the first point | Closes an outline or spline. |
| Drag, **Alt**-drag, **Delete** on a spline point | Moves it, adds a point, removes it. |
| **Shift** with the brush | Paint layer: the other action. Scatter layer: takes back what that brush did. |
| **[** and **]** | Smaller or larger brush. |
| **Shift**-click, **Ctrl**-click (Edit) | Adds, or adds and removes, objects. |
| **W**, **E**, **R** (Edit) | Move, turn, scale. |
| **Delete** (Edit) | Deletes the picked objects. |
| Double-click a layer's name | Renames it. |
| Right-click a layer or a tile | Its menu. |
| **Delete** in a panel list | Takes the picked rows off the layer. |

## Support

Report bugs and ask for features in [Issues](https://github.com/pbrgle1/BliskScatter-docs/issues). Put into a report:

- your Unreal Engine version and the Blisk Scatter version (**Edit > Plugins**);
- what you did, what you expected and what happened;
- the layer's status text (tab **Output**, **Stats**);
- the lines with `LogBlisk` from the Output Log (**Window > Output Log**), or the log file `Saved/Logs/<YourProject>.log`;
- a picture, if it helps.

Check logs and pictures for private information before you attach them: the issues are public.
