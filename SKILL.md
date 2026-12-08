---
name: industrial-composition
description: Build flat compositions (posters, data plates, world/character sheets, technical covers, MG frames, abstract exercises) from a fixed procedure instead of taste. Use when a canvas needs one dominant focal element, a repeated order, and exactly one controlled break; when a render looks flat or has no focal point, reads as a dashboard, or looks like an illustration rather than a composition; when turning a photo or a concrete object into geometric form; when choosing colors by area rather than by name.
---

# Flat Composition

Build a flat composition from a fixed procedure, not from taste. The procedure is checkable; taste is not.

Use this skill for posters, data plates, covers, MG frames, world/character sheets, and abstract exercises — anything that must read as one designed object rather than an illustration or a dashboard.

Working language: write the four inputs down before drawing. If you cannot fill all four, you are not ready to draw. Unless another format is requested, deliver a self-contained single-file HTML5 `<canvas>` (seeded, ≥1600px on the long edge) and output the four inputs (plus the §12 table when decomposing a reference) before drawing.

---

## 0. Four inputs

| Field | What it is | Required form |
|---|---|---|
| `focus` | the one thing the eye lands on first | one noun + one measurement |
| `order` | the repeated structure the eye learns in 3 seconds | a unit + its rule |
| `break` | the single violent moment | what breaks + by how much |
| `palette` | three families, each with a ladder | 1 clean ground / 2–3 structure / 1–2 fluorescent mark |

Write them as a list. Example:

```
focus: the dial, 40% of height
order: 12 holes on one circle, 30° apart
break: the handset cuts the word at 18°, offset 14px
palette: ground L94 · structure L14/28/46 · mark #FF5A1F (with bloom)
```

---

## 1. Flatness diagnosis

Before fixing, name the failure. A flat composition has one of these:

- **No focus** — attention is averaged; every element is the same weight.
- **No order** — nothing repeats, so the eye has no rhythm to learn.
- **No break** — everything is regular; nothing is decided.
- **One layer** — everything sits on the same plane; nothing overlaps.
- **Uniform density** — every region is equally busy or equally empty.

Fix in that order. Adding detail never fixes no-focus.

---

## 2. Two ways to build tension

Pick one before drawing. Mixing them produces neither.

### A. Collision (Constructivist)

Two masses act on each other. Neither is "background".

- At least two masses, each ≥20% of the canvas, with **intersecting outlines**.
- The intersection is sharp: a line or a point, never a blend, never a rounded corner.
- One mass is displaced or torn **at the crossing only** — the edge breaks, the form survives.
- Main axis 15–45°. Horizontal is allowed only on a text baseline or one rule.

Two legal topologies under A — pick one, do not split the difference:

- **A1 negative-space collision** (Lissitzky 1919, Popova 1917). Neutral paper holds 35–55% of the canvas. 2–3 masses, each independent in angle, cross along one diagonal. The white is composition, not leftover. Use when the subject is an idea or an object with no photograph.
- **A2 full-bleed montage** (Klutsis 1930s). Almost no blank paper. A hard-cut photographic or halftone layer covers most of the flat ground beneath 1–2 hard-cut solid masses. The visible field is another image, not emptiness. Use when the subject has a real photo, scan, or texture behind it.

### B. Order → anomaly → break (Swiss / minimal)

Apply in this order.

1. **Repeat** — fill the ground with one identical unit at 3–8% contrast.
2. **Anomaly** — one unit differs. Exactly one.
3. **Break** — collapse the order locally: offset, tear, cut, shatter.

Constraints on `break`:
- It must follow an existing axis, angle, or density of `order`.
- After the break the canvas must still read as one image (shared ground, grid, palette).
- One break. Two breaks read as chaos.

---

## 2.5 Six layout skeletons

Once tension is chosen, the focus still has to sit somewhere. Six skeletons cover almost every poster. Pick one; the subject does not change between them, only its placement.

