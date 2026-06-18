# LAU Vector Tiles — Generation Guide

This guide explains how to generate vector tiles from a LAU GeoJSON or GeoPackage (.gpkg) file and serve them locally for use in a MapLibre GL JS map.

Two approaches are covered: **GDAL (Windows via OSGeo4W/QGIS)** and **tippecanoe (macOS/Linux)**.

---

## Windows — GDAL via OSGeo4W

QGIS installs GDAL automatically. Dont use regular PowerShell — `ogr2ogr` is only available in the **OSGeo4W Shell**.

### Open the OSGeo4W Shell

Search for **OSGeo4W Shell** in the Windows Start menu, or launch it directly:

```
C:\Users\<you>\AppData\Local\Programs\OSGeo4W\OSGeo4W.bat
```

Verify GDAL is available:

```bash
ogr2ogr --version
# Should print something like: GDAL 3.11.4 "Eganville", released 2025/09/04
```

### Generate tiles

GDAL's `ogr2ogr` supports both GeoJSON and GeoPackage (`.gpkg`) formats natively. You can use them interchangeably as input.

Navigate to the folder containing your source file, then run (all on one line — no backslash continuations in this shell):

```bash
cd C:\path\to\your\project

# Using GeoJSON input:
rmdir /s /q tiles && ogr2ogr -f MVT ./tiles LAU_RG_01M_2024_4326.geojson -dsco MINZOOM=0 -dsco MAXZOOM=10 -dsco COMPRESS=NO

# Using GeoPackage input:
ogr2ogr -overwrite -f MVT ./vectortiles/output/tiles ./vectortiles/input/acc_lau_2024_evcs_2024_avg_dist.gpkg -dsco MINZOOM=0 -dsco MAXZOOM=10 -dsco COMPRESS=NO

# Advanced: Generate with valid geometries and specific zoom parameters (GeoPackage example):
rmdir /s /q tiles && ogr2ogr -f MVT ./tiles LAU_RG_01M_2024_4326.gpkg -dsco MINZOOM=4 -dsco MAXZOOM=10 -dsco EXTENT=8192 -dsco BUFFER=256 COMPRESS=NO -makevalid
```

This creates a `tiles/` folder with the structure `tiles/{z}/{x}/{y}.pbf`.

> **Note:** The zoom range in the tiles is the _available_ range. You control the _visible_ range separately in your MapLibre map (see Step 2).

---

## macOS / Linux — tippecanoe

**macOS:**

```bash
brew install tippecanoe
```

**Ubuntu / Debian:**

```bash
sudo apt-get install build-essential libsqlite3-dev zlib1g-dev
git clone https://github.com/felt/tippecanoe.git
cd tippecanoe
make -j
sudo make install
```

### Generate tiles

Tippecanoe does not support GeoPackage (`.gpkg`) files natively. If using a GeoPackage, you have two options:

#### Option A: Pre-convert to GeoJSON (with coordinate reprojection if needed)

First, convert the `.gpkg` to a `.geojson` file (ensuring output projection is EPSG:4326):

```bash
ogr2ogr -f GeoJSON -t_srs EPSG:4326 lau.geojson lau.gpkg
```

Then, run Tippecanoe on the generated `geojson` file:

```bash
tippecanoe \
  -o lau.mbtiles \
  --force \
  --minimum-zoom=0 \
  --maximum-zoom=14 \
  --drop-densest-as-needed \
  -l lau \
  lau.geojson
```

#### Option B: Stream directly without creating intermediate files

Use `ogr2ogr` to export to stdout as GeoJSON, and pipe it directly to `tippecanoe`:

```bash
ogr2ogr -f GeoJSON -t_srs EPSG:4326 /vsistdout/ lau.gpkg | tippecanoe \
  -o lau.mbtiles \
  --force \
  --minimum-zoom=0 \
  --maximum-zoom=14 \
  --drop-densest-as-needed \
  -l lau
```

#### Extract Tiles

Once you have the `lau.mbtiles` file (from either option), extract it to a static tile directory:

```bash
tile-join --no-tile-compression -e ./tiles lau.mbtiles
```

---

## Step 1 — Serve tiles locally

Once you have your `tiles/` folder, serve it with any static file server. The quickest option with Node.js:

```bash
npx serve ./tiles --cors
```

Your tiles will be available at `http://localhost:3000/{z}/{x}/{y}.pbf`.

---

## Step 2 — Use in MapLibre GL JS

Add the tiles as a vector source and control visibility zoom range with `minzoom` / `maxzoom` on the layer:

```js
map.on("load", () => {
  map.addSource("lau", {
    type: "vector",
    tiles: ["http://localhost:3000/{z}/{x}/{y}.pbf"],
    minzoom: 0,
    maxzoom: 14,
  });

  // Fill layer — control visibility zoom range here, independently of the tile range
  map.addLayer({
    id: "lau-fills",
    type: "fill",
    source: "lau",
    "source-layer": "lau", // must match the -l value used in tippecanoe
    minzoom: 3, // only show fills from zoom 3
    maxzoom: 14,
    paint: {
      "fill-color": "#3a86ff",
      "fill-opacity": 0.4,
    },
  });

  // Border layer
  map.addLayer({
    id: "lau-borders",
    type: "line",
    source: "lau",
    "source-layer": "lau",
    minzoom: 3,
    maxzoom: 14,
    paint: {
      "line-color": "#1d3557",
      "line-width": 0.5,
    },
  });
});
```

### Adding a tooltip on hover

```js
const popup = new maplibregl.Popup({ closeButton: false, closeOnClick: false });

map.on("mouseenter", "lau-fills", () => {
  map.getCanvas().style.cursor = "pointer";
});

map.on("mousemove", "lau-fills", (e) => {
  const props = e.features[0].properties;
  popup
    .setLngLat(e.lngLat)
    .setHTML(`<strong>${props.LAU_NAME}</strong><br>${props.LAU_ID}`)
    .addTo(map);
});

map.on("mouseleave", "lau-fills", () => {
  map.getCanvas().style.cursor = "";
  popup.remove();
});
```

---

## Troubleshooting

**`ogr2ogr` not found**
Make sure you're using the **OSGeo4W Shell**, not regular PowerShell or Command Prompt.

**Tiles appear empty in MapLibre**
Check that `'source-layer'` matches the layer name embedded in the tiles. With GDAL's MVT driver this defaults to the input filename without extension (e.g. `lau`).

**Features missing at low zoom levels**
GDAL simplifies geometry at low zooms automatically. This is expected behaviour.

**GeoJSON is in the wrong CRS**
Both GDAL and tippecanoe require EPSG:4326. Reproject first:

```bash
ogr2ogr -f GeoJSON -t_srs EPSG:4326 lau_4326.geojson lau_3857.geojson
```
