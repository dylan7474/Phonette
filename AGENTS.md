# AGENTS.md: Phonette (PARKED, resume later)

Phonette is the next radio after [Phonosphere V2](https://github.com/dylan7474/Phonosphere-V2): a wide 1930s **art deco
table radio**, about 290 x 175 mm across the front, with an arched "cathedral fan" fretwork grille on the left and a
stepped control bay on the right. The look comes from [concept/gemini_concept.jpg](concept/gemini_concept.jpg), an AI
mood board (not a spec); the first brief is [BRIEF.md](BRIEF.md).

**Status (2026-12-11): parked by the owner before any design work.** Nothing is modelled yet. When resuming: read this
file, ask the open questions below, show the plan, and wait for a go-ahead before writing design files.

## Decided (owner, 2026-12-11)

- **Name:** Phonette. **Repo:** public from the start, CC BY-NC-SA 4.0 ([LICENSE](LICENSE)).
- **Materials:** wood wherever possible, 3D printing where it fits. Walnut ply for what shows, mixed with the basswood
  ply already in stock.
- **Same electronics as Phonosphere:** Raspberry Pi 3 running [SleepRadioPi-OS](https://github.com/dylan7474/SleepRadioPi-OS),
  MAX98357A amplifier, **two knobs as Phonosphere**: EC11 volume encoder (push to pause) and the 6-way preset selector.
  It will need its own hardware profile in SleepRadioPi-OS.
- **Built round the same speaker** as Phonosphere: Visaton FR 10 (4", 4 ohm).
- **Machines:** xTool M2 laser (bed about 426 x 312 mm; kerf 0.10 mm proven in 2.7 mm basswood ply) and a Bambu A1
  (256 mm bed, two colours; flush two-colour lettering proven on Phonosphere V2).

## Open questions (ask these first when resuming)

1. **Walnut ply:** its real thickness (measure with calipers: Phonosphere's "3 mm" basswood measured 2.7) and sheet
   size (A4 or A3). Can the M2 cut 6 mm walnut, or stay with one sheet of about 3 mm?
2. **The cabinet behind the panel:** confirm a laser-cut ply box (walnut where it shows, basswood inside and the back)
   with printed corner blocks for the screws. Its size decides the sound: about 290 x 175 x 150 mm gives roughly
   5-6 litres; work out sealed vs ported from the FR 10's published figures before choosing.
3. **Size:** keep about 290 x 175 mm, or size the front round the speaker and the box volume?
4. **The concept's contradictions** (SPEC.md must settle them):
   - Is 145 x 135 mm the hole in the front or the opening you see (the bezel takes about 8-10 mm a side)?
   - The control bay's exact position (drawing and text disagree).
   - Rectangular cut-out for the control bay, or two round holes?
   - Minimum fretwork web: 3 or 3.5 mm (prove with a laser test).
   - "TUNING" on the concept: the second knob is the 6-way selector, so it is labelled 1-6.

## Lessons carried over from Phonosphere V2 (apply from the start)

- **One front sheet, no laminating:** cut the fretwork straight into the front; add thickness only locally (glued
  mouldings / stepped border rings), not three stacked layers as the concept shows.
- **Controls mount straight through the wood:** holes sized to the threads (EC11 7.4 mm, selector 9.6 mm + anti-turn
  pin slot), nut on the front. (V2's first front copied a 16 mm hole from a thick printed design and needed a fix.)
- **No press fits between laser-cut wood and print** (sheet thickness varies): screws from behind, tested on a coupon.
- **Threaded inserts only in printed parts**, never in wood; or self-tappers into printed lugs.
- **The 12 mm "depth" in the concept is only the front layers;** the speaker, baffle and box sit behind.
- **Check laser files against the machine's bed**, not just the sheet; lay A3 landscape for the M2.
- **Viewers show one colour per part:** split two-colour parts, and look at every render before calling it done.
- **Every new interface gets a coupon** before a full part; nothing is proven until cut/printed and measured.

## Plan once resumed

1. SPEC.md (the design with every contradiction settled), DESIGN_RULES.md (proven values from Phonosphere with dates,
   plus an "untested" table), CLAUDE.md / this file updated.
2. A test strip before any full sheet: the arch edge with its border tiers, a fretwork web-width ladder (2.5 / 3 /
   3.5 mm), the cloth and baffle clamp, and both control holes.
3. Only then the full front panel, then the cabinet, in one parametric OpenSCAD model (laser SVG/DXF + print STLs
   from the same file), with Phonosphere V2's checks (overlaps, driver reach, laser sheet vs bed).