| Skeleton | Rule | Where the type goes |
|---|---|---|
| **centre** | focus dead centre | text ring around it, four sides |
| **mirror** | one axis, focus mirrored left/right or top/bottom | text centred on the same axis |
| **diagonal** | focus on a corner-to-corner line | text runs along that line |
| **curve** | focus repeated along an arc, spacing scaled | text follows the arc |
| **triangle** | focus at the bottom, a third point implied by type or a mark | text builds the missing vertex |
| **golden** | split 1 : 0.618, focus on the split line | text fills the larger field |

One subject through six skeletons is a series: the subject never moves, the skeleton does. Two skeletons in one plate is a compromise that reads as neither.

---

## 3. Color: clean ground, fluorescent mark, bloom

Two rules decide the whole palette: the ground stays **clean**, and the mark **radiates**. Everything else is support.

| Family | Share | Values | Behaviour |
|---|---|---|---|
| `ground` | 50–80% | **1** | one flat clean color; no texture, no gradient, no vignette. Paper white, ink black, or a single saturated field (under A2 montage, most of this ground is covered by the hard-cut photo/halftone form) |
| `structure` | 15–30% | 2–3 | neutral steps only, clearly separated in lightness; carries the forms |
| `mark` | 4–10% | **1–2** | **fluorescent**: lime `#D6FF3F`, cyan `#22E0FF`, magenta `#FF2FA0`, orange `#FF5A1F`; never muted |

Rules:
- The ground is one value. If the visible ground has grain, dots, a gradient, or a vignette, it fails — move every texture inside a form (or switch to A2 with a hard-cut photo/halftone layer over the flat ground).
- Structure and ground differ by **≥35 L**. Structure steps differ by **≥12 L**.
- The mark is fluorescent, so it is **never** a large flat fill and never a mid-tone. It occupies 4–10% and only where the eye should land.
- **Bloom, not glow filter.** A mark gets a radial falloff around it: solid core, soft edge, ~30–60% of its area diffusing into the ground. Two or three blooms per plate at most; bloom on everything reads as a filter.
- Bloom may sit *under* the form (halo behind the shape) or *over* it (light spill on a surface). Pick one per plate.
- Never encode state by hue alone. Every hue needs a lightness or shape twin.

**Screenshot gate:** view the plate at 50% zoom as if it were a phone photo. If the ground shows banding, dots, or noise, it is not clean; if the mark reads as a flat swatch rather than a light source, it has no bloom.

**Grayscale gate:** desaturate the canvas. The composition must not depend on the mark's hue to read: structure and ground still keep ≥30 L apart, and the focus and order still hold on lightness alone. If the whole plate turns one value, the support families have no ladder.

---

## 4. Form density: a large form is built, not drawn

Any focal or foreground geometric form above 25% of the canvas (other than ground divisions, photographic bases, or display letterforms) must be assembled from parts. A single large closed path is an icon, not a composition.

Three permitted constructions:

- **Halftone** — ≥400 dots, grid 4–9px, jitter ±1–2px, radius mapped to tone. Dark = large dots, light = small or absent.
- **Matrix** — ≥24 cells, gutter 8–20px, each cell executes one small rule (a radial, a hatch, a scale fig, a dot field). Cells share a grid, not a glyph.
- **Swarm** — ≥300 segments (lines, shards, strokes) with one common length rule and one common angle rule.

Constraints:
- Same construction, different state. Do not mix constructions inside one form.
- Encode light with size or spacing, never with alpha alone.
- Let the canvas edge crop the form. A form that ends before the edge is a sticker.
- Permit defect: a missing dot, a doubled stroke, one cell rotated 4°.

**Two additions that separate a digital plate from a vector diagram:**

