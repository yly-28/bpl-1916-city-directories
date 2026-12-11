# Boston City Directories, 1916 — From Scanned Pages to a Mappable Dataset

**A BU Spark! × Boston Public Library client project** · DS 701, Boston University · Fall 2026

Clients: **Boston Public Library (BPL)** and the **Leventhal Map & Education Center**
Team: Katherine Beaty · Ashna Goel · Yanlun Li · Patrio (Rio) Marcus · Yanlin Wang

> Boston's annual city directories list residents with their occupation, workplace and home address, much like a yearly census. The 1916 volumes are digitized on the Internet Archive, but only as an unstructured "wall of words". Over one semester we turned both 1916 volumes into **406,904 traceable, structured records** and **224,754 geocoded address points**, and delivered a documented pipeline a future team can rerun on another year.

<p align="center">
  <img src="assets/scans/vol1-printed-p161.jpg" alt="Printed page 161 of the 1916 Boston Directory, Vol. 1" width="32%">
  &nbsp;
  <img src="assets/maps/vol1-residential-density.png" alt="Residential density of geocoded Volume 1 addresses" width="40%">
</p>
<p align="center"><sub>Left: a source page (Vol. 1, printed p. 161). Right: the same directory, 1,371 pages later, as geocoded residential density.</sub></p>

---

## At a glance

| | Volume 1 (A–O) | Volume 2 (O–Z) | Total |
| --- | ---: | ---: | ---: |
| Scanned pages processed | 1,371 | 566 | **1,937** |
| Structured records published | 289,150 | 117,754 | **406,904** |
| Records from quarantined (flagged) pages, kept separately | 4,690 | 2,348 | 7,038 |
| Geocoded address entries (home + work) | 160,732 | 64,022 | **224,754** |
| Share of non-empty address fields geocoded | 49.23% | 47.53% | 48.73% |

- **OCR engine chosen on evidence.** Five engines were benchmarked against 1,369 hand-transcribed lines. Tesseract reached a **7.01% character error rate vs. 31.44%** for the Internet Archive's existing text — about 4.5× fewer character errors.
- **Every record is traceable.** Each row keeps the IDs and raw OCR text of the lines it came from, the transformations applied and any review flags, so any value can be checked against the original scan.
- **Honest about uncertainty.** Pages with layout problems are quarantined rather than silently mixed in; geocodes are labelled `not_verified` against historical maps.

## What the client received

