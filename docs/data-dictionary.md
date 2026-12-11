# Data dictionary

## One record, end to end

Two printed lines on Vol. 1, printed p. 161 (scan leaf 163), as read by OCR:

```text
« David J (Aaron & Bartlett) lawyer 40 Court
rm 1002 h 1254 Commonwealth av
```

become one row:

| Column | Value |
| --- | --- |
| `volume_id` | `boston-1916-vol1-ao` |
| `leaf_num` / `bookreader_index` / `printed_page` | `163` / `162` / `161` |
| `Surname` | `Aaron` *(carried down from the ditto mark «)* |
| `Given name` | `David J` |
| `Occupation` | `lawyer` |
| `Employer / affiliation` | `Aaron & Bartlett` |
| `Work address` | `40 Court room 1002` |
| `Home address` | `1254 Commonwealth avenue` |
| `Residence marker` | `house` |
| `operations` | `["expand_surname", "join_address"]` |
| `review_flags` | `inferred_join|inferred_surname` |

The raw OCR lines and their IDs stay in the row (`raw_lines`, `source_lines`), so a reviewer can open the scan and check, for example, whether "1254" was printed as "125A" — one of the address-digit errors we reported to the client.

## Published record schema (20 columns)

Applies to every main and quarantine CSV. Files are UTF-8 with BOM; values are strings.

| # | Column | Meaning |
| ---: | --- | --- |
| 1 | `volume_id` | Volume identifier, e.g. `boston-1916-vol2-oz` |
| 2 | `page_id` | Page identity carried from the OCR capture |
| 3 | `leaf_num` | Physical scan leaf number within the Internet Archive item |
| 4 | `bookreader_index` | Internet Archive BookReader index — use it to build a link to the page image |
| 5 | `printed_page` | Printed page label, including composite labels (e.g. `2099-2143`) |
| 6 | `Year` | Publication year, from the volume identifier |
| 7 | `Page` | Printed page label for tabular use |
| 8 | `Surname` | Parsed or ditto-expanded surname or firm name |
| 9 | `Given name` | Given names or initials |
| 10 | `Occupation` | Occupation text, abbreviations expanded, wording otherwise as printed |
| 11 | `Employer / affiliation` | Employer or affiliation |
| 12 | `Work address` | Work address |
| 13 | `Home address` | Residence address |
| 14 | `Residence marker` | `house` (h), `boards` (bds), `resides` (r), … |
| 15 | `Transcription` | Full normalized and expanded record text |
| 16 | `source_lines` | JSON array of contributing OCR line IDs |
| 17 | `raw_lines` | JSON array of the raw OCR strings |
| 18 | `operations` | JSON array of normalization steps applied |
| 19 | `review_flags` | Pipe-delimited reasons a human might want to check the row |
| 20 | `review_fragment` | Detached or uncertain text kept for review |

**Recommended key across volumes:** `(volume_id, leaf_num)`; keep composite page labels as strings.

### Common `review_flags`

| Flag | Meaning |
| --- | --- |
| `inferred_surname` | Surname filled in from a ditto mark or context |
| `inferred_join` | Two printed lines joined into one entry |
| `business_entry` | Looks like a firm rather than a person |
| `no_name_found` | No name could be parsed |
| `possible_continuation`, `uncertain_start`, `check_context` | The row may belong to a neighboring entry — check the scan |

`inferred_*` flags record what the normalizer did; they are not errors.

## Geocoding columns

The final geocoded CSVs contain the 20 columns above plus, for each of `Home_` and `Work_`, the final `*_delivery_*` columns:

| Suffix | Meaning |
| --- | --- |
| `_delivery_status` | `candidate_match`, or why there is no point: `missing`, `complex_address`, `insufficient_address`, `review_candidate`, `review_mismatch`, `review_coordinate_conflict`, `Tie`, `No_Match` |
| `_delivery_source` | `pass1`, `pass2` or `Boston_SAM` |
| `_delivery_confidence` | How the match was made, e.g. `agreement_candidate`, `explicit_suffix_candidate`, `sam_unique_modern_address` (a label, not a probability) |
| `_delivery_longitude`, `_delivery_latitude` | WGS84 decimal degrees |
| `_delivery_matched_address` | The modern address matched |
| `_delivery_historical_verification` | `not_verified` for every row |

The GeoJSON has one Point per geocoded address with properties `record_id`, `address_type`, `occupation`, `source`, `confidence` and `historical_verification`.

## Other tables in this repository

| File | Contents |
| --- | --- |
| [`data/ground_truth/ground_truth_161_167.csv`](../data/ground_truth/ground_truth_161_167.csv) | Hand-transcribed benchmark lines with identifiers (`1916-161-001` …) |
| [`data/ground_truth/abbrevs.csv`](../data/ground_truth/abbrevs.csv) | Abbreviation key from the 1916 volume |
| [`data/samples/*-first-200-records.csv`](../data/samples/) | First 200 published records of batch 001 of each volume |
| [`data/samples/*-geocoding-summary.csv`](../data/samples/) | Geocoding counts by address type, status and source |
