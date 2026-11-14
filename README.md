# langtangflow

**Seven hours to the plains:** a slow-motion reconstruction of the 26 August 2026 Langtang Lirung rock-ice avalanche and debris flow, from the collapse to the plains at Gaidakot, 205 km downstream, built only from open data.

![The 2D map following the front through the first hour, from the collapse at 08:37 to 09:30](docs/images/langtangflow.gif)

- **2D map:** https://likrentai.github.io/langtangflow/
- **3D view (desktop):** https://likrentai.github.io/langtangflow/cesium.html
- **Case study:** https://likrentai.github.io/langtangflow/case-study.html ([PDF](docs/case-study.pdf))
- **Video (MP4, 18 s):** [docs/images/langtangflow.mp4](docs/images/langtangflow.mp4)

## What it shows

At 08:37 Nepal time, rock and ice broke away from Langtang Lirung and ran down the Lhende Khola, Bhote Koshi, Trishuli and Narayani rivers.
The pages replay that journey:

- a thin, fast flow at the top that grows wider and slower downstream, in three stages (debris flow, debris flood, muddy flash flood);
- ripples at each town as the front arrives, with reported times in bold and estimated ones marked "~";
- an elevation strip, running counts of the buildings, bridges and hydropower schemes the flow passed, and timed captions;
- before and after Sentinel-2 pictures at five stops;
- an epilogue on the barrier lake that formed, overflowed and drained in the days after.

This is an illustrative reconstruction, not a physical model.
The times at named places come from gauges and reports; the motion between them is designed to match those times.
The case study explains the sources, the method and the limits.

## Repository

| Path | What it is |
|---|---|
| `00river.ipynb` | The river line from OpenStreetMap waterways (Overpass), joined into one 205 km path with networkx |
| `01profile.ipynb` | The river bed elevation from Mapzen Terrarium tiles, and the fall and average speed per stretch |
| `02path.ipynb` | Buildings, bridges, roads, hydropower and dams near the river, from the Geofabrik Nepal extract (pyosmium) |
| `03sentinel.ipynb` | Sentinel-2 dates with the clearest sky at each stop (Earth Search STAC), and the before and after crops |
| `04capture.ipynb` | The stills, filmstrip, GIF and MP4 (Playwright) |
| `data/` | Anchor times with sources (`anchors.csv`) and the summary tables |
| `docs/` | The web pages (GitHub Pages): `index.html` (2D), `cesium.html` (3D), `case-study.html` and the data and images they use |

Large downloads are not in the repository: the Geofabrik extract for Nepal (`nepal-latest.osm.pbf`, about 415 MB), its feature cache, the elevation tiles and the Overpass caches.
The notebooks download them again into `data/raw/`.

## Running it

1. Python 3.12 with: requests, networkx, numpy, pandas, matplotlib, pillow, osmium, pystac-client, rasterio, and for notebook 04 playwright, imageio and imageio-ffmpeg.
2. Run the notebooks in order (00 to 03); each writes its files for the pages into `docs/data/` or `docs/images/`.
3. Serve the pages locally: `python -m http.server 8000` inside `docs`, then open http://localhost:8000.

The 3D view uses a Cesium ion access token restricted to this site and localhost.
To run it elsewhere, put your own token in the `ION_TOKEN` line of `docs/cesium.html`.

## Sources

- Rivers, buildings, bridges, roads and hydropower: © OpenStreetMap contributors (ODbL), via Overpass and Geofabrik.
- Elevation: Mapzen Terrarium tiles (open data on AWS).
- Satellite pictures: contains modified Copernicus Sentinel data 2026, via Earth Search.
- Base maps: Esri World Imagery; Cesium World Terrain and Bing Maps via Cesium ion.
- Times and descriptions: Department of Hydrology and Meteorology, Nepal; ADRC; Ocean Policy Research Institute (Sasakawa Peace Foundation); ICIMOD; USGS; PreventionWeb; Down To Earth; The Kathmandu Post. Every anchor time is listed with its source in `data/anchors.csv`.

This is an independent project, not affiliated with or endorsed by any of the sources.

## Licence

Code: MIT (see `LICENSE`).
Data files made by this project (`data/` and `docs/data/`): CC BY 4.0.
OpenStreetMap-derived data remains under the ODbL; imagery and base maps keep their own terms.

Lik Ren Tai, November 2026
