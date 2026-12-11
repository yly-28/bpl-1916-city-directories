# Reproducing the work

The code in [`pipeline/`](../pipeline/) is a read-only snapshot. To **run** it, use the team repository, which holds the full published data at the same paths the scripts expect (`fa26/…`):

```sh
git lfs install
git clone -b dev https://github.com/BU-Spark/ds-bpl-city-directories.git
cd ds-bpl-city-directories
git checkout 8faa1d2   # the version this package documents
git lfs pull
```

The checkout is about 0.6 GB, mostly geocoding output. Run all commands from its root.

## Environments

| Environment | Used for | Defined in |
| --- | --- | --- |
| **A. Analysis** (pip, Python 3.11) | Normalization, notebooks, geocoding | `requirements.txt` ([copy](../pipeline/requirements.txt)) |
| **B. OCR capture** (conda, pinned) | Re-running Tesseract on the scans | `fa26/ocr/environment.yml`, `fa26/ocr/pyproject.toml` |

```sh
# A. Analysis
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# B. OCR capture (Tesseract 5.3.4 from conda-forge; the runner rejects other versions)
conda env create --prefix .runtime/ocr --file fa26/ocr/environment.yml
conda run --prefix .runtime/ocr python -m pip install -e ./fa26/ocr
```

OCR needs no GPU: one CPU core and about 0.5 GB RAM per worker, about 20 s and 1.7 MB of disk per page. Volume 2 (566 pages) took about 3.1 hours on one worker; Volume 1 is estimated at 7–8 hours. Tested on macOS (Apple silicon); Linux/WSL2 should work once `--check` passes.

## Path 1 — start from the published records (no OCR)

```sh
jupyter lab   # open fa26/visualizations/eda_visualizations.ipynb or
              #      fa26/model_comparison/accuracy_measure_pipeline.ipynb
```

Geocoding (Volume 2; for Volume 1 use `fa26/geocoding_vol1/` and `--volume vol1`). Needs internet access; no API keys.

```sh
python fa26/geocoding/geocode_1916.py --volume vol2
python fa26/geocoding/improve_geocoding.py
python fa26/geocoding/reconcile_geocoding.py
python fa26/geocoding/sam_fallback.py
python fa26/geocoding/create_final_maps.py
```

These overwrite the tracked outputs in `fa26/geocoding_output/`; use `git status` to review.

## Path 2 — full rerun from the scans

```sh
# Preview the plan (no OCR, no files written)
python3 fa26/ocr/run_ocr.py --volume vol2 --assignment worker-vol2 --dry-run
# Verify engine and model weights
conda run --no-capture-output --prefix .runtime/ocr python fa26/ocr/run_ocr.py --volume vol2 --assignment worker-vol2 --check
# Run (re-run the same command to resume) and check progress
conda run --no-capture-output --prefix .runtime/ocr python fa26/ocr/run_ocr.py --volume vol2 --assignment worker-vol2
conda run --no-capture-output --prefix .runtime/ocr python fa26/ocr/run_ocr.py --volume vol2 --assignment worker-vol2 --status
```

Volume 1 uses `--assignment worker-1`, `worker-2` and `worker-3`. Then normalize each batch, keeping main and quarantined pages apart and writing to a new folder:

```sh
mkdir -p .runtime/export/normalized .runtime/export/normalized_quarantined
for b in vol2-001 vol2-002 vol2-003 vol2-004 vol2-005 vol2-006; do
  python fa26/normalization/build_normalization.py \
    fa26/ocr/results/worker-vol2/batches/$b/lines.csv .runtime/export/normalized/$b.csv --audit
  python fa26/normalization/build_normalization.py \
    fa26/ocr/results/worker-vol2/batches/$b/quarantined_lines.csv .runtime/export/normalized_quarantined/$b.csv --audit
done
```

## Applying the pipeline to another year

The OCR stage works on any Boston directory scanned as a standard Internet Archive book item: add a configuration, a page manifest and batch plans; nothing in the 1916 files changes.

| IA item | Year | Result |
| --- | --- | --- |
| `bostonmassachuse1916112samp`, `bostonmassachuse19162112samp` | 1916 | Full production run |
| `bostondirectoryi60bost` (Vol. 1, A–K) | 1960 | Two-page pilot ran end to end with no code changes in about 40 s; normalization missed 1960 conventions (`--` as ditto, `r` as residence) |
| `bd-1895` (Boston Athenaeum series) | 1895 | Needs a small change in `bpl_ocr/manifest.py`: the item's page-number metadata names a different identifier |

Steps, in short:

1. Check the item has `<prefix>_scandata.xml`, `<prefix>_page_numbers.json` and `<prefix>_jp2.zip`.
2. Copy `fa26/ocr/config/vol2.json`; set a `volume_id` containing the year, the IA file names and the residential leaf range; clear the 1916-specific lists. Leave the `ocr` block unchanged.
3. Build the manifest and batch plans with `bpl_ocr.manifest.prepare_manifest` and `bpl_ocr.project.partition` (downloads metadata only).
4. Run a 2–5 page pilot with `python -m bpl_ocr run-assignment`, inspect the output, then run the volume.
5. Copy and adapt the normalization rule tables (`DITTO`, `MARKER`, `ABBREVIATIONS`, `PLACES`) from the new volume's abbreviation key; hand-check a pilot page.
6. Copy the geocoding folder and update volume names; expect fewer matches for older years.
7. Keep each year in its own results folder or filter on `Year`.

The team repository's README has the complete commands for each step.
