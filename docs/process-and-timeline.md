# Process and timeline

## Working rhythm

| Cadence | Who | Purpose |
| --- | --- | --- |
| **Weekly** team meeting (Thursday evenings, in person; Zoom if needed) | Five students, with PM/TPM | Review the week's assigned work, unblock, plan the next week. All weekly tasks were due before this meeting. |
| **Bi-weekly** client meeting | Clients (BPL + Leventhal Center), Spark! staff, full team | Demo progress, walk through findings, ask the client the questions only they can answer, agree next steps |
| **Two-week sprints** | Team | Each sprint ends at a client meeting and a short retrospective (what went well, what to change) |
| Async | Slack, Notion task board, GitHub pull requests | Day-to-day coordination; responses within 24 hours; changes to shared code through branches and PRs into `dev` |

Client communication went through the Project Manager outside meetings. Decisions were made by consensus; disagreements followed a documented escalation path (directly → team meeting → PM). This came from the team agreement signed on October 1.

## Semester timeline

```mermaid
gantt
    title Fall 2026 — 1916 Boston City Directories
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Planning
    Team kickoff & team agreement          :done, 2026-09-24, 2026-10-01
    Client kickoff                          :milestone, 2026-10-02, 0d
    section Sprint 1 — data prep & pilot
    IA API acquisition, field definitions   :done, 2026-10-02, 2026-10-16
    Reference sample + 53-entry pilot       :done, 2026-10-08, 2026-10-16
    Client meeting                          :milestone, 2026-10-16, 0d
    section Sprint 2 — ground truth & OCR
    Ground truth pp. 161-167                :done, 2026-10-16, 2026-10-30
    First OCR comparisons                   :done, 2026-10-20, 2026-10-30
    Client meeting                          :milestone, 2026-10-30, 0d
    section Sprint 3 — model selection
    Five-engine benchmark & accuracy notebook :done, 2026-10-30, 2026-11-13
    Client meeting                          :milestone, 2026-11-13, 0d
    section Sprint 4 — production
    B/C surname ground truth                :done, 2026-11-13, 2026-11-20
    Production OCR runner, both volumes     :done, 2026-11-18, 2026-11-26
    Normalization                           :done, 2026-11-27, 2026-11-30
    section Sprint 5 — analysis & delivery
    EDA visualizations                      :done, 2026-11-30, 2026-12-01
    Geocoding Vol. 1 & Vol. 2               :done, 2026-11-28, 2026-12-03
    Final client meeting                    :milestone, 2026-12-04, 0d
    Final report                            :milestone, 2026-12-10, 0d
    Demo Day                                :milestone, 2026-12-11, 0d
```

## Sprint by sprint

### Sprint 0 — Kickoff (Sep 24 – Oct 2)
- Student kickoff with the PM and TPM; tools set up (GitHub, Notion, Slack).
- Team agreement: goals, roles, meeting rhythm and conflict process.
- Each student prepared questions for the client; the **client kickoff** on Oct 2 confirmed the base questions, the ideal output (exact original text plus parsed fields), the emphasis on confidence and traceability, and that any subset was fine to start with.

### Sprint 1 — Data preparation and extraction pilot (Oct 2 – Oct 16)
Goal from the sprint plan: prepare a shared sample and compare two approaches for extracting records.

| Owner | Task | Deliverable |
| --- | --- | --- |
| Katherine | Retrieve OCR text and scans through the Internet Archive API; link pages to scans | Reusable API notebook, source index |
| Patrio & Ashna | Field definitions and abbreviation rules; separate work and home addresses | Data dictionary with examples |
| Yanlin | Transcribe 50–75 entries in the agreed fields; flag ambiguous cases | 70-entry reference sample (A001–A070, pp. 165–167) |
| Yanlun | Python baseline: entry boundaries, field extraction, source references | 53-entry traceable extraction pilot |
| Ashna | Evaluate the client-suggested `directory-pipeline` toolkit | Comparison and blocker notes |

Definition of done: shared sample and fields, a rerunnable baseline traceable to source pages, and agreed priorities for the next sprint.

### Sprint 2 — Ground truth and first OCR test (Oct 16 – Oct 30)
- Extended the ground truth to printed pages 161–167 (904 entries, all "A" surnames).
- Converted the IA text into a line table.
- Re-ran OCR on the original scans. On a pilot page, Tesseract had **3.77% CER vs. 11.22%** for the IA text, and recovered entries the IA text was missing.
- A ditto-mark normalization prototype cut CER from 3.46% to 2.16% on that pilot.

### Sprint 3 — Model selection (Oct 30 – Nov 13)
- Five engines (Tesseract, dots.mocr — suggested by the client — EasyOCR, PaddleOCR, Qwen3-VL-2B) run on the same seven pages.
- An accuracy notebook aligned each engine against 1,370 reviewed ground-truth lines under four normalization profiles, with token-class recall and 2,000-sample bootstrap intervals.
- **Decision: Tesseract** for production. It had the lowest CER, needed no GPU, and did not invent text that was not on the page, a failure seen with the vision-language models.
- Started on geocoding options (MassGIS, OpenStreetMap, US Census Geocoder) and a searchable prototype of 1,922 candidate records.

### Sprint 4 — Production (Nov 13 – Nov 30)
- More ground truth from B and C surnames, as the client asked, for variety across the alphabet.
- Production runner merged into `dev`: pinned Tesseract 5.3.4 profile, page manifests, fixed batch plans, checkpoints and layout quarantine. Volume 1 was split across three workers (14 batches); Volume 2 ran as one worker (6 batches, 566 pages, ≈3.1 hours).
- Normalization script (Yanlin) applied to all 20 batches; 40 CSVs published.
- Thanksgiving break (Nov 25–29); the client meeting moved to Dec 4.

### Sprint 5 — Analysis, geocoding and delivery (Nov 30 – Dec 11)
- EDA notebook with an occupation taxonomy; figures for all four base questions.
- Geocoding: US Census Geocoder, an improved second pass, conservative reconciliation, then Boston SAM fallback, for each volume.
- Repository documentation rewritten for a reader who was not on the team; final report, presentation and Demo Day ePoster.

## Key decisions

| When | Decision | Why |
| --- | --- | --- |
| Oct 2 | Keep raw text alongside every parsed field; no automatic deduplication | Client requirement for research use and trust |
| Oct 16 | Start at Vol. 1 printed p. 162 area and focus on individuals | Client agreed this was the right priority |
| Oct 30 | Benchmark several OCR engines instead of fixing one | Client wanted to know how models perform on historical collections |
| Oct 30 | Treat segmentation errors as more serious than character errors | Client guidance: a split or merged entry corrupts a record more than a wrong letter |
| Nov 13 | Tesseract selected for production | Lowest CER/WER on the benchmark, CPU-only, no hallucinated text |
| Nov 13 | Identify records by IA item + scan index, not printed page | Client feedback: printed numbers can be misprinted, scan index maps directly to a URL |
| Nov 18–30 | Quarantine pages with column-mixing instead of publishing them as normal | Honest coverage; client priority on segmentation quality |
| Dec 1–3 | Geocode with free services (Census + Boston SAM) and report the match rate | Client: weigh price vs. accuracy; report failure rates rather than chase zero |