- **Image base.** A mass may be a real image (photo, 3D render, scan, pattern) rather than a drawn path — then geometry is its frame, not its substitute. Give the image a hard cut, not a soft mask, and keep at most one image per canvas, otherwise it becomes a collage.
- **Outline.** Give the one or two leading masses a 1–2px outline in a saturated hue that appears nowhere else at that size. The outline is what lifts a form off the ground; a cut edge alone reads flat. Do not outline every filled shape — uniform outlines across all filled forms turn the plate into stickers.

---

## 5. Hand, not generator

Repetition is where a machine looks most like a machine. Fix it at the part level.

- **Two or three variants per form, never thirty identical.** Vary where the stroke starts, a missing segment, a 3–5° lean.
- **No even spacing.** Jitter gap, diameter, length by ±4% so no two neighbours match.
- **No single straight stroke.** Break long lines into two segments or a slight curve. Endpoints miss the centre by 1–3px.
- **Allow one or two mistakes.** An extra mark, a broken line, a spill.
- **Even distribution is the tell.** A radial field at 360/120° is a screensaver. Sweep angles unevenly; let density clump.
- **Under §2 B (Order → anomaly → break).** Keep base unit geometry uniform enough that the single anomaly stays unmistakable; apply subtle ±2–4% variation to stroke start or interior texture rather than breaking grid alignment.

Every imprecision carries a reason. Torn edge = a flag. Double image = influence. Hand-drawn frame = the print was made by hand. Texture patch = a material. If you cannot say why the deviation points that way, delete it.

Rule: if a machine could produce it by looping, a person didn't make it — and if the flaw has no reason, it is noise.

---

## 6. Type as image

When the word itself is the composition, treat it as a mass, not a headline.

- **50–80% of the canvas.** Two CJK characters can fill a page.
- **Weight 900, tracking −0.03 to −0.05em**, so strokes nearly touch and characters lock into one block.
- **Serif or brush beats geometric sans** for CJK. A geometric sans at 200px reads as a logo; a serif at 200px reads as a shout.
- **Cut it.** A rule, a photo, or a second line of type must cross the characters.
- **Occlude it.** A form may sit on top of the display type, so only half the word survives. If the fragment still reads as a word, the composition is carrying it, not the lettering.
- **Mix direction.** Vertical characters with horizontal Latin, or the reverse.
- **Mix scripts.** Display mass in one script, micro labels in another (Latin caps, numerals, romanisation). Two scripts, never three — a third turns the type into decoration.
- **Information exits to the edge** at 8–10px and never competes.
- **One foreign object** inside the mass: a photo band, a measured line, a single flat field.
- **Alignment rule**: a display headline or a list may sit on a horizontal baseline; every other text block must match the angle of the nearest form edge or the diagonal it belongs to. All-horizontal is a dashboard; all-rotated is noise.

Type stack (no monospace anywhere):
- display: geometric sans 700–900 for Latin; SimHei / Songti / brush face for CJK
- text: humanist sans or serif, 11–16px, line-height 1.45–1.6
- micro: same family as text, 8–10px

Display must be ≥8× the text size. On a 1600px canvas, display ≥90px (≥128px if body text is 16px).

---

## 7. Layer order

Build in five layers, back to front:

1. **ground** — one clean value, edge to edge. No texture, no second ground field.
2. **structure** — grid, rules, frames, measurement lines; neutral steps only
3. **second mass** — a low-value field that balances the focus
4. **built forms** — halftone, matrix, swarm; texture lives here, on the form, not on the ground
5. **front** — focus, display type, one or two fluorescent marks with bloom

Each layer may occlude the one behind. A layer that never occludes is decoration.

**Measurement grammar.** The technical read comes from the structure layer, not from decoration: a crosshair on centre lines, edge ticks, a dot or line grid at 6–10% opacity, small numbered boxes, and hairline leaders that end in a crosshair dot or a small flat tag. Keep every rule at 0.5–1px and one neutral step below structure — findable at 100%, invisible at 50%. Three to five tags per plate; more turns the plate into a UI mockup.

