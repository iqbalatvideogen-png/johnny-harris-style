# Worked example: a narrow strait

Hypothetical request; every number below is a placeholder to be verified in `research/ledger.md`.

## Request

> "I want a Johnny Harris-style video about a narrow sea strait that a lot of oil passes through. 10 minutes, with a 60-second Short. I'll record my own voice."

## Decisions (brief.md)

- Variation: Night Atlas. Narration: own voice, direction notes from `voiceover-direction` (Fast explainer for the hook, Cinematic documentary for the close).
- Geometry: Natural Earth 10m coastline and countries clipped to the region (public domain); port and anchorage points from an OSM Overpass export (ODbL, credit on screen in the map's corner and in credits).
- Payoff: the narrowest navigable width, sourced from two independent references; shown with "approx.".

## Map ladder (story/outline.md)

1. Globe → pin on the strait. 2. Region: shipping lanes in and out. 3. Strait: measure the narrowest point. 4. Region: alternative routes (pipelines, other ports). 5. Globe pull-back: where the cargo goes.

## Shot list extract

```json
[
  {"id": "S01", "beat": "B01", "start": 0.0, "end": 3.7, "visual": "paper globe spins to red pin", "camera": "spin 40 deg ease-out", "text_on_screen": "THE NARROW GAP", "sfx": "whoosh, stamp", "style_skill": "johnny-harris-style"},
  {"id": "S02", "beat": "B01", "start": 3.7, "end": 4.6, "visual": "dive to relief sheet", "camera": "exp zoom 8x", "text_on_screen": "", "sfx": "whoosh", "style_skill": "johnny-harris-style"},
  {"id": "S03", "beat": "B02", "start": 4.6, "end": 9.6, "visual": "gold outbound, cyan inbound lanes with ships", "camera": "drift 3%", "text_on_screen": "OUTBOUND / INBOUND", "sfx": "radar_ping", "style_skill": "johnny-harris-style"},
  {"id": "S04", "beat": "B03", "start": 9.6, "end": 13.6, "visual": "calipers measure narrowest point", "camera": "pan to gap", "text_on_screen": "NARROWEST POINT ≈ [verified] km", "sfx": "marker, sub_drop", "style_skill": "johnny-harris-style"}
]
```

## Build notes

- Replace the template's schematic `PARTS(u,v)` field with a raster land mask drawn from the clipped GeoJSON, keep `solveGap` logic to place the calipers and check lanes.
- Use equirectangular with standard parallel at the strait's latitude for the sheet; orthographic for the globe.
- Short: M1 + M3 + M4 only, 9:16, slips 1.4×.
