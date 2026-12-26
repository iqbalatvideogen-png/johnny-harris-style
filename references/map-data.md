# Map data: sources, licences, projections, Canvas drawing

Shared reference for `johnny-harris-style`, `kings-and-generals-war-map-style` and `vox-style`.

## 1. Sources and licences

| Source | What | Licence | Credit line |
| --- | --- | --- | --- |
| Natural Earth (naturalearthdata.com) | Coastlines, land, countries, admin-1, rivers, lakes, populated places, at 1:110m / 1:50m / 1:10m | Public domain | "Made with Natural Earth" (courtesy, not required) |
| OpenStreetMap (openstreetmap.org) via Geofabrik extracts or Overpass API | Roads, rail, ports, buildings, detailed coastline | ODbL 1.0 | "© OpenStreetMap contributors" visible on screen or in credits; derived databases stay ODbL |
| NASA Visible Earth / Blue Marble / Black Marble | Global imagery, night lights | Public domain (NASA media), check each item's page | "NASA Earth Observatory" |
| Terrain tiles on AWS (Mapzen/Tilezen "terrarium" and "normal" PNG tiles, `s3.amazonaws.com/elevation-tiles-prod`) | Elevation for hillshade | Mixed open sources (SRTM, ETOPO1, GMTED etc.); attribution required, see the dataset's attribution doc | "Terrain tiles: Mapzen/Tilezen, sources incl. SRTM, ETOPO1" |
| SRTM / Copernicus DEM GLO-30 | Elevation rasters | SRTM public domain; Copernicus free with attribution | As per provider |
| Historical boundaries (e.g. academic shapefiles) | Past borders | Varies: check each | As required |

Rules: record source, licence, version and download date in `review/credits.md`. Never ship ODbL-derived data without attribution. Never hot-link tiles during render: download once into `scenes/data/` (small) or bake to an image.

## 2. Getting small geometry

1. Download the Natural Earth layer at the coarsest scale that looks right at the shot's zoom (110m for globes, 50m for continents, 10m for regions).
2. Clip and simplify with mapshaper (CLI, MPL licence):
   `mapshaper ne_10m_coastline.shp -clip bbox=50,22,60,30 -simplify 8% keep-shapes -o format=geojson precision=0.001 coast.json`
3. Keep each file under ~200 KB. Store in `scenes/data/` and load with `fetch` before `ready` resolves, or inline as a JS constant.
4. For OSM features use an Overpass query bounded to the area, export GeoJSON, simplify the same way.

Templates in this library ship only tiny hand-made or procedural geometry; swap in real files per project.

## 3. Projections

| Use | Projection | Formula sketch (λ lon, φ lat in radians) |
| --- | --- | --- |
| Globe shots | Orthographic centred at (λ0, φ0) | x = cosφ sin(λ−λ0); y = cosφ0 sinφ − sinφ0 cosφ cos(λ−λ0); visible if cos c = sinφ0 sinφ + cosφ0 cosφ cos(λ−λ0) > 0 |
| Regional maps (< 1500 km) | Equirectangular with standard parallel φ1 | x = (λ−λ0) cosφ1; y = φ |
| Web-style street maps | Web Mercator | x = λ; y = ln(tan(π/4 + φ/2)) |
| Comparing country sizes | Equal Earth or Lambert azimuthal equal-area | use d3-geo or proj4js |
| Polar routes | Azimuthal equidistant | distances from centre are true |

Distances: compute great-circle distance with haversine, `d = 2R asin(sqrt(sin²(Δφ/2) + cosφ1 cosφ2 sin²(Δλ/2)))`, R = 6371 km. Never measure pixels.

Libraries (optional, MIT/BSD): d3-geo for projections and clipping, proj4js for EPSG codes, topojson-client to shrink files.

## 4. Drawing GeoJSON in Canvas2D

```js
// project: (lon, lat) -> [x, y] in pixels, already including camera scale/offset
function drawGeo(ctx, geo, project, { fill, stroke, width = 2 }) {
  const rings = [];
  for (const f of geo.features) {
    const g = f.geometry;
    const polys = g.type === 'Polygon' ? [g.coordinates] : g.type === 'MultiPolygon' ? g.coordinates : [];
    for (const poly of polys) for (const ring of poly) rings.push(ring);
    if (g.type === 'LineString') rings.push(g.coordinates);
    if (g.type === 'MultiLineString') rings.push(...g.coordinates);
  }
  ctx.beginPath();
  for (const ring of rings) ring.forEach(([lon, lat], i) => { const [x, y] = project(lon, lat); i ? ctx.lineTo(x, y) : ctx.moveTo(x, y); });
  if (fill) { ctx.fillStyle = fill; ctx.fill('evenodd'); }   // evenodd keeps lakes/holes open
  if (stroke) { ctx.strokeStyle = stroke; ctx.lineWidth = width; ctx.lineJoin = 'round'; ctx.stroke(); }
}
```

Tips:
- Densify long edges (insert points every 1–2°) before orthographic projection so curves follow the sphere.
- For the globe, clip each ring to the visible hemisphere; points beyond the limb are clamped to the horizon circle (see the template's `LAND` drawing).
- Antimeridian: split rings that jump more than 180° in longitude.
- Bake static layers (land, relief, grain) into offscreen canvases once; per frame only transform and draw them.
- For coast-following labels, compute the polygon centroid or use a hand-placed anchor in open water.
- Use a land mask (offscreen canvas or signed-distance field) to test that routes stay at sea.

## 5. Relief from elevation

1. Fetch the terrarium tile(s) for the area once; decode height = (R·256 + G + B/256) − 32768 metres.
2. Hillshade: for each pixel compute the normal from neighbours, shade = max(0, n·L) with light from the north-west at 45°.
3. Multiply hillshade over land fill at 30–50 %; add contour lines with marching squares every N metres.
4. Without network access, generate procedural relief from seeded fbm (as the templates do) and label the map "schematic".

## 6. Hand-drawn geometry (no network at render time)

When the film may not fetch data, draw simplified outlines by hand as `[lon, lat]` rings (0.1° precision is enough at region scale) and label the map "simplified" or "approximate". The demo (`examples/demo/demo.html`) does this for the Gulf. Lessons from it:

- **Equirectangular camera.** For regions under ~25° across, `x = W/2 + (lon - lon0)·cos(lat_mid)·k`, `y = H/2 - (lat - lat0)·k`, with `k` in px per degree. Key the camera as `[t, lon0, lat0, k]` and interpolate `k` in log space so a 10× zoom feels even.
- **Winding.** Several rings in one `Path2D` with the `nonzero` rule punch holes where an island ring overlaps the mainland ring and runs the other way. Normalise every ring to one winding (signed area) and draw small islands as ellipses in the same direction (`ellipse(..., 0, 2π, true)`). Use `evenodd` only for real lakes.
- **Relief texture.** A procedural tile repeated with `createPattern` shows square seams, because fbm is not periodic. Bake one image for the whole map extent and stretch it with `drawImage` to the projected corners; it softens at high zoom, which reads as distance blur.
- **Depth bands.** Stroke the land path 2–3 times with wide, lighter teal lines (0.09–0.34° wide) under the land fill: it gives shallow-water bands for free.
- **Measure on the sphere.** Put the caliper ends on named points (an island, a cape) and check them with haversine; show the verified, rounded number, not the raw computed one.
- **Keep the caption band free.** Source slips sit at y ≤ 900 in 16:9 and only while their corner is not needed by another slip.
