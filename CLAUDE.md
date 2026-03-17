# HLC Visualizer

Interactive space-time diagram teaching tool for Hybrid Logical Clocks (Demirbas et al., 2014).

## Constraints
- Single `index.html` file — no frameworks, no build step, no npm
- Deploy target: GitHub Pages (just push, works as-is)
- Vanilla JS + inline CSS + SVG for the diagram

## Design intent
- Teaching tool first: clarity and correctness over code cleverness
- The HLC algorithm implementation must stay faithful to the paper
- Lamport clock (λ) is shown alongside HLC on every event for comparison
- Physical clock drift (Alice 0.7× slow, Bob 1.0× ref, Carol 1.4× fast) is intentional — it's the whole point

## Key constants (don't change without good reason)
- `TICK_MS = 1000` — 1 demo-tick = 1s real time
- Node x-positions: Alice=150, Bob=390, Carol=630 (SVG_W=790)
- `EVT_SPACING = 72` — vertical px between event rows

## HLC algorithm (source of truth)
On local/send: `l' = max(l, pt)` → if unchanged bump c, else reset c to 0
On receive(l_m, c_m): `l' = max(l, l_m, pt)` → pick c based on which term won the max
