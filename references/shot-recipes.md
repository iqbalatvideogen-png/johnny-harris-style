# Shot recipes (geopolitical maps)

## M1 Globe to pin (3.7 s)
- 0.0 paper globe centred, slow spin begins. 0.4 graticule fades in.
- 1.6 spin eases out with the target under the camera. 2.0 red pin drops (bounce 0.2 s, `stamp`), ring pulse 0.6 s.
- 2.4 title lines slide in (left in 16:9, top in 9:16), key word on gold brush.

## M2 Dive (1 s)
- Exponential zoom to 8× on the pin while the globe cross-fades to the relief sheet at 60 % of the move. `whoosh` starts 0.2 s early.

## M3 Lanes (5 s)
- Sheet at region scale, drift 3 %. 0.3 lanes draw from the strait outward (0.8 s each, gold then cyan).
- Ship ticks move at constant speed; 16 per lane, spaced evenly.
- 2.0 lane slips appear in open sea ("OUTBOUND", "INBOUND").

## M4 Measure (4 s)
- Camera pans to the narrowest point. 0.4 caliper arms open and lock on both coasts (`marker`).
- 1.2 measurement slip with value and "approx." (`sub_drop`). Hold 2 s.

## M5 Pull back to routes (4 s)
- Zoom out 2.5× over 2 s. Three alternative routes draw in gold with slips at their ends.
- Closing line on a dark strip; source slip bottom.

## M6 Border reveal (4 s)
- Dashed border draws along its length (1.5 s). Country names fade in, then a highlight fill pulses once on the subject country.

## M7 Street-scale insert (3 s)
- Picture-in-picture circle (30 % of frame) with the OSM street plan; ink ring; leader to the main map.

## M8 Satellite reveal (3 s)
- Cross-fade from paper land to a NASA image clip of the same area, keeping coastline strokes on top. Credit slip.

## M9 Presenter bridge (2–6 s)
- Map freezes and darkens 40 % behind an on-camera presenter clip (from the creator). Slip with the next question.

## M10 Distance race (5 s)
- Two routes animate simultaneously with counters (km and days) beside each; both counters use verified values.

## M11 Converge on one exit (4 s)
- Region scale. Terminal dots pop along both coasts (0.12 s stagger, `pop`), with an "approximate" slip.
- 1.0 each terminal sends a faint dashed track to the main sea axis, then down the axis through the chokepoint; 2–3 tanker ticks ride each track.
- 1.5 one short slip ("ONE WAY OUT"). Then push in to the strait so the next shot can show the lanes.

## M12 The bypass check (4 s)
- After the payoff, pull back to region scale (log-space zoom). Bypass pipelines draw as thick dashed gold lines over land; an arrowhead where a line leaves frame.
- Slip says what the bypass can and cannot do ("only part of the flow"). Closing line on a dark strip; source slip back in the free corner.

## Timing used by the demo (42 s)
`examples/demo/demo.html`: M1 (0–4.6) → M2 → region labels + M11 (4.6–15.2) → push in + M3 (15.2–23.4) → M4 (23.4–27.8) → big-number slip during the pull-back (28–31.6) → M12 (31.6–42).
