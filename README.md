# Stock Images

Adobe Stock research and generation briefs. This folder sits beside `POD` in `Labs_Apks`.

- [Workspace workflow](WORKFLOW.md) links the research, production, quality review, and publishing runbooks.
- [Batch brief template](workflows/BATCH-TEMPLATE.md) records concept decisions, review outcomes, and publishing evidence for each new batch.
- [Market research](research/market-research.md) records demand evidence, Adobe catalog supply and the limits of each signal.
- [Adobe Stock prompt pack](prompts/adobe-stock-prompts.md) has 20 original concepts, each with a copyable prompt, buyer use, title and starter keywords.
- [Adobe catalog snapshot](research/adobe-catalog-snapshot.csv) preserves search terms, result counts and links.
- [Google Trends data](research/google-trends/) holds the comparison data and notes.

## Adobe Stock publishing

The [AdobeStock folder](AdobeStock/) contains the ten selected pilot JPEGs beside the [Excel publishing tracker](AdobeStock/Adobe-Stock-Publishing.xlsx) and [Adobe upload metadata CSV](AdobeStock/Adobe-Stock-Metadata.csv). Keep new submission JPEGs here and add each selected image to the existing workbook. Record its submission and publication dates, Adobe asset ID, status, license count, and royalties when available.

The [actual ImageGen prompts and revisions](prompts/adobe-stock-pilot-generation.md) record how the pilot was made. P01 and P02 contain verified website QR codes. A01 shows the older adult facing into the shower and using the rail beside the entrance. Upload status is tracked in Excel.

## Asset shard repositories

Mirroring the `redbubble_kit` / `*_PodAssets_<Mon><YY>` pattern, heavy submission JPEGs and C2PA provenance records live in separate private monthly asset repositories registered in [`repos.json`](repos.json):

- [`StockImages_Assets_Dec26`](https://github.com/mrsutharsuresh/StockImages_Assets_Dec26) (private) — 510 reviewed December 2026 submission JPEGs (`AdobeStock/`), `visual-catalog.json`, `generated-image-provenance/`, and `production-records/`.