**Carrier.** A carrier holds the information the focus does not carry, and it is never the focus itself. It is a division of the plate, not a rectangle pasted on top: its edge must land on an existing line (grid, margin, or focus axis), and its size must be a stated proportion of the canvas (1/3, 0.618, or a grid module). If you cannot name the line and the proportion, it is a patch. Type on a carrier runs in two sizes only — a 10–14px label row and an 8–10px micro row. No shadow, no rounded corner; both turn paper into a UI card.

**Areas are divisions, not additions.** You do not place a large dark area on a finished plate to add weight; you divide the plate first, then assign values to the divisions. A large area that crosses structure without continuing any line of it is a patch, and a patch is a defect however good the single shape looks on its own. Test: name the two lines the area's edges follow and the proportion it occupies. If either answer is missing, delete the area and re-divide.

**Proportion is measured, not estimated.** Every large area, margin, and division is a named ratio — 1/2, 1/3, 2/3, 0.618, or a grid module — measured from a stated edge or axis. Nothing large is placed by eye; eyeballed proportions drift a few percent and read as sloppy even when the viewer cannot name the error. When an area looks wrong, re-measure before re-styling.

**Clean ground, textured form.** The background stays one flat colour. Every grain, dot field, running-text texture, or scan pattern belongs to a *form* — clipped inside it, never wallpaper across the page. A textured ground is the single fastest way to make a plate look like a filter was applied.

**Emptiness is a shape.** With a clean ground, empty area is free, so it must be *shaped*: a wedge, a band, a column of air running from the focus to an edge. Decide its outline before you decide what sits next to it. Empty area that is merely "the leftover" reads as unfinished; empty area with an edge reads as a decision. Aim for 40–65% unobstructed empty ground (35–55% in dense A1 collisions; lower in A2 full-bleed montage), with the emptiness touching the focus on at least one side.

---

## 8. Gates

Check before delivery. Any failure means the canvas is not done.

1. **Focus** — squint; one thing wins.
2. **Order** — the repeat is visible at 10% zoom (≥12 units).
3. **Break** — exactly one, and it is justified by the content.
4. **Layer** — at least one occlusion between layers.
5. **Palette ladder** — structure has ≥2 values; the ground is one clean value; the mark is fluorescent with bloom, 4–10% area.
6. **Density** — every built form above 25% meets its §4 minimum: ≥400 dots, or ≥24 cells, or ≥300 segments.
7. **Type** — no monospace; display ≥8× text; non-headline text aligns to its form/axis or exits to the edge (not boxed beside forms like a dashboard).
8. **No fabricated data** — numbers on the canvas must come from a real source or be marked as demonstration.
9. **Hide the focus** — cover it; what remains must still read as a complete graphic order, not as leftover background.
10. **Contrast budget** — at most two high-contrast focal elements. A third flattens the first two.
11. **Ground is clean** — at 50% zoom the visible ground shows no grain, dots, banding, or vignette; all texture lives clipped inside forms (or inside the A2 photo/halftone layer).
12. **Mark is light, not swatch** — the fluorescent accent has a falloff into the ground and reads as a light source. A flat swatch fails.
13. **Adjacent plates differ** — in any delivery of two or more, no two adjacent plates share both skeleton and material. If they do, name the one you are redoing.
14. **One imprecision** — at least one deviation from the machine-perfect form, and you can say what it points to.

---

## 9. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| reads as a dashboard | too many labelled boxes, one value per box | remove boxes; let forms overlap |
| reads as AI | even spacing + monospace micro labels + symmetric layout | break one axis; change one typeface; let a form be cropped |
| reads as an illustration | every shape is a known icon | decompose into primitives, rebuild by rule |
| flat, no focus | all elements same weight | pick one, give it 2× size and full contrast |
| busy but dull | uniform density | make one region 40%+ covered, another under 5% |
| cold | no material | add one texture family clipped inside a form (halftone, hatch, scan noise, or paper grain) |
| generic | palette is three flat hues | add a ladder inside each family |
| same plate twice | preset used as a recipe | change the skeleton, or change the material base, and say which |
| background feels like a filter | ground has grain or gradient | one clean ground value; move the texture onto a form |
| fluorescent mark reads as a sticker | flat fill, no falloff | solid core + radial bloom into the ground; 4–10% only |
| stiff | everything is aligned | tilt the main axis 15–45°, let two edges touch |

