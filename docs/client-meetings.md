# Client meeting log

Client meetings were held every two weeks with **Eben English** (BPL) and **Garrett Dash Nelson** (Leventhal Center), BU Spark! staff and the whole student team. Each meeting followed the same agenda: sprint overview → demo of findings → questions for the client → client feedback → next steps.

This log summarizes what we presented, what the client told us and what changed as a result. Slides for each meeting are in the team's shared Drive; the final deck is in [`reports/`](../reports/).

---

## Oct 2 — Client kickoff

**Presented:** team introductions, timeline (biweekly sprints, mid-semester check-in, Demo Day Dec 11, deliverables by Dec 18), project goals and deliverables. Every student brought three questions.

**Client feedback**
- Compare the existing OCR text with the images: does it work, or should we rebuild extraction? A clearly better OCR approach is welcome.
- Known difficulties: telling rows and columns apart, indented repeated surnames, abbreviations machines struggle with, and separating entries from peripheral text.
- **Confidence matters:** keep both high- and low-confidence matches and degrade gracefully, rather than dropping failures.
- Ideal output includes the **exact, uncleaned text** of the entry (ditto marks, abbreviations, multiple addresses, "widow" as listed), with a link back to the exact line of the image.
- How to handle several addresses per person is an open research problem the team should propose a solution to.
- **No automatic deduplication**: two similar entries may be different people.
- Any starting subset is fine; small early samples reviewed with the client are welcome. Reference projects: [`directory-pipeline`](https://github.com/hadro/directory-pipeline/) and the [Green Books explorer](https://hadro.github.io/green-books/all-volumes).

**Resulting actions:** two-column (raw + normalized) data design; source-line provenance on every record; start with a small, reviewable sample.

---

## Oct 16 — Sprint 1 review

**Presented**
- Reusable Internet Archive API calls; plain text and page images downloaded for Vol. 1 from p. 162.
- Field definitions separating occupation, employer, work address and home address; a documented abbreviation list.
- 70-entry reference transcription (A001–A070, pp. 165–167), with flags for ambiguous cases ("rms do", missing occupations).
- 53-entry traceable extraction pilot: OCR failure cases and cases needing human review.
- Interesting historical occupations (blockmaker, cigarmaker).

**Client feedback**
- Starting at p. 162 and focusing on individuals is the right priority.
- Keep occupations **exactly as they appear**.
- Try **dots.mocr**, which had worked well for BPL with other teams, and compare it with other models.
- Share slides so Garrett, who could not attend, can weigh in on later phases. Clients invited to the GitHub repository.

**Resulting actions:** ground-truth table; multi-engine OCR plan; accuracy measurement.

---

## Oct 30 — Ground truth and first OCR comparison

**Presented**
- IA raw text converted to a line-level table.
- Ground truth for printed pp. 161–167: **904 entries**, all "A" surnames.
- First re-OCR result: on 12 reviewed regions of p. 161, Tesseract **3.77% CER / 13.56% WER** vs. IA **11.22% / 19.41%**. Three error types that matter: address digits (125A → 1254), ditto-mark confusion, missing or split entries. A ditto normalization prototype brought CER from 3.46% to 2.16%.

**Client feedback**
- Use a **true object identifier** (based on the collection item) instead of just the year, so multiple 1916 sources can coexist; clarify which "page" is meant.
- About 900 ground-truth lines is a good start, but **sample across different surname letters**.
- The transcription must keep the original content; a separate column can explain ditto marks or continued lines.
- No preferred error threshold — but **segmentation errors are more severe than character errors**.
- Interested in how much compute a full volume needs.

**Resulting actions:** B and C surname transcriptions; five-engine benchmark; resource measurement in the production runner; segmentation-aware quarantine.

---

## Nov 13 — Accuracy results and model choice

**Presented**
- Five-engine accuracy results under four normalization profiles with bootstrap intervals — **Tesseract best overall**; most engines beat the IA text by a wide margin; ditto marks are the largest error source; a vision-language model produced text that was not on the page.
- 1,370 reviewed "A" lines; B surnames in progress; 38 C-surname entries for variety.
- Unique identifiers added, as requested.
- First geocoding exploration (MassGIS, OpenStreetMap, US Census Geocoder) and a searchable database prototype (1,922 candidate records from pp. 161–167).

**Client feedback**
- Make the identifier more abstract — use the **Internet Archive item ID** (e.g. `bostonmassachuse1916112samp`) and the **scan image index** rather than the printed page number, which can be misprinted; the image index also maps directly to a URL.
- Distinguish the line number in the digital record from the line on the scan.
- On geocoding: try a few geocoders and **balance price against accuracy**; get a price estimate if a paid service is needed.
- On the database prototype: where would 100,000+ records be hosted, and how much can be sent to a browser?
- Which Tesseract version? (The IA text likely came from an older Tesseract.)
- Thanksgiving-week meeting moved to Dec 4; an in-person visit to see the physical volumes was offered.

**Resulting actions:** full OCR of both volumes with Tesseract; records keyed by `volume_id`, `leaf_num` and `bookreader_index`; free, documented geocoders with match-rate reporting; database work deferred in favor of the core dataset.

---

## Dec 4 — Final client meeting

**Presented:** the problem and process, normalization, accuracy results, EDA and geocoding (406,904 records, 224,754 geocoded addresses).

**Client feedback**
- For future geocoding research: show the **range of possible locations** different modern geocoders return, and which perform best — ideally as a map of possible deviations.
- Demo Day ePoster: most visitors will not know what a city directory is, so add a short introduction and a **screenshot of a directory page**.

**Agreed hand-off**
- Dataset; current visualizations and geocoding outputs.
- Documentation including runtime notes, computing environments and recommendations for the team that will work on the **1914 directory** next.
- Demo Day ePoster.
