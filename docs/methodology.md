# Methodology

Code for every stage is in [`pipeline/`](../pipeline/), a snapshot of the team repository's `fa26/` folder.

## 1. Ground truth

Team members hand-transcribed directory lines into a structured sheet, keeping the printed text exactly and adding columns for parsed fields and notes on ditto marks and continued lines.

- **Benchmark:** Vol. 1 printed pages 161–167 ("A" surnames), reviewed to **1,369 lines** used for scoring — [`data/ground_truth/ground_truth_161_167.csv`](../data/ground_truth/ground_truth_161_167.csv).
- **Variety samples:** B surnames and C surnames (p. 388), added after the client asked for coverage across the alphabet.
- **Abbreviations:** transcribed from the volume's own key — [`data/ground_truth/abbrevs.csv`](../data/ground_truth/abbrevs.csv).

## 2. OCR engine selection

Code: [`pipeline/model_comparison/`](../pipeline/model_comparison/)

- **Engines:** Tesseract 5.3.4, dots.mocr, EasyOCR, PaddleOCR, Qwen3-VL-2B, plus the Internet Archive's existing text as a baseline.
- **Sample:** 1,573 lines detected on printed pp. 161–167. Tesseract ran on full pages (PSM 3); the other engines used shared line crops.
- **Scoring** ([`accuracy_measure_pipeline.ipynb`](../pipeline/model_comparison/accuracy_measure_pipeline.ipynb)): both texts are reduced to a normalized word stream (page headers removed, line-end hyphens joined, ditto glyphs unified) and aligned with a word-level edit distance that is free at the OCR end, so OCR text beyond the ground truth isn't counted. The notebook reports CER, WER, substitutions/deletions/insertions, recall by token type (numbers, names, dittos) and paired bootstrap confidence intervals (2,000 resamples).
- **Normalization profiles:** *strict*, *standard*, *no-ditto* and *lenient*, to separate typography noise from real misreadings.
- **Decision:** Tesseract. Its lead over PaddleOCR is within the bootstrap interval, so the choice also weighed CPU-only operation, stable output and the lack of invented text.

## 3. Production OCR

Code: [`pipeline/ocr/`](../pipeline/ocr/) — entry point `run_ocr.py`, package `src/bpl_ocr/`

| Item | Setting |
| --- | --- |
| Engine profile | Tesseract 5.3.4, English `tessdata_best`, OEM 1, full-page PSM 3 |
| Image preparation | Grayscale, 2× Lanczos upscale, 10 px white border |
| Scope | Vol. 1: 1,371 scans in 14 batches · Vol. 2: 566 scans in 6 batches |
| Inputs | Page manifests pin every image URL and checksum; fixed batch plans |
| Resources | 1 CPU core and ≈0.5 GB RAM per worker; ≈20 s and ≈1.7 MB per page; no GPU |

What the runner adds beyond calling Tesseract:

- **Integrity:** verifies its own files (`CHECKSUMS.json`), the engine version and model weights before running.
- **Resumability:** checkpoints per page; rerunning the same command resumes after interruption.
- **Provenance:** keeps native TXT/TSV/hOCR output, coordinates, page identities and source URLs for every line.
- **Quality gate:** layout checks flag pages where the two text columns mix. Those pages are **quarantined** and exported to separate files instead of being silently mixed into the main data.

## 4. Normalization

Code: [`pipeline/normalization/build_normalization.py`](../pipeline/normalization/build_normalization.py) (Python standard library only)

Turns OCR lines into structured record candidates:

1. **Join continuations** — an entry that wraps onto a second printed line ("…530 Atlantic av / h at Lynn") is joined back to its owner, using a small fitted model of continuation likelihood; hyphenated words are rejoined.
2. **Resolve ditto marks** — `"` at the start of a line carries the surname down from the entry above.
3. **Expand abbreviations** — `supt` → superintendent, `av` → avenue, `h` → house, `bds` → boards, `Dor` → Dorchester, and so on.
4. **Parse fields** — surname, given name, occupation, employer/affiliation, work address, home address and residence marker.
5. **Audit trail** — every output row keeps `source_lines`, `raw_lines`, `operations`, `review_flags` and `review_fragment`.

Main and quarantined pages are processed separately, giving 20 main and 20 quarantine CSVs with one shared [20-column schema](data-dictionary.md).

## 5. Exploratory analysis

Code: [`pipeline/visualizations/eda_visualizations.ipynb`](../pipeline/visualizations/eda_visualizations.ipynb)

- Raw occupations are mapped to categories with a hand-built [taxonomy](../pipeline/visualizations/occupations_taxonomy.json), exact matches, historical wording rules and fuzzy matching. Unclear cases go to a review list.
- Neighborhoods are taken from the address text (e.g. `Dor`, `Rox`, `Chsn`) by rule, not from geocoding.
- Spatial concentration uses the **location quotient**: a neighborhood's share of an occupation divided by the city-wide share.

## 6. Geocoding

Code: [`pipeline/geocoding/`](../pipeline/geocoding/) (Vol. 2) and [`pipeline/geocoding_vol1/`](../pipeline/geocoding_vol1/) (Vol. 1)

| Pass | Script | What it does |
| --- | --- | --- |
| 1 | `geocode_1916.py` | Clean each home and work address; send it to the US Census batch geocoder (`Public_AR_Current`, city Boston, MA) |
| 2 | `improve_geocoding.py` | Second pass with better suffix and abbreviation handling |
| 3 | `reconcile_geocoding.py` | Compare both passes conservatively; mark conflicts and ties for review |
| 4 | `sam_fallback.py` | Match remaining addresses against Boston's Street Address Management (SAM) data where a unique modern address exists |
| 5 | `create_final_maps.py` | Heatmaps, density maps, coverage and source charts |

Each point carries a **status**, **source** (pass1 / pass2 / Boston_SAM) and a **confidence label** describing how it was matched, plus `historical_verification = not_verified`. Several locations were spot-checked in Atlascope and Google Maps.
