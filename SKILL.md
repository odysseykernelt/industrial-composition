---
name: industrial-composition
description: Build flat compositions (posters, data plates, world/character sheets, technical covers, MG frames, abstract exercises) from a fixed procedure instead of taste. Use when a canvas needs one dominant focal element, a repeated order, and exactly one controlled break; when a render looks flat or has no focal point, reads as a dashboard, or looks like an illustration rather than a composition; when turning a photo or a concrete object into geometric form; when choosing colors by area rather than by name.
---

# Composition

Deterministic procedure for flat graphic composition. Follow the steps in order; each step has a pass/fail check. Do not add elements that no step asks for.

---

## 0. Inputs

Before drawing, fix these four values. If the brief does not supply them, choose and record them.

| Field | Meaning | Default |
|---|---|---|
| `focus` | exactly one noun the viewer sees first | required |
| `order` | the repeat unit that fills the ground | grid / stripe / dot matrix / concentric |
| `break` | the single disruption applied to `order` | one of the operators in §5 |
| `palette` | dominant / secondary / accent, by area | see §4 |

Rule: `focus` is one element. If you cannot name it in one noun, the canvas has no focus.

---

## 1. Flatness diagnosis

A render reads as flat when contrast budget is distributed evenly — no element owns more contrast than any other.

Detect: rank all elements by (area × value-contrast × saturation). If the top two are within ~15% of each other, the canvas is flat.

Fix: multiply the intended focus's contrast by 2–3 and multiply every other element's by 0.4–0.6. Do not raise the focus by adding new elements; lower the rest.

---

## 2. Primitive roles

Assign each primitive a job. A primitive without a job is decoration — delete it.

**Point**
- Smallest element is read first; it is a free focal anchor.
- Large points read blunt, small points read sharp — this changes the whole silhouette's temper.
- Points converging read as a line; spacing controls line strength.
- Negative space reads as a point when everything around it is filled.
- A large point pulls nearby small points toward it (direction control).

**Line**
- A line drags the eye along its direction. To steer gaze, draw a line from the target outward.
- Line weight is the cheapest layer separator: thick + thin adjacent reads as two depths.
- Curves read organic/flowing; straight lines read ordered/industrial. Pick deliberately.
- Line character sets the mood: fine jitter = neural impulse, long horizontal = recorder trace, even arcs = sonar sweep.

**Plane**
- A plane carries weight. Before placing anything on it, decide its role: ground, middle, or subject.
- Figure/ground relations (eight, from two equal circles): separate, touch, overlap, pass through, merge, bite a piece, overlap-only, coincide. Most stuck compositions use only `overlap`.

---

## 3. Order → anomaly → break

Apply in this order. Reversing it produces noise, not composition.

1. **Repeat** — fill the ground with one identical unit. Target 3–8% contrast against ground.
2. **Anomaly** — insert exactly one unit that differs. One anomaly per canvas.
3. **Break** — collapse the order locally: offset, tear, cut, shatter.

Constraints on `break`:
- Must follow an existing axis, angle, or density of `order`.
- After the break the canvas must still read as one image (shared ground, shared grid, shared palette).
- One break only. Two breaks read as chaos.

---

## 4. Color: decide area first

Color is an area assignment, not a palette selection.

### Area budget

| Slot | Share of canvas |
|---|---|
| dominant | 0.65–0.75 |
| secondary | 0.15–0.25 |
| accent | ≤ 0.10 |

Check: measure accent area; if > 10% of canvas, reduce it.

### Separation

Adjacent high-chroma colors need a value separator (black or white stroke/band). Without it they cancel each other; with it both read brighter.

### Saturation strategy — pick exactly one

| Strategy | Rule |
|---|---|
| single-hue ramp | one hue, 3–4 steps of value, one near-white for breathing |
| muted cluster | all hues pulled toward one gray, value range compressed, one darkest element anchors |
| neutral field | large desaturated ground, one small saturated mark; the plainer the ground the louder the mark |

Do not combine strategies.

### Contrast pair

At most one complementary pair (e.g. blue ground + small warm accent). A second pair competes with the first.

### Background decides the pop

Same subject on two different grounds changes which element reads as focal. Choose ground value first, then assign accent.

### Grayscale gate

Convert the finished canvas to grayscale. The focus must still be the highest-value-contrast element. If the focus disappears in grayscale, the composition is leaning on hue instead of value — rebalance values.

Corollary — **never encode information in hue alone**. Measured on `#c8f52a` on `#f5f2e9`: luma 208 vs 242, a 14% gap. That accent survives on screen but vanishes in print, at small size, and for color-blind viewers. Any state carried by a bright accent needs a second channel: shape, position, stroke weight, or a label. Position is the cheapest second channel.

---

## 5. Decomposition: extraction, not tracing

Tracing an outline produces an illustration. Extraction produces a composition.

**Never reproduce a silhouette. Extract 2–3 primitives and recompose.**

### Extraction axes

Read the source along all four; note what each yields.

| Axis | Extract |
|---|---|
| form | 5–6 primitives (circle, triangle, rect, half-circle, arc, fan) |
| color | up to 5 colors with approximate area shares |
| material | hard / soft / transparent / rough — maps to texture or fill treatment |
| space | positive vs negative shape, which one carries the figure |

