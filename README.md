# Rotterdam Building Heights

Turns AHN elevation rasters into building heights over a 1.5 x 1.5 km block of
Rotterdam, and shows what has to happen first to make that possible.

## The problem worth reading about

The DTM is bare earth, so it carries no returns underneath buildings. Over this
area only 44.5% of DTM pixels are valid. Subtracting a DTM full of holes from a
DSM gives you a normalised surface with holes exactly where the buildings are,
which is the one place you need it. `elevation_analysis.py` fills the terrain
with a distance transform from the nearest valid ground, then smooths at 41 px
before subtracting.

## Data

| Source | Detail |
|---|---|
| AHN DSM and DTM | PDOK WCS, coverages `dsm_05m` and `dtm_05m`, 0.5 m, EPSG:28992 |
| Building footprints | PDOK BAG WFS, layer `bag:pand` |

AOI 92000, 435800 to 93500, 437300 in RD New. Rasters 3000 x 3000 px. DSM valid
fraction 0.736, DTM valid fraction 0.445.

There is no synthetic fallback. An earlier version of `acquire_ahn.py` wrote a
demonstration raster when PDOK was unreachable; that path was removed, and a
failed download now exits instead of writing fabricated data under a real
filename.

## Results

1,740 of 1,753 footprints measured. Median height 15.49 m, tallest 158.31 m.

Four estimators were compared per footprint:

| Estimator | Median | p90 | Max | Share under 1 m |
|---|---|---|---|---|
| mean | 13.41 | 18.35 | 109.22 | 3.62% |
| median | 14.42 | 19.01 | 104.97 | 4.54% |
| p75 | 15.15 | 20.72 | 153.40 | 3.62% |
| p90 | 15.49 | 22.01 | 158.31 | 2.93% |

p90 is the published one. Mean and median both pull toward eaves and roof
edges, which reads as a shorter building than it is, and they leave more
footprints stranded under 1 m.

## Setup

```bash
pip install geopandas rasterio numpy scipy pandas matplotlib
```

## Running

```bash
python src/acquisition/acquire_ahn.py       # AHN via WCS, BAG via WFS
python src/processing/elevation_analysis.py # nDSM, per building stats, comparison
```

## Outputs

| File | Contents |
|---|---|
| `outputs/tables/building_height_stats.json` | per building height statistics |
| `outputs/tables/estimator_comparison.csv` | the table above |
| `outputs/web/data/buildings.geojson` | footprints with heights, for the map |
| `metadata/acquisition_metadata.json` | what was downloaded and how much of it was valid |

## Dependencies

This project has no requirements file of its own. Its dependencies are declared in the
repository root `pyproject.toml`:

```bash
pip install -e .
```
