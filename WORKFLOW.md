# Stock image workflow

Use this workspace to research, produce, review, and prepare original images for Adobe Stock. The pilot covers Indian merchant QR scenes, accessible bathrooms, household electrification, repairs, and weather adaptation.

## Run a batch

| Stage | Work | Exit condition |
| --- | --- | --- |
| 1. [Research and select concepts](workflows/RESEARCH.md) | Match an intended buyer use with market evidence and available catalog supply. | Shortlist specific images, state the strength and limits of the evidence, and record the test decision. |
| 2. [Generate and review images](workflows/PRODUCTION.md) | Write prompts, generate camera-style candidates, check real-world use and fixtures, and verify the selected export. | One reviewed submission JPEG per distinct concept. Document material caveats and hold any unresolved image. |
| 3. [Prepare and track publishing](workflows/PUBLISHING.md) | Add the image, Adobe metadata, and a row in the shared Excel workbook. | Files and workbook agree. Set Ready after local checks, then record verified portal and performance outcomes as they happen. |

For a new batch, copy the [batch brief template](workflows/BATCH-TEMPLATE.md) into `research/batches/<batch-id>/brief.md`. Use a dated batch ID such as `2027-01-05-home-access`. Record the requested count and buyer market in the brief. Keep the first run small when an opportunity has thin evidence. Expand from observed portfolio performance when there is enough data to compare.

## Workspace map

| Location | Contents |
| --- | --- |
| [`research/`](research/) | Market findings, raw Google Trends comparisons, catalog observations, and dated batch briefs. |
| [`prompts/`](prompts/) | Concept prompt packs, actual generation prompts, selected revisions, and source references. |
| [`AdobeStock/`](AdobeStock/) | Selected submission JPEGs, the Adobe import CSV, and the shared workbook. Keep these files side by side. |
| [`AdobeStock/Adobe-Stock-Publishing.xlsx`](AdobeStock/Adobe-Stock-Publishing.xlsx) | Source of record for titles, keywords, review notes, publishing status, and licenses. |

Use the [pilot market review](research/market-research.md), [prompt pack](prompts/adobe-stock-prompts.md), and [actual pilot prompts](prompts/adobe-stock-pilot-generation.md) as worked examples. The pilot's demand rankings remain hypotheses until publication and sales supply account evidence.
