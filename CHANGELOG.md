# Changelog

## Unreleased

### New
- **Box generator.** A rounded box with a lid, in one file. Set the inside width, depth and height, the wall and floor thickness and the corner rounding. The lid carries the art (picture, text or both), inlaid and printed face down; a lip under it fits inside the box's opening, with an adjustable clearance (0.25 mm by default). The box prints open side up in the base filament, beside the lid. Neither needs supports. The box and a plain lid show as soon as you pick Box, so art is optional.

## 2.2.0

### New
- **Paint a model: more art.** Add more pictures and text areas under *More art*, each in its own spot: on any side, wrapped round, or exactly where you click the model. Each has its own width, position, rotation and turn, its colors go into the filament slots like the main art's, and later items paint over earlier ones where they overlap (reorder them with the arrow).
- **Paint a model: text where you click.** The main text's position has a new choice, *Where I click (on the model)*, with its own width and rotation, so the text can sit anywhere on the model instead of next to the picture.

## 2.1.0

### New
- **Background patterns** for every flat generator (keychain, magnet, coaster, bookmark, flat model, dust cover, soap holder plate, sign): wood grain, stripes, grid, checkerboard, polka dots, honeycomb, bricks, waves or chevron over the open face around the art, flush with the surface in their own filament. Set the spacing, line width and angle; wood grain has knots and a Shuffle button for a new grain.
- **Sign** generator: a wall sign, 240 × 140 × 6 mm with 10 mm rounded corners by default, and any width, height and corner rounding you like. Hangers: keyholes on the back (two near the top corners, or one in the middle), a rounded loop above the top edge for a nail, hook or ribbon (hole and loop width adjustable), or none: a 9 mm hole for the screw head and a slot running up from it, over a channel with an angled end so it prints face down without supports. Add a picture, text, or both; text alone works too, and the text box now takes up to 160 characters over several lines.
- **Soap holder plate** generator: front plates for the hand soap holder. The plate is always the print-tested blank plate (68 × 126 mm on the front, 71 mm across the back, 3 mm thick, with angled sides that slide into the holder's rails), with the art inlaid into its front face. The art never goes past the plate; size and move it with the art controls. Prints face down, no supports.
- The rail holder (76 × 60 × 129 mm, for a bottle about 70 × 51 mm and 126 mm tall up to the cap) and a blank plate are one-click STL downloads. Both are the print-tested versions.
- **Base filament dropdown:** the base can be set to *Same as* any color already in the model (one less filament to load), or to any other filament, without relying on the automatic pick.

### Fixed
- **Paint a model:** an art color set to the model's own filament slot is left unpainted. Painted with the same filament, Orca still outlined it as a separate region on every layer, leaving a ragged border and squiggly loops around the art, worst on a face-down first layer.

## 2.0.1

### New
- **Through the base** (flat generators: keychain, magnet, coaster, bookmark, flat model, dust cover): tick it on a color and the body under that color is printed in that color all the way down, so a tree's trunk can be brown, its branches green and its star yellow right through. Small details on top (ornaments) take the color around them underneath, and everything else keeps the base filament. It shows when the color depth is less than the thickness.

### Fixed
- Raising *Smooth edges* no longer pulls the colors in from the edge, which left a lower ledge of the base showing around the outside.
- No more slivers of base filament where two colors meet at the outline (a star's points on a tree top, for example); small notches closed by *Fill gaps* between two colors take the color beside them.

## 2.0.0

### New: Paint a model
- Load your own STL or 3MF and paint the art onto it. The shape is left alone; the art is saved as Orca color painting on your filament slots, so it slices like hand painting and can be touched up with Orca's color painting tool.
- **Straight on** projects the art onto one side: front, back, left, right, top, or the direction the 3D view is facing.
- **Wrap around** wraps the art round mugs, cups, cans and vases like a label. It fits the round body (ignoring handles and spouts) and is chosen automatically for round models.
- Model scale (%) or an exact height, and the art keeps its place as the model grows or shrinks.
- **Lay on face**, like the slicer's: press it and click a face in the 3D view, and the model turns so that face sits flat on the plate. *Reset orientation* puts it back as loaded.
- Art width, position, rotation, turn around the model, the steepest surface to paint, and the finest detail.
- Anything hidden behind another part of the model stays unpainted.
- Drop an STL or 3MF on the image box and it opens in Paint a model.
- Adding an image only adds the art's colors; the model keeps its own filament (light grey until you pick one).
- Text added to the art never resizes or moves the picture: *Art width* is the picture's own width, and the picture stays centred where you put it while the text grows or shrinks beside it.
- **Text only**: paint just a name or message (straight, or curved along the top or bottom) without any image. Set its size with the text width.
- **Click to place**: press *Click the model to place the art*, then click the spot in the 3D view. Straight on, the art is painted facing that surface, upright as the 3D view shows it, so *Move art up* and *sideways* follow the screen; wrapped, the click sets how far round and how high it sits.

### Other changes
- Undo and redo cover *Lay on face* and *Click to place*.
- OrcaSlicer plugin: the generator page is stored as plain, readable text instead of a compressed blob, and unused link-opening code is gone.
- Text can now go to the **right** or **left** of the art, centred on its height, in every generator.
- Colors that share a name get told apart by shade: *Blue (darker)* and *Blue (lighter)*, or numbered darkest to lightest when there are more, in the color list and the filament slots.
- Tested on a 1-million-triangle model: paints in about 20 seconds and sends to Orca with the painting intact.
- One version number everywhere: the web app (shown next to the title), the OrcaSlicer plugin and the Windows app are all 2.0.0.

## 1.8.1
- The minimum line width no longer puts round knobs on the corners and ends of letters.

## 1.8.0
- Joystick dust cover generator: 41.5 mm disc with a 9 mm center hole, 1 mm thick, printed face down. Thickness can go down to 0.6 mm.

## 1.7.3
- Small prints (keychains, flat models) keep fine details such as eyes and claws instead of merging them into the outline.

## 1.7.2
- Every piece of the art is kept, not only the largest; tiny images are enlarged cleanly.
- New icon: a picture turning into a layered multicolor print.

## 1.7.0
- First public release: trinket tray, coin & token, keychain, magnet, coaster, bookmark, cookie cutter and flat model generators; OrcaSlicer plugin; Windows app.
