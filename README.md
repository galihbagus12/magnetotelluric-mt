# Magnetotelluric Data

![Project banner](assets/banner.svg)

Magnetotelluric EDI visualization with mtpy.

**Project status:** PARTIAL

## How to run

```bash
# from this repository root
jupyter notebook
```

## Special dependencies

`mtpy` and `folium` (optional, not in the default requirements). Both imports degrade gracefully: cells are skipped with a message when unavailable.

## Data

| File | Status |
|---|---|
| `mt_station_sfm049.edi` | PRESENT |
| `mt_station_mvx003.edi` | PRESENT |

See `DATA_MANIFEST.md` for original paths and next actions.

## Notebooks

| Notebook | Status | Notes |
|---|---|---|
| `mtpy_mvx003_visualization.ipynb` | OPTIONAL LIBRARY | Needs library `mtpy` |
| `mtpy_sfm049_visualization.ipynb` | OPTIONAL LIBRARY | Needs library `mtpy` |

## Generated figures

![Apparent resistivity derived from the EDI impedance sections.](assets/figures/mt_apparent_resistivity.png)

*Apparent resistivity derived from the EDI impedance sections. Source: `mt_station_sfm049.edi`.*


## Notes

- Notebook outputs were cleared to keep the repository small; rerun a notebook to regenerate plots.
