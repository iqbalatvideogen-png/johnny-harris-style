---
name: johnny-harris-style
description: "Produces map-driven geopolitical explainers in a Johnny Harris-style look: a paper globe that spins to a red pin, a dive into embossed relief maps, gold and cyan shipping lanes, measuring calipers, torn-paper label slips, brush-stroke highlights and crumpled-paper texture. Covers palette, type, texture, map data sources and licences (Natural Earth, OpenStreetMap, NASA, terrain tiles), projections, drawing GeoJSON coastlines in Canvas, camera grammar, shot recipes, sound and narration, plus a runnable Canvas2D template in 16:9 and 9:16. Use when the user says \"Johnny Harris-style\", \"like Johnny Harris\", \"geopolitics map video\", \"chokepoint explainer\", \"why this border/strait matters\", \"map flyover documentary\" or wants a curious, first-person map story about places and power."
---

# Johnny Harris-Style Geopolitical Maps

Tell stories about places and power with maps that feel physical: a paper globe, a pin, a dive into an embossed relief sheet where routes, borders and distances are drawn, measured and labelled on torn paper slips. The skill covers sourcing real geometry legally, projecting it, and building deterministic Canvas2D map scenes for 16:9 and 9:16.

## When to use

- Chokepoints, borders, enclaves, trade routes, pipelines, rivers shared by countries, "why is this place so important".
- Stories that move between global, regional and street scale.
- Presenter-led essays (the creator may appear on camera between map sequences).

## When not to use

- Campaigns, battles and fronts over days: use `kings-and-generals-war-map-style`.
- Print-editorial collage with charts as the main evidence: use `vox-style`.
- Data-first stories with races and flows: use `visual-capitalist-data-style`.
- Photoreal Earth from orbit: use `astrum-space-cinematic-style`.

## Inputs

Read `brief.md`, `script/script.md`, `research/ledger.md`, `voice/words.json`, `storyboard/shots.json` if present. Otherwise ask once:

1. The place and the question ("Why does a 40 km gap matter?").
2. Length, aspects, whether the presenter appears on camera.
3. Map scales needed: globe, region, city, street.
4. Data the maps must show (routes, borders, volumes) and their sources.
5. Variation or "default".

## Workflow

1. **Map ladder.** List each scale the story visits (globe → region → strait → port). Mark the one measurement that is the payoff (a distance, a width, a count). Write in `story/outline.md` `## Map ladder`. **Gate:** user approves ladder and payoff.
2. **Geometry sourcing.** Follow `references/map-data.md`: Natural Earth for coasts/borders, OSM extracts for ports and roads (ODbL attribution), NASA imagery or terrain tiles for relief. Simplify to the needed scale with mapshaper; store small GeoJSON in `scenes/data/`. Log licences in `review/credits.md`. Verify every distance against two sources in `research/ledger.md`.
3. **Style frame.** Adapt `templates/scene.html` (globe, relief sheet, lanes, calipers, route pull-back) with the real geometry. Render stills at t = 2.6, 7.8, 13, 15.5 in both aspects. **Gate:** look approved.
4. **Animated sample (10–20 s)**: the globe-to-pin-to-dive sequence. Render with `deterministic-canvas-engine/scripts/render_scene.py` at both aspects into `review/samples/`. **Gate:** motion and sound approved; record in `brief.md` `## Decisions`.
5. **Shot list** with `references/shot-recipes.md`; every map shot names its scale, projection and data file.
6. **First full scene** (cold open + first map sequence). **Gate.**
7. **Full production**, readcheck, `events` to `sound-design-mix`, then `video-assembly-render`.

## Style bible

Details in `references/style-bible.md`; map sourcing in `references/map-data.md`.

### Palette (default "Night Atlas")

| Role | Hex | Use |
| --- | --- | --- |
| Night sea | `#0B2531` | Background, ocean on globe and relief |
| Paper land | `#DBC39A` | Land fill, embossed relief base |
| Cream | `#F4EBD4` | Label slips, highlights, graticule |
| Gold | `#FFDA36` | Main route, brush highlight, key label |
| Cyan | `#71E9ED` | Second route, rim light, water lines |
| Signal red | `#FF4A32` | Pin, the payoff measurement |

### Typography

- Condensed caps for titles and slips: `Oswald` 600–700 (fallback `Bebas Neue`, `Archivo Narrow`, Liberation Sans Narrow), 120–150 px titles, 28–40 px slips, tracking 0.04 em.
- Body and numbers: `Inter` 600, numbers tabular.
- Slips: cream paper rectangles with torn edges (seeded jagged polygon), 2° rotation, ink text `#0B2531`.
- Brush highlight: gold stroke with seeded ragged edges behind one word.

### Texture

- Crumpled paper: seeded ridged fbm as a soft-light layer at 20–30 %, fixed to the map sheet so it moves with the camera.
- Emboss: land rendered twice, offset 2–4 px light/dark, plus hillshade from a height field.
- Grain overlay 6 % and a corner vignette 35 %.

### Map grammar

