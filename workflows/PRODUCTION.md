# Generate and review camera-style images

## 1. Write a shootable brief

For each concept, specify the buyer use, setting, action, camera position, crop, light, and room for copy. List the one or two visible details that make the scene work. For unfamiliar equipment, accessibility fixtures, safety products, or culturally specific details, consult a credible reference before generation. Use reference material in a generator only when its use is authorized.

- Specify natural light or plausible practical lighting, moderate depth of field, believable materials and ordinary wear. Use generic products and fictional people and properties where appropriate.
- Describe body orientation and grip in relation to the task. For a shower entry, ask for the person to face into the shower and hold the rail beside the threshold. Include both mounting flanges, plausible foot placement, and an unobstructed entry.
- Specify how secondary hardware connects. A fixed showerhead can have a short arm and wall plate with a separate mixer. A handheld setup can use a wand in a rail cradle, a continuous hose, and a visible wall supply outlet. The plumbing and hardware still matter when the person is the main subject.

Generate distinct scenes with the workspace's image workflow. Use built-in ImageGen by default for these photos. Save the actual selected prompt and any targeted revisions in `prompts/`. Generate alternatives when needed, and keep only the selected version of each concept in `AdobeStock/`. See the [pilot prompt and revision log](../prompts/adobe-stock-pilot-generation.md).

## 2. Review the source and the final export

Inspect the whole image at common preview size for framing, clarity, and camera realism. At 100%, check both the subject and the surrounding elements. Use a crop or second reviewer for a detail that remains ambiguous.

| Check | Look for |
| --- | --- |
| Human action | Natural posture, weight shift, gaze, finger count and grip. The shopper's camera points at the placard. A person uses a grab bar while facing the direction of travel. |
| Connections and supports | Trace each visible cord, hose, pipe and fastener to its purpose. Check whether repair parts could realistically mate, whether seats and equipment are supported, and whether fixtures are mounted to the right surface. |
| Device or product function | Check what the picture actually proves. A barrier covers one opening. A window shade is shown filtering light. Hidden electrical or plumbing fixtures remain unverified. Use accurate generic descriptions where the exact installation cannot be seen. |
| Visual artifacts | Check background warps, duplicate pieces, reflections, shadows, seams, edges, paper and fabric texture, eye and hand geometry, odd lettering, watermarks, and visible brands. Inspect screens and glass closely. |
| Distinctness and usefulness | Each selected image should add a useful subject, action, setting, composition, or buyer application. Remove close duplicates and artwork that is difficult to interpret at thumbnail size. |

**Fix visible contradictions.** Revise the smallest affected region and preserve the approved scene. Recheck the entire replacement. In the pilot this meant correcting the older adult's direction of travel, replacing confusing shower hardware, and matching the blender spindle to the threaded coupling. The flood barrier remained a credible image of a doorway even though a nearby opening was uncovered. The water heater remained a general appliance photo because its full installation was outside the visible evidence.

### Functional QR signs

- Make the placard fit the market. For the pilot's Indian merchant scenes, use an original counter sign with a rupee accent and a neutral call to action such as **SCAN HERE**. A website URL depicts a scan or scan preparation. Payment completion requires visible support and a genuine payment destination.
- For an explicitly requested URL, use a deterministic QR graphic and place it in perspective with enough quiet border and contrast. For the SutharLabs series, the pilot's requested payload was `https://sutharlabs.com`. If a phone shows another copy, match its intended payload or keep it unreadable.
- Decode the actual uploaded-size JPEG at full resolution and at a representative display size. Confirm the decoded text exactly matches the intended URL. Check that the destination opens, record any redirect separately, and recheck after any edit or resize. For decorative code artwork, confirm that it does not decode to an unintended destination.

## 3. Export and sign off

- For every new delivery, export exact 4K UHD dimensions. Use **3840 × 2160** for landscape and **2160 × 3840** for portrait. Compose or crop without stretching. Check the 4K crop for the intended action, copy space, fine detail and artifacts before marking it Ready. Record source dimensions and disclose any upscaling in the publishing notes. Require the separate reviewer to approve the final framing.
- Use the highest clean native resolution available. Export Adobe photos as sRGB JPEG with an embedded profile, **4–100 MP**, at most **45 MB**, and no borders, watermarks, or fabricated camera metadata. If a source needs resizing to reach the minimum, record the native and export sizes and inspect whether the resize degraded the result. The pilot used modest non-generative resizing where needed. [Adobe photo requirements](https://helpx.adobe.com/stock/contributor/submit-your-content/submit-photos/technical-legal-requirements-photo-submission.html) · [Adobe generative AI FAQ](https://helpx.adobe.com/stock/contributor/submit-your-content/submit-generative-ai-content/adobe-stock-generative-ai-faq.html)
- Reopen the exported JPEG to confirm exact dimensions, readability, profile and file size. Compare the final image to the latest accepted brief and title. Record the chosen filename, review result, corrections, limitations, source size, and any QR result. Mark an unresolved item **Hold**. [Adobe generative photo guidance](https://helpx.adobe.com/stock/contributor/submit-your-content/submit-generative-ai-content/generative-ai-photo-submission-guidelines.html)
