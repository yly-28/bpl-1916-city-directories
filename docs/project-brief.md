# Project brief

## The clients

- **Eben English** — Digital Repository Services Manager, Boston Public Library (BPL), and Technical Lead for Digital Commonwealth. BPL has spent 15 years digitizing photographs, newspapers, maps, manuscripts and books from Massachusetts institutions.
- **Garrett Dash Nelson** — President & Head Curator, Leventhal Map & Education Center, an independent nonprofit within BPL. The Center maintains [Atlascope](https://atlascope.leventhalmap.org/), a viewer for Boston city atlases from the 1880s to the 1940s.

This was a new line of collaboration between BU Spark! and a second BPL department.

## The problem

Boston city directories were published every year from the late 1700s to the 1980s. A typical entry gives a name, an occupation, a work address and a home address, written in heavy shorthand:

```text
Acheson Henry S supt 530 Atlantic av h at Lynn
  "  Thomas longshoreman bds 50 Kendall
```

`"` repeats the surname above, `supt` is *superintendent*, `av` is *avenue*, `h` means the person keeps a house and `bds` means they board. The volumes are on the Internet Archive, but only as unstructured OCR text: you can search them, but you cannot count, filter or map them.

The atlases in Atlascope record **who owned property**; the directories record **who actually lived and worked there**. A structured, geocoded directory makes that comparison possible for the first time.

## Goals (from the project charter)

1. **Extract structured records** from the 1916 directory: name, occupation, address and residence type, resolving ditto marks, continuation lines and the volume's own abbreviations, while keeping the original text.
2. **Geocode addresses** into a spatial dataset (CSV and GeoJSON) with a confidence indicator, and document failures such as renamed streets and addresses outside Boston.
3. **Validate** extraction against a hand-transcribed ground-truth sample and describe the dominant failure modes.
4. **Analyze** occupational and residential patterns with spatial and statistical visualizations.

The client confirmed that the **structured dataset is the primary goal** for this semester. A reusable model for other years is a future direction, not a deliverable. If accuracy or volume became limiting, a well-documented pipeline and a validated portion were preferred over incomplete coverage.

## Base questions (confirmed at kickoff)

1. What occupations were most common in 1916 Boston, and how were they distributed across neighborhoods?
2. Do particular trades or professions cluster spatially, and where?
3. What proportion of listed individuals kept a home versus boarded, and does that vary by neighborhood or occupation?
4. How many listed individuals lived outside the city proper, and where are those residences concentrated?

## Scope

| In scope | Out of scope |
| --- | --- |
| General (residential) listings of both 1916 volumes — 1,937 selected scans | Business directory, street directory, advertisements, front matter |
| Text-level accuracy on a 7-page benchmark | Field-level accuracy across the full volumes |
| Candidate geocodes against modern Boston address data | Historical verification of every point |

Sources: Internet Archive [`bostonmassachuse1916112samp`](https://archive.org/details/bostonmassachuse1916112samp) (Vol. 1, A–O) and [`bostonmassachuse19162112samp`](https://archive.org/details/bostonmassachuse19162112samp) (Vol. 2, O–Z).

## Client guidance that shaped the design

Gathered at the kickoff and later meetings (see [client-meetings.md](client-meetings.md)):

- Preserve the **exact original text**, including ditto marks and abbreviations, next to any normalized value.
- Keep occupations **as printed**; do not force them into modern categories in the dataset itself.
- **Do not deduplicate automatically** — two similar entries may be two different people.
- Keep low-confidence results and flag them, rather than dropping them.
- Keep people who worked in Boston but lived elsewhere ("h at Melrose").
- Every record should **link back to its source image** so a researcher can check it.

## Requested deliverables

- Structured dataset as CSV and GeoJSON, with a source reference back to the Internet Archive item
- Extraction pipeline in the designated GitHub repository, documented for a future team
- Accuracy assessment: ground-truth sample, accuracy results and failure analysis
- Final report with 5–7+ visualizations (at least two spatial), methodology, limitations and recommendations
- Final presentation (and a Demo Day ePoster)