- Globe: orthographic projection, sphere shading, cyan rim, 15° graticule; continents simplified. The pin drops with a 0.2 s bounce and a ring pulse.
- Relief sheet: coastlines as vector strokes (2–3 px ink), graticule fading with zoom, depth bands in the sea.
- Routes: 6–10 px dashed or solid strokes with moving ship ticks; outbound gold, inbound cyan. Routes must never cross land: test against the land mask (the template's `solveGap` warns in the console).
- Measurement: calipers with end ticks, the value on a slip, plus "illustrative" or the source.
- Borders: dashed cream 2 px; disputed borders dotted with a note.

### Camera grammar

- Spin the globe 20–60° over 2–3 s, ease-out, to centre the pin. Dive: scale 1 → 6–12× with exponential easing over 0.9–1.4 s, cross-fading to the relief sheet.
- On the sheet, pans follow the route; clamp the camera so the sheet edge never shows.
- Pull back at the end to show all routes at once.

### Timing

- Pin within 3 s. Each slip holds ≥ 1.5 s. Measurement payoff gets a 1 s silence or a `sub_drop`.
- Shot length 3–6 s; map sequences 12–25 s with continuous camera.

### Sound palette

Bed `docu_drone` with soft pulses (or `minimal_pad`), ducked −9 dB. Spot: `whoosh` on spins and dives, `stamp` on pin drop, `paper_flip` on slips, `radar_ping` on ship ticks (sparingly), `marker` on caliper draw, `sub_drop` on the payoff number.

### Narration

First person, curious, conversational, "here's the thing". Use the **Fast explainer** preset in `voiceover-direction` for the hook and the **Cinematic documentary** preset for reflective passages. Own-voice recording is preferred for presenter-led channels.

### Dual aspect

16:9: map fills the frame, slips sit in empty sea. 9:16: recompose so the region is centred vertically, titles above y 400, slips stacked; catmull-smoothed routes keep their shape when the frame is narrower.

## Variations

1. **Night Atlas** (default): palette above.
2. **Desk Atlas**: daylight paper `#EFE6D2`, land `#C9B58D`, ink `#1C1A17`, red `#D7362B`, blue route `#2D6CDF`. For historical geography and travel.
3. **Satellite Night**: NASA Black Marble-style base (public domain) darkened, cyan `#5FE3FF` borders, gold lights. For energy, cities, conflict at night.
4. **Classified Brief**: ground `#141414`, land `#2C2C2C`, amber `#FFB000`, red stamps; slips as typed cards. For security and surveillance topics.
5. **Shorts Pin**: one map scale per Short, pin at 0.5 s, slips 1.4× larger, captions top band.

## Demo

`examples/demo/demo.html` is a finished 42 s, 16:9 silent film with captions: "The Strait of Hormuz". A paper globe turns to a red pin, the camera dives to the Gulf, terminals on both coasts send tankers to one exit, the strait shows its two lanes and buffer, calipers measure the narrowest point (about 34 km; the EIA gives 21 miles), and a pull-back shows that bypass pipelines carry only part of the roughly 20 million barrels a day. Geometry is hand-simplified `[lon, lat]` rings (no network); see `references/map-data.md` section 6. Facts: U.S. EIA chokepoint figures (2023). Outputs next to it: `demo-16x9.mp4`, `preview.gif`, `poster.jpg`, `cc.srt`.

Rebuild: `python3 tools/make_demo.py johnny-harris-style --workers 2` from the library root. The paper grain and relief texture encode large (15 MB at the tool's CRF 23), so the shipped MP4 was re-encoded at CRF 30 (`ffmpeg -i demo-16x9.mp4 -c:v libx264 -preset slow -crf 30 -c:a copy out.mp4`) and the GIF rebuilt at 10 fps with a 64-colour palette, to keep the demo folder under 12 MB.

## Quality checklist

- [ ] Every geometry file has its source and licence in `review/credits.md` (OSM: "© OpenStreetMap contributors, ODbL").
- [ ] Projection named for each map shot; distances computed on the sphere (haversine), not on screen pixels.
- [ ] Routes never cross land (console has no `lane crosses land` warning).
- [ ] Disputed borders shown as disputed and labelled neutrally.
- [ ] Payoff number verified in `research/ledger.md`; slips show "approx." or the source.
- [ ] Sheet edge never visible; camera clamped.
- [ ] Captions band (16:9: y > 900) free of slips; at most two slips alive at once.
- [ ] Text inside safe areas; readcheck passes; both aspects viewed at 3+ timestamps.
- [ ] Deterministic: seeded noise, no `Math.random()`.

## Common mistakes

- Using a Mercator world map to compare sizes. Use equal-area for size comparisons.
- Measuring distances in pixels on a projected map.
- Copying a channel's exact title cards or music stings. Build the look from these rules.
- Too many slips at once. Two alive at most.
- Huge downloaded datasets in the scene file. Simplify and clip first.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Globe coastlines jump at the limb | Clip polygons to the visible hemisphere and clamp points to the horizon circle. |
| Coast looks jagged at high zoom | Use a finer Natural Earth scale (10m) or OSM coastline for that shot; densify before projecting. |
| Route clips the coast | Move waypoints offshore or recompute with the land-mask test. |
| Slip covers the key place | Offset slips into open sea; in 9:16 stack them above or below the region. |
| Island shows as a hole or a dark patch | Rings in one `Path2D` have mixed winding. Normalise winding (signed area) before `fill()`. |
| Square seams in the land texture | The fbm tile is not periodic. Bake one image for the map extent and stretch it, do not `createPattern` it. |
| Map feels static | Add the slow drift (2–4 % per shot) and moving ship ticks. |

## Works with

- Receives from: `video-explainer`, `deep-topic-research`, `source-verification`, `story-architecture`, `storyboard-shot-planning`.
- Uses: `deterministic-canvas-engine`, `camera-direction-cinematics`, `voiceover-direction`.
- Hands off to: `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Alternatives: `kings-and-generals-war-map-style`, `vox-style`, `global-news-playbook`.

References: `references/map-data.md` (sources, licences, projections, GeoJSON → Canvas), `references/style-bible.md`, `references/shot-recipes.md`, `templates/scene.html` (16 s: globe, pin, dive, lanes, calipers, routes), `examples/narrow-strait-request.md`, `examples/demo/demo.html` (42 s finished film).
