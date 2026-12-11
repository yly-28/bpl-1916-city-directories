# Results and findings

Read the [limitations](limitations-and-next-steps.md) before quoting a number: records are automated candidates, not verified people, and geocodes are matches against modern address data.

## 1. OCR accuracy

Benchmark: 1,369 hand-transcribed lines, Vol. 1 printed pp. 161–167, *standard* normalization profile.

| Source | CER % | WER % |
| --- | ---: | ---: |
| **Tesseract** (selected) | **7.01** | **14.20** |
| PaddleOCR | 7.50 | 15.09 |
| EasyOCR | 8.56 | 20.40 |
| dots.mocr | 9.55 | 15.69 |
| Internet Archive (existing text) | 31.44 | 39.27 |
| Qwen3-VL-2B | 33.77 | 40.01 |

- Re-running OCR cut character errors by about **4.5×** compared with the text already on the Internet Archive.
- Tesseract vs. PaddleOCR is **not statistically separable** (the paired bootstrap interval includes zero). Tesseract was chosen for its accuracy together with CPU-only operation and stable output.
- For the leading engines, names, occupations and numbers are read correctly 95–98% of the time; **ditto marks** are the largest remaining error source.
- These are text-level results on a 7-page sample, not field-level or full-volume accuracy.

## 2. Coverage

| | Volume 1 (A–O) | Volume 2 (O–Z) | Total |
| --- | ---: | ---: | ---: |
| Selected scans | 1,371 | 566 | 1,937 |
| Main records | 289,150 | 117,754 | 406,904 |
| Records from quarantined pages | 4,690 | 2,348 | 7,038 |
| Geocoded home addresses | 98,419 | 37,214 | 135,633 |
| Geocoded work addresses | 62,313 | 26,808 | 89,121 |
| **Geocoded total** | **160,732** | **64,022** | **224,754** |
| … of which recovered by Boston SAM | 19,838 | 7,970 | 27,808 |
| Share of non-empty address fields geocoded | 49.23% | 47.53% | 48.73% |

Why addresses did not geocode (Volume 1, home addresses): `complex_address` 36,625 · `review_candidate` 25,488 · `insufficient_address` 16,219 · `Tie` 10,121 · `No_Match` 8,757. Full breakdowns are in [`data/samples/`](../data/samples/).

| Volume 1 | Volume 2 |
| --- | --- |
| ![Vol. 1 coverage](../assets/maps/vol1-geocoding-coverage.png) | ![Vol. 2 coverage](../assets/maps/vol2-geocoding-coverage.png) |

## 3. Answers to the base questions

Figures come from the main records of both volumes. Neighborhoods are derived from address text (e.g. `Dor`, `Rox`), not from geocodes.

### Q1. What occupations were most common, and how were they distributed across neighborhoods?

The most frequent listings are **clerk, widow, laborer and salesman**. Life status is recorded as an occupation in the directory, especially for women ("widow", "died"), so these appear in the ranking. Engineering and skilled trades are especially common in **Dorchester and Roxbury**.

![Top 30 occupations](../assets/figures/occupation-category-frequency-unfiltered.png)
![Occupation categories](../assets/figures/occupation-category-frequency-all-records.png)
![Occupation categories by neighborhood](../assets/figures/occupation-frequency-by-neighborhood.png)

### Q2. Do particular trades cluster spatially, and where?

Using location quotients, apparel, textile and leather trades concentrate in **South Boston**, and transportation and maritime work in **East Boston**. The workplace heatmaps show **Downtown** as the dominant employment hub, while residences spread out into the surrounding neighborhoods.

![Spatial concentration of occupations](../assets/figures/spatial-concentration-of-occupations.png)

| Residential density (Vol. 1) | Workplace density (Vol. 1) |
| --- | --- |
| ![](../assets/maps/vol1-residential-density.png) | ![](../assets/maps/vol1-workplace-density.png) |
| **Residential density (Vol. 2)** | **Workplace density (Vol. 2)** |
| ![](../assets/maps/vol2-residential-density.png) | ![](../assets/maps/vol2-workplace-density.png) |

Interactive heatmaps (open in the browser): [Volume 1](https://yly-28.github.io/bpl-1916-city-directories/maps/vol1-interactive-map.html), [Volume 2](https://yly-28.github.io/bpl-1916-city-directories/maps/vol2-interactive-map.html). Source files: [`maps/`](../maps/).

### Q3. What share kept a house versus boarded?

Entries marked **house** outnumber **boards** by roughly **3 to 1** (about 212,000 vs. 67,000). House entries are most common in Dorchester, Roxbury and central Boston; boarders concentrate in central Boston. Sales, skilled-trade, clerical and manual-labor groups mostly keep house, though clerical workers also board in large numbers.

> "House" is the directory's residence notation. It does **not** establish property ownership.

![Housing types](../assets/figures/housing-types.png)
![Housing type by neighborhood](../assets/figures/housing-type-frequency-by-neighborhood.png)
![Housing type by occupation](../assets/figures/housing-type-frequency-by-occupation.png)

### Q4. How many lived outside the city proper, and where?

By the notebook's rule-based definition of "Boston proper" (the central city), more listed people lived **outside** it than inside, mainly in **Roxbury, Dorchester, Charlestown and Jamaica Plain** — neighborhoods annexed to Boston in the 19th century but listed separately in the directory.

![Inside vs. outside Boston proper](../assets/figures/live-inside-boston-proper.png)
![Where people outside Boston proper lived](../assets/figures/neighborhood-concentration-outside-of-boston.png)

Because every address is geocoded as "Boston, MA", residents of other towns (Cambridge, Brookline, Lynn …) are counted from the address text, not placed on the map.
