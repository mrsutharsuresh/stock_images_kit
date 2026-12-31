# Prepare and track Adobe Stock submissions

## 1. Prepare the local submission files

Keep each final JPEG directly in [`AdobeStock/`](../AdobeStock/), with the [Excel tracker](../AdobeStock/Adobe-Stock-Publishing.xlsx) and [Adobe metadata CSV](../AdobeStock/Adobe-Stock-Metadata.csv) beside it. Use a stable, unique ID and short descriptive filename, such as `20270105-01-sunshade.jpg`. Keep prior IDs when revising existing assets. Check the workbook before creating new IDs or filenames.

1. Append one row per new selected image to the `Publishing` table. Fill the ID, filename link, title, ordered keywords, niche, content type, creation date, dimensions, size, QR URL if present, and review notes. Copy the existing row formatting, extend the table if needed, and keep the filename link relative to the workbook. Keep the same row for a revision and record the relevant change.
2. Write metadata from the final image. Describe the actual action, visible equipment, setting and useful context. Put the most relevant terms in the first ten positions. Avoid claims about completed payments, accessibility compliance, equipment specs, or flood protection beyond what the image supports. Use meaningful tags and remove brand references and duplicates. [Adobe keyword order guidance](https://helpx.adobe.com/stock/contributor/content-policies-guidelines/metadata/change-order-keywords.html)
3. Build the UTF-8 CSV for the intended upload set from the tracker. Use `Filename,Title,Keywords,Category,Releases`. The first three fields are required. Keep filenames at most 30 characters with extension and titles at most 70 characters. Use up to 50 comma-separated keywords in a single quoted CSV field. Fill `Category` only with a verified Adobe category code and `Releases` only when applicable and ready. [Adobe CSV requirements](https://helpx.adobe.com/stock/contributor/manage-your-portfolio/csv-requirements-content.html) · [Adobe CSV template](https://contributor.stock.adobe.com/static/csv/Sample_Adobe_Stock_CSV_upload.csv)
4. Reopen both metadata files. Confirm every planned CSV row has one matching workbook row and one exact JPEG filename, titles and keywords match, and the JPEG has passed visual and technical review. Preserve existing workbook dates, IDs, statuses, sales, and notes when extending the batch. Record which files the current CSV covers in the batch brief if old Ready files remain in the folder.

## 2. Use the Contributor Portal

Upload when requested or when the owner starts the portal submission. Use the verified local file list and metadata. Choose **Photos** for camera-plausible photoreal images or **Illustrations** for appropriate stylized work. Set **Created using generative AI tools** and **People and Property are fictional** as applicable. Those flags are portal fields. Confirm rights, releases, category selection and metadata against current Adobe requirements before submitting. [Adobe generative AI guidelines](https://helpx.adobe.com/stock/contributor/submit-your-content/submit-generative-ai-content/generative-ai-content-guidelines.html)

| Workbook status | When to use it |
| --- | --- |
| **Hold** | A review or required detail is unresolved. |
| **Ready** | The final file and metadata passed local review. |
| **Submitted** | The assets have been sent for platform review and the submission is confirmed. Record the date. |
| **In review** | The portal shows the item in moderation. |
| **Published** | The listing is live or the portal confirms acceptance and availability. Record the date, Adobe asset ID and listing URL when available. |
| **Rejected** | Adobe reports a rejection. Record the reason before deciding whether an image should be revised and resubmitted. |

## 3. Review performance and feed the next batch

- Record verified licenses and royalties in the existing workbook, with the reporting currency. Leave unobserved values blank and enter zero when confirmed. Record the date of the observation in the batch brief or review notes.
- Review moderation outcomes first. Group rejected files by reason and update the production check that could catch the same issue. Avoid assuming that approval proves demand.
- Use **90 days live** as the pilot comparison window, measured from the publication date. Compare similar live cohorts using published count, moderation rejection reasons, licenses per published image, and royalties. If only cumulative account figures are available, record when they were observed and avoid treating unequal live periods as comparable. Give small samples more time before making a large production shift.
- Record which niche to expand, revise or pause, and why. Add the result to the next [research brief](RESEARCH.md) alongside fresh market evidence.