Also extract 2 **trends** (e.g. wrapping inward, radiating outward). Trends become the order in §3.

### Pipeline

```
1 anchor   → pick the single most interesting region of the source
2 extract  → primitives + colors + trends (axes above)
3 constrain→ declare a fixed scope (e.g. "flat only", "top view only",
             "decorative only") so the variants stay comparable
4 recompose→ apply one operator from the table below
5 value    → resolve black/white/negative space; this is the composition step
6 gate     → seven checks below; on fail, return to any earlier step
```

Seven gates:
1. source still identifiable
2. extraction is minimal (no redundant shapes)
3. every cut has a stated reason
4. recomposition forms a new order, not a pile
5. figure/ground still reads
6. focus survives grayscale
7. one break, not two

### Recombination operators

Each operator is a variable swap. Combinations are legal; use one per variant.

| # | Operator | Transformation |
|---|---|---|
| 1 | flatten | outer contour + internal division, all volume → flat |
| 2 | depth offset | keep divisions, separate layers by value steps |
| 3 | structure swap | change view (e.g. top), keep only 2 primitives, re-place blocks |
| 4 | puzzle fill | change view, divide interior, fill each cell by a different rule |
| 5 | depth push | keep source positions, order blocks front-to-back |
| 6 | rotate & summarize | rotate source 90°, take contour, fill with another face's blocks |
| 7 | subject/decor split | separate subject and ornament, set them at different depths |
| 8 | interval stack | keep contour, stack blocks at the source's rhythm (e.g. gold-red-black) |
| 9 | contour-preserving reflow | keep outer contour, rearrange blocks only |

Variables being swapped: **view** (front/top/side), **dimension** (flat/depth), **relation** (offset/stack/split/push), **fill rule** (puzzle/repeat/summarize).

### The source dictates the cut

Look for the source's own skeleton — symmetry axis, radial center, grid direction — and cut along it. A hand's contour implies fragmented edges; a flower's petals imply radial order. Cutting against the source's skeleton scatters the fragments.

### Rigidity ramp

When generating variants, walk this axis instead of guessing:
`grid cut → concentric rings → mirrored halves → radial fan → gradient settle`
Left is hard-edged; right is soft. Adjacent steps differ by one property only.

---

## 6. Layer order

Back to front, always this order.

| Layer | Content | Contrast |
|---|---|---|
| ground | flat color, grid, large shape, stripes | 3–8% |
| middle | geometric blocks, sample frames, waveforms, data shapes | 20–40% |
| front | focus, large type, annotations, leaders | 90–100% |

Rules:
- Frame inside frame creates depth; large-inside-small alone stays flat.
- Three layers must interlock (type over ground, plane over type).
- Every middle-layer element needs a stated reason (a frame exists because a region was sampled; a mask exists because order was broken). Unjustified middle elements read as pasted-on.

---

## 7. Instrument / data part library

Use only as many as the layer table allows. Every part belongs to `order` or `middle`.

| Part | Spec |
|---|---|
| dot grid | 1px dots, 12–20px pitch, ≤8% contrast |
| crosshair + one arc | one primary axis, one primary arc, no more |
| edge ticks | short ticks + unit label (`mm`, `Hz`), numbered consecutively |
| leader line | from a feature to a corner label, terminated by a small dot or cross |
| micro type | 7–9px monospace blocks, coordinates, `zoom 100%`, revision ids |
| dashed sample frame | signals "this region was inspected separately" |
| halftone patch | small dot-screen rectangle used to sit a photo/texture down |

Placement: grid and axes always one contrast step below the subject; annotation density decreases with distance from subject; empty margins are correct, do not fill them.

---

## 8. Gates (run before delivering)

All must pass.

1. **Squint** — count remaining blobs. > 3 → no focus.
2. **10% scale** — first readable element equals `focus`.
3. **Hide the focus** — does the ground still form a complete image? If not, it is decoration, not ground.
4. **Count high-contrast elements** — > 2 → competition.
5. **Justify every mask/cut/block** — name the order it belongs to, or delete it.
6. **Grayscale** — focus survives.
7. **One break** — count breaks; must be 1.

---

## 9. Failure modes → fixes

| Symptom | Cause | Fix |
|---|---|---|
| no focus | even contrast budget | pick `focus`, halve everything else |
| flat | no layer separation | split into ground/middle/front at 5/30/95% |
| mask looks pasted on | belongs to no order | make it an anomaly in the repeat, or cut along an existing axis |
| reads as illustration | silhouette traced | extract 2–3 primitives, recompose |
| reads as dashboard | parts only, no subject | demote all parts to middle, give focus 50–60% |
| muddy colors | low-value ground + high-chroma accents | raise ground value or drop accents |
| chaos | more than one break | remove breaks until 1 |

---

## 10. Execution order

1. Write the four inputs (§0).
2. Build ground at 3–8% contrast.
3. Place focus at 50–60% area, full contrast.
4. Add one anomaly.
5. Apply one break along an existing axis.
6. Add middle layer with stated reasons.
7. Annotate: leaders, ticks, micro type — density decays outward.
8. Run §8 gates. On fail, return to the step that owns the cause; do not add elements.
