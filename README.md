# industrial-composition

An agent skill for flat graphic composition. Procedure, not taste.

One focal element, one repeated order, one controlled break — then color assigned by area instead of by name.

## What it is

`SKILL.md` is a deterministic procedure an agent can execute:

- **§0 Inputs** — fix `focus` / `order` / `break` / `palette` before drawing
- **§1 Flatness diagnosis** — rank elements by contrast; flat means the top two are within 15%
- **§2 Primitive roles** — what a point, a line, a plane is allowed to do
- **§3 Order → anomaly → break** — repeat first, one anomaly, one break along an existing axis
- **§4 Color by area** — dominant 65–75 / secondary 15–25 / accent ≤10, one complementary pair, grayscale gate
- **§5 Decomposition** — extract 2–3 primitives, never trace a silhouette; nine recombination operators; five-step pipeline with loopback
- **§6 Layer order** — ground / middle / front at fixed contrast bands
- **§7 Part library** — instrument and data parts with specs
- **§8 Gates** — seven pass/fail checks before delivery
- **§9 Failure modes** — symptom → cause → fix table

## Examples

Two renders from the same procedure, inverse palettes. Both are single-file canvas, no dependencies.

| Dark | Light |
|---|---|
| ![dark](assets/neural.png) | ![light](assets/neural-light.png) |

`assets/neural.html` and `assets/neural-light.html` are the generators; `assets/industrial-homework.html` is the black-and-white demo.

## Use

Copy `SKILL.md` into your skill directory, or point your agent at it directly. The procedure is self-contained — no external assets required.

## License

MIT
