# Geopolitical map style bible (full)

## 1. Palette roles

| Role | Hex | Area | Notes |
| --- | --- | --- | --- |
| Night sea | `#0B2531` | 40–70 % | Background and sea |
| Paper land | `#DBC39A` | 20–45 % | Emboss highlight `#F0DDB6`, shadow `#9C8460` |
| Cream | `#F4EBD4` | < 10 % | Slips, graticule at 25 % |
| Gold | `#FFDA36` | < 8 % | Route A, brush, one key word |
| Cyan | `#71E9ED` | < 8 % | Route B, globe rim, water lines |
| Red | `#FF4A32` | < 2 % | Pin and payoff only |

## 2. Type

| Element | 16:9 px | 9:16 px | Font |
| --- | --- | --- | --- |
| Title | 120–150 | 110–140 | Oswald 700 caps |
| Kicker slip | 28–34 | 30–36 | Oswald 600 caps |
| Place slip | 30–40 | 32–42 | Oswald 600 caps |
| Measurement | 56–72 | 60–80 | Oswald 700 + Inter 600 unit |
| Source slip | 20–24 | 22–26 | Inter 500 |

## 3. Textures

- Crumple: ridged fbm `1 − |2n − 1|`, 3 octaves, seed fixed per sheet, soft-light 20–30 %.
- Emboss: draw land mask offset (−2, −2) in highlight and (+3, +3) in shadow, then land on top.
- Hillshade: from height field (real or procedural), light azimuth 315°, altitude 45°.
- Torn slip edge: walk the rectangle perimeter every 6 px, jitter outward 0–3 px from the seed.
- Brush: 5–8 overlapping strokes with ragged alpha ends, 1.1× text height.

## 4. Map layers (bottom to top)

1. Sea fill + depth bands (navy steps at 10–25 %).
2. Graticule 1 px cream 15–25 %; fades out above 4× zoom.
3. Land emboss + hillshade + crumple.
4. Coastline vector stroke 2–3 px dark.
5. Borders dashed cream, rivers cyan 1.5 px.
6. Routes and ship ticks.
7. Pins, calipers, slips.
8. Grain + vignette (screen space).

## 5. Camera numbers

| Move | Duration | Easing | Range |
| --- | --- | --- | --- |
| Globe spin | 2–3 s | ease-out cubic | 20–60° |
| Dive | 0.9–1.4 s | exponential in-out | 1 → 6–12× |
| Sheet drift | per shot | sine | 2–4 % |
| Route follow pan | 3–5 s | ease in-out | along route |
| Pull back | 2–3 s | ease in-out | to show all routes |

## 6. Sound map

| Event | Cue |
| --- | --- |
| Globe spin, dive | `whoosh` |
| Pin drop | `stamp` + low `pop` |
| Slip appears | `paper_flip` |
| Caliper draw | `marker` |
| Payoff number | `sub_drop` then 1 s air |
| Ship ticks | `radar_ping`, max one per 2 s |

Bed: `docu_drone` or `minimal_pad`, −9 dB under voice.

## 7. Narration preset

Hook and explanation: **Fast explainer** (150–165 WPM). Reflective close: **Cinematic documentary** (130–145 WPM). First person, plain words, one rhetorical question per section at most.
