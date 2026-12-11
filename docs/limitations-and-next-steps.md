# Limitations and next steps

## Known limitations

**Records are not people.** Rows include businesses, notices and occasional page headers. Row counts are not census counts and should not be used to make claims about people the directory did not list.

**OCR and layout.** Character errors remain, especially in names and address digits. Some pages mix text from the two columns; these were quarantined (for example 14 pages in Volume 2) and their records published separately for review.

**Automated parsing.** Ditto-mark surnames, joined lines and parsed fields are inferred. Check `operations` and `review_flags` before relying on a field. Because model selection took a large share of the semester, normalization had less time than it deserved; some lines are still incomplete or split awkwardly.

**Accuracy scope.** Accuracy was measured at the text level on a 7-page sample. Field-level accuracy across the full volumes was not measured.

**Geocoding.**
- Matches use **present-day** address data. Streets renamed or demolished since 1916 (for example in the West End) match less often or to the wrong place.
- Every address is queried as "Boston, MA", so addresses in other towns (Cambridge, Brookline, …) are not placed in their real town.
- Ambiguous names (several "Washington Streets"), place names read as streets ("Stoneham") and incomplete addresses ("93") remain unresolved; over a hundred thousand such entries need manual review.
- About half of the non-empty address fields were geocoded. Historical verification was limited to spot checks.

**Not delivered from the original wish list.** Per-field confidence scores for occupation, address, residence type and neighborhood; separate as-is and normalized neighborhood fields.

**Historical context.** The source reflects the biases of a 1916 commercial directory, including who was listed and how. "House" is a residence notation, not proof of ownership.

## Recommendations for the next team (1914 directory and beyond)

1. **Keep Tesseract** with the pinned profile unless a new engine shows a clear improvement; use the existing accuracy notebook and ground truth to test any candidate.
2. **Spend the time on normalization.** Model selection is done; the biggest gains are now in entry segmentation, continuation joining and ditto handling. Year-specific rules (ditto mark, residence markers, abbreviations) live at the top of the normalization script — copy it per year.
3. **Improve addresses before geocoding:** better address extraction, explicit handling of out-of-Boston towns, and recovering addresses that are missing or split.
4. **Validate geocodes historically** with Atlascope and historical street maps, and, as the client suggested, compare several geocoders and map the spread of candidate locations.
5. **Measure field-level accuracy** on a hand-checked sample of parsed records, not only text accuracy.
6. **Future directions named in the charter:** additional years, the business directory, model-based extraction, and extracting ownership from the atlases to compare residence with ownership.

The step-by-step guide to running the pipeline on another year, including a tested 1960 pilot, is in [reproduce.md](reproduce.md#applying-the-pipeline-to-another-year).