---

## 10. One-page checklist

Two passes. The first four happen before drawing; the rest are the §8 gates, in delivery order.

**Before drawing**

```
[ ] four inputs written — focus / order / break / palette
[ ] subject verb read before choosing a starting preset (§11)
[ ] tension type chosen — A1, A2, or B
[ ] skeleton chosen, and it is not the previous plate's skeleton
```

**Before delivery — the same fourteen as §8**

```
[ ] 1 focus — squint, one thing wins
[ ] 2 order — the repeat is visible at 10% zoom (≥12 units)
[ ] 3 break — exactly one, justified by the content
[ ] 4 layer — at least one occlusion between layers
[ ] 5 palette ladder — structure ≥2 values; ground one clean value; mark fluorescent with bloom, 4–10% area
[ ] 6 density — every built form above 25% meets its §4 minimum (400 dots / 24 cells / 300 segments)
[ ] 7 type — no monospace; display ≥8× text; non-headline text aligns to form/axis or exits to the edge
[ ] 8 no fabricated data — numbers come from a real source or are marked as demonstration
[ ] 9 hide the focus — what remains still reads as a complete order
[ ] 10 contrast budget — at most two high-contrast focal elements
[ ] 11 ground is clean — at 50% zoom, no grain, dots, banding, or vignette on visible ground
[ ] 12 mark is light — the accent has a falloff and reads as a light source
[ ] 13 adjacent plates differ — no two neighbours share skeleton and material
[ ] 14 one imprecision — at least one deviation from the machine-perfect form, and you can say what it points to
```

---

## 11. Four starting points, not four recipes

A preset is where you start, never where you finish. It fixes the topology and the material budget so the four inputs stay coherent — then you **leave it**. A finished plate must contain at least one decision the preset did not prescribe: a form the preset would not have made, a material it would not have used, or a skeleton it would not have chosen.

**Subject first.** Read the subject before the preset. What does this thing *do* — does it connect, cut, stack, radiate, enclose? Let that verb pick the skeleton (§2.5), then the preset that shares the same verb, then the palette. Two subjects that behave differently must not produce the same plate.

| Preset | Tension | Palette (L values) | Material / type move |
|---|---|---|---|
| **P1 acute pierce** | A1 — a wedge or tilted bar pierces a circle or plane; whitespace 35–55% | clean ground paper L94 · structure black L12 + deep brown L22 · fluorescent mark (one hue, 4–10%) | one coarse halftone field + jittered hand-drawn frame; type rotated to match the diagonal |
| **P2 industrial montage** | A2 — three layers full-bleed: photo base + industrial mass + torn colour field | clean ground warm grey L72 · structure black dot-field L35/15 · fluorescent mark over the photo | halftone or double-exposure ghosting + 8–12-vertex torn polygon cut; text angles locked to montage axes (e.g. 0°/90° or 0°/−25°, max two per block) |
| **P3 pure type with a fold** | B — a 45° chevron rule splits the page | clean ground print paper L92 · structure ink L14/24 · one localized fluorescent accent with bloom cutting the fold | display type fills 90% width with a texture inside the strokes; one 45° chevron band as divider; body in 2–3 columns at 11–14px |
| **P4 constructivist pure** | A1 — one oblique cut divides the ground; 2 flat colours + 1 fluorescent accent | clean ground paper L92 · structure ink L12 · fluorescent mark, single hue, 4–10% | one element — usually the display type — is large enough to be cropped by the canvas edge; bloom on the mark; no gradient elsewhere, no shadow |