| Deliverable | Where |
| --- | --- |
| Structured dataset (40 CSVs, 20-column schema) | Team repository → [`fa26/results/`](https://github.com/BU-Spark/ds-bpl-city-directories/tree/8faa1d2/fa26/results) · sample in [`data/samples/`](data/samples/) |
| Geocoded CSV + GeoJSON + maps for both volumes | Team repository → [`fa26/geocoding_output/`](https://github.com/BU-Spark/ds-bpl-city-directories/tree/8faa1d2/fa26/geocoding_output) · static maps in [`assets/maps/`](assets/maps/) · live interactive maps: [Vol. 1](https://yly-28.github.io/bpl-1916-city-directories/maps/vol1-interactive-map.html), [Vol. 2](https://yly-28.github.io/bpl-1916-city-directories/maps/vol2-interactive-map.html) |
| Reproducible extraction pipeline (OCR → normalization → geocoding) | [`pipeline/`](pipeline/) (snapshot) · [how to rerun](docs/reproduce.md) |
| Accuracy assessment with hand-transcribed ground truth | [`data/ground_truth/`](data/ground_truth/) · [results](docs/results.md#1-ocr-accuracy) |
| Analysis answering the four base questions | [Results & findings](docs/results.md) |
| Final report, final presentation, Demo Day ePoster, detailed documentation | [`reports/`](reports/) |
| Data dictionary | [docs/data-dictionary.md](docs/data-dictionary.md) |

## How it works

```mermaid
flowchart LR
    A[Internet Archive<br/>scans, 2 volumes] --> B[OCR engine<br/>comparison<br/>5 engines + IA baseline]
    GT[Hand-transcribed<br/>ground truth<br/>1,369 lines] --> B
    B -->|Tesseract selected| C[Production OCR<br/>1,937 pages, 20 batches<br/>checkpoints + quarantine]
    C --> D[Normalization<br/>ditto marks, continuations,<br/>abbreviations, field parsing]
    D --> E[(406,904 records<br/>20-column CSV)]
    E --> F[Exploratory analysis<br/>4 base questions]
    E --> G[Geocoding<br/>US Census → reconcile →<br/>Boston SAM fallback]
    G --> H[(CSV + GeoJSON<br/>+ density maps)]
```

| Stage | What we did | Details |
| --- | --- | --- |
| 1. Ground truth | Hand-transcribed printed pp. 161–167 (plus B and C surname samples) to create a benchmark | [Methodology §1](docs/methodology.md#1-ground-truth) |
| 2. Engine evaluation | Tesseract, dots.mocr, EasyOCR, PaddleOCR and Qwen3-VL-2B vs. the IA text, scored by CER/WER with bootstrap intervals | [§2](docs/methodology.md#2-ocr-engine-selection) |
| 3. Production OCR | Pinned Tesseract 5.3.4 profile, page manifests, fixed batch plans, resumable checkpoints, automatic layout quarantine | [§3](docs/methodology.md#3-production-ocr) |
| 4. Normalization | Joined continuation lines, carried surnames down from ditto marks, expanded abbreviations, parsed fields, kept an audit trail | [§4](docs/methodology.md#4-normalization) |
| 5. Analysis & geocoding | Occupation taxonomy, neighborhood and housing analysis; multi-pass geocoding with confidence labels | [§5–6](docs/methodology.md#5-exploratory-analysis) |

## Key findings

| Base question (agreed with the client) | Short answer |
| --- | --- |
| 1. Most common occupations, and where? | **Clerk, widow, laborer and salesman** lead. Life status ("widow", "died") is recorded as an occupation, mostly for women. Engineering and skilled trades concentrate in Dorchester and Roxbury. |
| 2. Do trades cluster spatially? | Yes: apparel, textile and leather trades in **South Boston**; transportation and maritime in **East Boston**; workplaces overall in **Downtown**. |
| 3. Keeping house vs. boarding? | "House" entries outnumber "boards" roughly **3 to 1**. Boarders are concentrated in central Boston; clerical workers board more than most groups. |
| 4. Living outside the central city? | Most listed people lived outside central Boston, mainly in **Roxbury, Dorchester, Charlestown and Jamaica Plain**. |

See [docs/results.md](docs/results.md) for every figure, and [limitations](docs/limitations-and-next-steps.md) before citing a number.

<p align="center">
  <img src="assets/figures/occupation-category-frequency-unfiltered.png" alt="Top 30 occupations" width="45%">
  &nbsp;
  <img src="assets/maps/vol1-workplace-density.png" alt="Workplace density, Volume 1" width="45%">
</p>

## How we worked with the client

We worked in **two-week sprints**, with a **weekly in-person team meeting** (Thursday evenings) and a **client meeting every other week** with Eben English (BPL) and Garrett Dash Nelson (Leventhal Center). Each client meeting ended with feedback that set the next sprint's work, for example:

- *"Keep the original text."* → every record stores the raw OCR lines next to the parsed fields; occupations keep their 1916 wording.
- *"Segmentation errors matter more than character errors."* → quarantine pages whose columns mix, rather than publish them as clean.
- *"Use a real object identifier, and the scan index rather than the printed page."* → records carry `volume_id`, `leaf_num` and `bookreader_index`, so each row links back to the exact Internet Archive image.
- *"Try several models and report what you find."* → a five-engine benchmark instead of a single choice.

| Date (2026) | Milestone |
| --- | --- |
| Sep 24 | Student team kickoff |
| Oct 1 – Oct 2 | Team agreement signed; **client kickoff** — scope and base questions confirmed |
| Oct 16 | Client meeting — Internet Archive API pipeline, field definitions, 70-entry reference sample, 53-entry extraction pilot |
| Oct 30 | Client meeting — 904-entry ground truth, first OCR comparison (Tesseract 3.77% vs. IA 11.22% CER on a pilot page) |
| Nov 13 | Client meeting — five-engine accuracy results; Tesseract chosen; identifier format and geocoder choice discussed |
| Nov 23 – Nov 30 | Production OCR runner merged; both volumes captured and normalized |
| Dec 1 – Dec 3 | EDA figures; Volume 1 and Volume 2 geocoding |
| Dec 4 | **Final client meeting** — results, feedback and hand-off |
| Dec 10 – Dec 11 | Final report; **Demo Day** ePoster |

Full detail: [Process & timeline](docs/process-and-timeline.md) · [Client meeting log](docs/client-meetings.md)

## Team

| Member | Role | Main contributions |
| --- | --- | --- |
| **Katherine Beaty** | Data engineer — data access & quality | Internet Archive API acquisition, accuracy-measurement notebook (CER/WER, bootstrap), Volume 1 normalization run, EDA and visualizations, dataset documentation |
| **Ashna Goel** | Data engineer — sprint planning & geocoding | Sprint planning and task board, ground-truth transcription (C surnames), Volume 2 geocoding pipeline, GeoJSON and maps |
| **Yanlun Li** | Data engineer — extraction & pipeline | Extraction pilot, five-engine OCR comparison, production Tesseract runner, Volume 2 OCR and normalization, repository documentation |
| **Patrio (Rio) Marcus** | Data scientist — analysis & reporting | Field definitions, ground-truth transcription (B surnames), Volume 1 geocoding, report writing |
| **Yanlin Wang** | Data scientist — cleaning & structuring | Reference-sample transcription, normalization and field-extraction script |

With guidance from the BU Spark! staff: Sophie Shan (Project Manager), Nakyeong Kim (Technical Project Manager), Justin Lim (Program Lead), and Daniel Oh and Aidan Smith (Data Science Solutions Engineers).

## Repository guide

```text
.
├── README.md               This page
├── docs/
│   ├── project-brief.md          Client, problem, goals, scope, base questions
│   ├── process-and-timeline.md   Cadence, sprints, milestones, decisions
│   ├── client-meetings.md        Summary of every client meeting and what changed
│   ├── methodology.md            OCR selection, production OCR, normalization, geocoding
│   ├── results.md                Accuracy, coverage and answers to the base questions
│   ├── data-dictionary.md        20-column record schema and geocoding columns
│   ├── limitations-and-next-steps.md
│   └── reproduce.md              Environments and commands to rerun the pipeline
├── reports/                Final report, presentation, ePoster, detailed documentation (PDF)
├── assets/                 Figures, static maps and a sample scan
├── maps/                   Interactive heatmaps (Leaflet/folium HTML)
├── data/
│   ├── ground_truth/             Hand-transcribed benchmark + abbreviation list
│   └── samples/                  First 200 records of one batch per volume; geocoding summaries
└── pipeline/               Code snapshot of the team pipeline (mirrors fa26/ upstream)
```

## Source of truth

This repository is a **presentation package**. The team's working repository is
[BU-Spark/ds-bpl-city-directories](https://github.com/BU-Spark/ds-bpl-city-directories) (branch `dev`); everything here is taken from commit
[`8faa1d2`](https://github.com/BU-Spark/ds-bpl-city-directories/tree/8faa1d2). The full published CSVs (≈135 MB) and geocoding outputs (≈460 MB) stay there.

Source volumes: Internet Archive [Vol. 1 (A–O)](https://archive.org/details/bostonmassachuse1916112samp) and [Vol. 2 (O–Z)](https://archive.org/details/bostonmassachuse19162112samp). The dataset is meant to complement the Leventhal Center's [Atlascope](https://atlascope.leventhalmap.org/).

## License

Code is released under the [GNU General Public License v3.0](LICENSE), the license of the team repository. Directory content is derived from public-domain 1916 volumes digitized by the Internet Archive.
