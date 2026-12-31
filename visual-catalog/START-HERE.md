# StockImages visual duplicate-screening catalog

This catalog covers all 510 retained JPEGs, with 338 landscape, 172 portrait and 0 square images. It also records 12 separate draft IDs from the prompt logs without retained catalog JPEGs. The JSON has the same records for future automation.

1. Before prompting, filter the Visual catalog by the buyer's subject, action, props, materials, and setting. Compare candidates in the Visible subject and details column and open matching final JPEGs by filename.
2. Inspect the documented scene details, reviewer notes, framing, lighting and palette. If the main subject, action, setting and framing materially match, pick a distinct concept. Check the draft concepts for designs already tried and their documented disposition.
3. After generation, compare the pixels of promising matches. The pHash and dHash are 64-bit fingerprints for spotting resized or lightly changed copies. Use search terms and visual review for similar ideas depicted with different pixels. SHA-256 is the exact-file fingerprint.
4. Add each accepted JPEG and its visual record in future batches so the catalog stays complete.

Visible descriptions combine final catalog captions and practical review observations. The ten pilot descriptions also use a separate visual pass. Look and feel, palette, orientation and fingerprints come from decoded JPEGs. The scene detail, lighting and framing cues come from generation records and describe the intended setup. Use the retained JPEG for any disputed details. Palette percentages come from a downsampled five-color approximation. The catalog labels colors approximately.

Draft entries contain generation notes for non-exported IDs. Earlier rejected variations attached to a published ID appear under that ID's documented generation sections when available. The original raw draft pixels were cleared. The separate provenance entries preserve their embedded records.