**Batch gate (hard).** Across any delivery of two or more plates, no two *adjacent* plates may share both the same skeleton and the same material combination. Change one of the two, and state which one you changed. A set where every plate is "oblique cut + oversized type + halftone + clean paper" is one plate printed three times; it does not count as a series.

**Series rule.** A series is only a series when the *subject* is fixed and something structural varies. Changing only the text, the language, or the accent hue is not a series — it is a duplicate.

P4 is the 1920s recipe the other three presets modernise. Four parts, each independently optional but nothing else is allowed:
1. **oblique cut** — one or two straight lines divide the ground; both sides are flat colour, not gradient
2. **oversized type** — the headline is sized by the canvas, not by legibility; it runs off an edge
3. **photo collage** — a cut photograph replaces drawn detail; hard cut, no mask
4. **ink on paper** — grain, misregistration, uneven ink density clipped inside the ink/print forms (never as a full-page ground filter); the flaw is the material

If a plate has none of these four and is not built from texture instead, it is a vector diagram, not a composition.

---

## 12. Reference decomposition (when working from an existing image)

Do not trace silhouettes and do not copy surface decoration. Extract, then apply exactly one operator.

**Step 1 — four-axis extraction**
1. `anchor`: the single highest-tension region in the source.
2. `primitives` (max 3): reduce to 2–3 geometric primitives (acute wedge, circle, chevron, tilted bar) + 2 directional trends (piercing inward, radiating).
3. `topology`: how masses interact — `pierce` / `bite` / `shear` / `stack-and-offset` / `chevron-split`; record the primary diagonal.
4. `value & material map`: 3 families with area shares, plus which surfaces are solid ink / halftone / brush / torn collage.

**Step 2 — one operator only**

Pick exactly one. Each operator changes the source in one way and nothing else.

| Operator | What it does to the extraction |
|---|---|
| `flatten` | collapse depth: drop perspective and shading, keep outlines and area ratios |
| `depth-offset` | slide the leading form along Z without adding a shadow — a shallow, deliberate overlap |
| `structure-swap` | keep the subject, replace the structure that carries it (grid → arc, horizontal → diagonal) |
| `puzzle-fill` | cut the form's interior into interlocking polygons with different values; the silhouette survives, the surface is segmented |
| `depth-push` | force one layer to the very front or the very back, changing the reading order |
| `rotate-and-summarize` | rotate the subject by a fixed angle and keep only the silhouette that survives at that angle |
| `subject-decor-split` | separate the functional part of the subject from its decoration and keep one |
| `interval-stack` | stack the same form at equal or progressive intervals so spacing becomes rhythm |
| `contour-preserving-reflow` | keep the outer contour, regenerate the interior texture with a different rule (photo → halftone → line) |

Using two operators at once produces an illustration of the source, not a composition from it.

**Step 3 — series rule (only when a series is asked for)**
Keep the subject fixed. In V2 change one structural thing — not just the text: swap the skeleton (§2.5), swap the material base (photo → halftone → drawn), or move the focus to the opposite corner while holding the collision axis (or invert the palette). Changing only language, copy, or accent hue is a duplicate, not a version.

**Invert check.** Before calling a plate done, redraw it with ground and structure values swapped — one colour flip, no layout change. If the focus and the order still read, the composition is built on form; if it collapses, the values were doing the work. The inverted copy is also the cheapest V2 for a series: same skeleton, same material, opposite ground.

**Batch gate:** if two plates in one delivery share both skeleton and material combination, one of them is not finished. Say which, and change it.

Output the extraction table before drawing:

```
| axis | value |
|---|---|
| anchor | the one thing a viewer can name in under a second |
| primitives | two to three, at most |
| topology | pierce / bite / shear / stack-and-offset / chevron-split + primary diagonal |
| value & material | which value carries it, and what it is made of |
```
