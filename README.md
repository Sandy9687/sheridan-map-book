# Automated county map book: Sheridan County, Wyoming

A 27-page parcel map book for Sheridan County, Wyoming, built by one Jupyter notebook from public data. It works like ArcGIS Pro's Map Series or the QGIS Atlas, written in Python so the whole process is open and can be rerun whenever the county updates its parcel layer.

![County sheet B3](outputs/preview_B3.png)

## What the book contains

- **Key map (page 1):** every sheet outlined and named, with a table of contents.
- **County series (17 sheets):** 1 inch = 2 miles (1:126,720), 16 × 15 miles per sheet.
- **Town detail series (9 sheets):** 1 inch = 2,000 feet (1:24,000) for the four incorporated towns. That is 6 sheets for the City of Sheridan and 1 each for Ranchester, Dayton and Clearmont.

Each map sheet shows:
- parcel lines, land status, roads, streams and lakes, town limits, PLSS townships (county series) and USGS shaded relief;
- a title block, a locator map, a legend, a scale bar and a north arrow;
- tabs on each edge that name the neighboring sheet;
- the data sources and the download date.

Output: [`outputs/sheridan-county-map-book.pdf`](outputs/sheridan-county-map-book.pdf) (12.5 MB, US Letter landscape). Print at 100% for a true scale.

## Data (all public, no login or key)

| Layer | Source |
|---|---|
| Parcels (shape and land type only) | Sheridan County public ArcGIS feature service |
| Roads, water areas, streams, places | Census TIGER/Line 2024 |
| County boundaries | Census cartographic boundary file 2024 (1:500,000) |
| Land status | BLM Wyoming Surface Management Agency |
| Townships | BLM PLSS CadNSDI |
| Shaded relief | USGS 3DEP elevation image service (Hillshade Gray) |

**Privacy.** The county parcel layer also holds owner names, mailing addresses and parcel numbers. The notebook asks the service for only the parcel shape and two land-type fields, and it checks that nothing else came back. No owner, address or parcel number is downloaded or printed.

## Open `map_book.ipynb`

The notebook has 10 short sections. Each one explains what it does and why.

1. Setup: projection, page size, and the scale math that sets each sheet's ground size
2. Download the layers (paged ArcGIS queries, cached TIGER files)
3. Prepare the layers: land status classes, road classes, towns, unique parcel linework
4. Sheet grids and neighbor links
5. Shaded relief for each sheet
6. Labels without collisions
7. Drawing one sheet
8. The key map
9. Build the book (PDF, sheet index CSV and GeoJSON)
10. Check the book: coverage, scale and neighbor links

## Checks (run of 23 December 2026)

- Every part of the county falls on a county sheet, and each town falls entirely on its own detail sheets.
- Every sheet's ground width divided by the printed frame width equals the series scale.
- All 64 neighbor links point back, and every county sheet has at least one neighbor.

## Making the PDF small

The first build was 33 MB. Four changes brought it to 12.5 MB without visible change on paper:
- clipping land status to each sheet instead of drawing the whole county on every page;
- drawing each layer as one compound path;
- simplifying the densified PLSS lines and the locator's county outlines once;
- blending the shaded relief into a light gray image before it is embedded.

## Other outputs

- `outputs/sheet_index.csv` and `outputs/sheet_index.geojson`: the index layer (sheet, series, page, extent, neighbors, miles of parcel line and road per sheet).
- `outputs/preview_*.png`: preview images of four pages.
- `outputs/summary.json`: the numbers above.

## Run it

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace map_book.ipynb
```

The first run downloads about 46 MB and 26 relief images, which takes about four minutes. Later runs use the cache in `data/raw/` and rebuild the book in about one minute.

## Limits

- TIGER roads and BLM land status are national or statewide layers. A county office would use its own road centerlines and its own land records.
- Labels are placed by simple rules: one label per name per sheet, with no overlaps. A cartographer would still adjust a few by hand.
- Parcel lines are for reference only and are not a survey.
