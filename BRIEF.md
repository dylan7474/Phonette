I'm starting a new project in this repo: an Art Deco "cathedral fan" radio front panel, made from laser-cut walnut and 3D-printed parts. It is based on my earlier project Phonosphere, a fully printed 1930s cathedral radio, which is cloned at ../Phonosphere. The concept image is at concept/gemini_concept.jpg. Gemini made it, so treat it as a mood board for the look and the layer stack, not as a spec: its text contradicts itself in places (listed below).

Read ../Phonosphere first: README.md, cad/README.md, cad/DESIGN_RULES.md, cad/FIXINGS.md, and look at how phonosphere.scad, gate.py, check_fit.py, check_fixings.py, the A1 print profiles and wiring/make_wiring.py work. Then, before writing any files, ask me the open questions below and show me your plan.

## The design (from the concept)

- Panel about 290 W x 175 H mm, R3 outer corners, about 12 mm deep without the knobs.
- Left: a stepped cathedral arch speaker opening, about 145 x 135 mm, filled with a laser-cut walnut fan or palmette fretwork (central pier, tiered chevrons, curved fan blades rising from a bottom-centre hub).
- Right: a stepped control bay, about 50 x 135 mm, with two knobs 45 mm apart vertically, centred on the bay.
- Layers, front to back:
  - A: knobs, printed: 28 mm, two-tier, fluted (24 ribs), metallic inset top with an indicator line, on 36 mm stepped escutcheon rings.
  - B: control overlay, 3 mm walnut, laser cut and engraved (stepped deco border, labels, corner motifs, two shaft holes).
  - C: bezels, printed: a 3-tier stepped arch bezel and a matching control-bay border with 45-degree notched corners. Steps about 2.5 mm wide x 1.5 mm high. The outer tier overlaps the faceplate to hide the cut edge; the inner tier holds the fretwork.
  - D: fretwork, 3 mm walnut, laser cut.
  - E: main faceplate, 6 mm walnut ply, laser cut.
  - F: amber/gold acoustic cloth.
  - G: printed rear baffle and mounting frame. It clamps the cloth and fretwork, holds the speaker, and is located by pins in the back of E.

## Contradictions in the concept that SPEC.md must settle

- Is 145 x 135 the hole in the faceplate or the opening you see? The bezel takes about 8-10 mm per side.
- The control bay's exact position (the drawing and the text disagree).
- Whether E has a rectangular cutout for the control bay (the text) or two round holes (the drawing).
- Minimum fretwork web: 3 mm or 3.5 mm. Prove it with a laser test.
- Threaded inserts cannot be melted into wood. Put them in the printed parts (C, G), or use wood inserts or self-tappers.
- The 12 mm depth covers only the front layers. The speaker and its baffle sit behind them.
- The concept labels the knobs TUNING and VOLUME. Phonosphere has volume plus a 6-way preset selector.

## Open questions: ask me these first

1. What goes behind the panel: a new cabinet (laser-cut or printed), an existing box, or nothing? This decides the sound. Phonosphere's priority was great sound, from a Visaton FR 10 in a sealed, ported pod of about 5.9 L. A panel with no enclosure behind it will have no bass.
2. What does the second knob do: the 6-way preset selector (as in Phonosphere, so SleepRadioPi-OS already supports it) or a rotary encoder?
3. The 145 x 135 question above.
4. My laser's model, power and bed size, so we know what it can cut in 6 mm walnut, and its kerf.
5. The project's name.

## Carry over from Phonosphere (copy and adapt; don't copy its history or its shell and pod parts)

- Electronics and software: Raspberry Pi 3 running SleepRadioPi-OS, a MAX98357A amp with SD on GPIO16 only (never 5 V) for click-free muting, and GAIN tied to 5 V with no floating wire. The new radio will need its own hardware profile next to "cathedral" (no VU meter or grille light unless I add them).
- The proven numbers in DESIGN_RULES.md, marked as proven with their dates: volume knob D-bore 6.15 with a 4.65 flat (EC11), selector crush-rib bore 6.5 / tips 5.7, selector keyed plate, M3 self-tappers into 5 mm pilots, pins 3.15 in 3.3 holes, A1 bores printing about 0.2 mm small, print at 0.20 mm for anything that grips a shaft.
- The toolchain: overhang checks (gate.py), fit and fixings checks, the A1 profiles, the wiring diagram generator, and the picture assembly guide later.

## What to build (once I've answered)

1. CLAUDE.md, your standing instructions for this repo:
   - What the project is.
   - The model is the single source of truth: one parametric OpenSCAD file produces the laser DXFs (cut and engrave on separate layers or colours) and the print STLs. Never edit the outputs by hand.
   - The printer (Bambu A1, 256 mm bed) and the laser, with what each is known to do.
   - The rules: every new interface gets a test coupon before the full part; nothing counts as proven until it has been printed or cut and measured; record results with dates in DESIGN_RULES.md; run the checks before every release.
2. SPEC.md: the design above with every contradiction settled from my answers.
3. DESIGN_RULES.md: the carried-over proven values, plus an "untested" table for the new interfaces (wood-to-PLA press fit, laser kerf, fretwork web width, bezel channel fit, cloth clamp).
4. panel.scad: parametric, with a `part` switch for each layer and a script to export every DXF and STL.
5. A first test piece: a strip about 60 mm long through the arch edge, with the faceplate, bezel tiers, fretwork slot and cloth rebate. It proves the laser cut and the wood-to-PLA fits before a full walnut sheet is used.
6. A README with a render of the panel.

Keep it simple: get the test strip right before modelling the whole panel. Commit in small steps with clear messages.
