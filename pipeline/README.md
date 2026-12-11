# Pipeline code snapshot

This folder mirrors the `fa26/` folder of the team repository
[BU-Spark/ds-bpl-city-directories](https://github.com/BU-Spark/ds-bpl-city-directories/tree/8faa1d2/fa26) at commit `8faa1d2` (branch `dev`), with code, configuration and notebooks only. Large data (published CSVs, geocoding outputs, scan images, the 13 MB IA text baseline) is left in the team repository.

Scripts use paths relative to the team repository (`fa26/results/…`), so **run them from a clone of that repository**, as described in [docs/reproduce.md](../docs/reproduce.md).

| Folder | Stage | Entry point |
| --- | --- | --- |
| [`data_acquisition/`](data_acquisition/) | Internet Archive API access (historical notebook) | `api_data_extraction_pipeline.ipynb` |
| [`model_comparison/`](model_comparison/) | Five-engine OCR comparison and accuracy evaluation | `accuracy_measure_pipeline.ipynb`, `method/ocr_pipeline.py` |
| [`ocr/`](ocr/) | Production Tesseract runner, manifests, batch plans | `run_ocr.py`, `src/bpl_ocr/` |
| [`normalization/`](normalization/) | OCR lines → 20-column records | `build_normalization.py` |
| [`visualizations/`](visualizations/) | EDA and occupation taxonomy | `eda_visualizations.ipynb` |
| [`geocoding/`](geocoding/) | Volume 2 geocoding | `geocode_1916.py` → `create_final_maps.py` |
| [`geocoding_vol1/`](geocoding_vol1/) | Volume 1 geocoding | same sequence |
| [`requirements.txt`](requirements.txt) | Pinned analysis environment | — |

Each folder's own README is the team's original documentation; links in those files that point outside this snapshot refer to the team repository.
