# Construction

How each piece is built, and the sizes nobody has confirmed yet.

## Rod shelf

- Chrome optical shaft posts stand in flange couplings (feet).
- Bottom sheet rests on the flanges, posts pass through holes, shaft collars lock it.
- Each upper shelf: a 90° cross clamp per post under the sheet holds a depth crossbar;
  a cross clamp per post over the sheet holds a width rail front and back.
- If the acrylic would sag more than span / 250, middle columns are added.

## Coffee table

Design brief: [designs/coffee-table.md](designs/coffee-table.md).

- Four 1" 10-series T-slot legs on levelling mounts, with a ring of rails flush with the leg
  tops and another flush with the leg ends, all fitted between the legs.
- One corner bracket (McMaster 47065T236) per rail end, centred: under the top rails, on
  top of the bottom rails. None on the inner faces of the top rails, where the pan folds down.
- The top is a 1/16" stainless steel pan, bent to order with its edges folded down 0.875".
  It drops into the opening between the top rails and is screwed to their inner slots
  through the folds, one 1/4"-20 screw and drop-in T-nut per 300 mm of each side.
- Optional middle rail under the pan, parallel to the longer sides and flush with the top
  rails, with a bracket each side at both ends; the two folds it meets get a 3" notch, and the pan
  rests on it, 1/16" above the top rails.
- Warns when the table is taller than 1.5 × its narrower side.

## Clamp lamp

Design brief: [designs/clamp-lamp.md](designs/clamp-lamp.md). Idea: [#2](https://github.com/open-source-furniture/open-source-modular-furniture/issues/2).

- Four Ø6 rod legs on feet, with a square frame of four rails near the bottom and another at
  the top. Every rail end is clamped to a leg with a 90° cross clamp: 8 per frame.
- At each corner the width rail sits one clamp above the depth rail. Rails sit outside the
  legs.
- The shade is one sheet of paper or paper board wrapped round the four legs, outside them and
  touching, pulled tight and glued at one seam (a 10 mm overlap). Its edges stop 15 mm
  clear of the horizontal rods, top and bottom, so it touches none of them.
- One diagonal rod joins two opposite legs inside the bottom frame, a clamp on each, above the bottom rails (18
  clamps in all). Two SK6 shaft supports (sourcing map, 6 mm bore) slide onto it upside down, 50
  mm apart, and the rechargeable light is glued on top of their flat bases, shining up into the
  shade.
- The paper height and the leg height are separate settings; the whole lamp height follows: leg height plus paper height plus 60 mm (2 × the paper's 15 mm clear gap from the rods and the clamp's height). A Light on / off switch above the 3D view fades the light on and off, with the paper glowing warm (the PDF always shows it off). The paper starts below the underside of the light, so the light stays hidden from the side. The rail overhang past the clamps and the legs' stick-out above the top frame are settings too; the paper's clear gap from the rods is fixed at 15 mm.
- Warns when the shade is shorter than the 100 mm light.

## Assumptions to verify

- Flange (`FLANGES`) and cross clamp (`CLAMPS`) sizes come from Temu listing images
  (2026-10-24). Clamp length and some flange plate diameters were not shown; measure
  real parts and update.
- Clamps on that listing only go to 10 mm bore, so rods are limited to Ø6, 8, 10.
- Sag check treats fluted acrylic as solid sheet of the same thickness; fluted is stiffer
  along the flutes, weaker across.
- Coffee table: the height the levelling mount adds (taken as 1", like the desk), the
  largest pan the sheet metal shop can bend, and the drop-in T-nut listing (McMaster
  6000N501, page not read). There is no pan flex warning yet; see the design brief.

- Clamp lamp: the cross clamp (Generic 6x6, Amazon UK B0HFZRMNVT) has no body size on its
  listing, so the model borrows the Rod shelf's estimate for a Ø6 clamp. The feet are not
  chosen (drawn as the Rod shelf's Ø6 flange coupling). The 10 mm rail overhang and 20 mm
  leg stick-out come from the designer's photo. The SK6 supports' listing gives only the 6 mm bore, the Ø5.5 mounting hole and the 20 mm hole centre height; the base size in the model (32 × 21 × 6 mm) is an estimate, and so is the 50 mm gap between the two. The light is drawn as a Ø100 mm round disc (the listing's 10 cm width read as the diameter; to measure). Its battery and run time are not on its listing. The 10 mm glued overlap of the paper is a guess. The ranges and the 100 mm default leg height were proposed, not measured.
