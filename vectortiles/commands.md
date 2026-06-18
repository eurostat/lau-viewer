## charging points:

### Go to working directory

In OSGeo4W shell, cd lau-viewer

### Tile your dataset

#### EPSG 3035:

rmdir /s /q vectortiles\output\3035/ & ogr2ogr -f MVT ./vectortiles/output/3035 ./vectortiles/input/acc_lau_2024_evcs_2024_avg_dist.gpkg -nln acc_lau_2024_evcs_2024_avg_dist -dsco TILING_SCHEME="EPSG:3035,0,6000000,40075016.6856" -dsco MINZOOM=0 -dsco MAXZOOM=10 -dsco EXTENT=8192 -dsco BUFFER=256 -dsco COMPRESS=NO -dsco MAX_SIZE=50000000 -dsco SIMPLIFICATION=0 -makevalid

#### EPSG 3857:

rmdir /s /q vectortiles\output\3857 & ogr2ogr -f MVT ./vectortiles/output/3857 ./vectortiles/input/acc_lau_2024_evcs_2024_avg_distEPSG3857.gpkg -nln acc_lau_2024_evcs_2024_avg_dist -dsco MINZOOM=0 -dsco MAXZOOM=10 -dsco EXTENT=8192 -dsco BUFFER=256 -dsco COMPRESS=NO -dsco MAX_SIZE=50000000 -dsco SIMPLIFICATION=0 -makevalid

- Serve tiles locally
  npx serve output/tiles --cors

- Observe!
  Serve and navigate to openlayers/index.html or maplibre/index.html
