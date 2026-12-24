---
name: kdp-preflight-qa
description: Measures your exported cover and interior files against KDP's geometry specs before upload, so the book passes instead of bouncing.
---

# KDP Preflight QA

## What this skill does

- Use this skill to stop KDP geometry rejections before they happen: it measures the actual exported cover and interior files against the spec, instead of trusting that the files were built right.

- It is for a self-publishing author who has had a book bounce — wrong margins, a spine that does not fit the page count, text too close to the trim edge — and only found out from Amazon's rejection notice days later. Every one of those failures is measurable in the file itself, before upload. This skill measures.

- The skill only measures and reports. You upload to KDP yourself; the skill hands you the measured files, the preflight table, and exact upload steps.

## When it triggers

- A cover or interior is exported and ready to upload, and you want it checked first.
- A KDP rejection notice names a geometry problem and you are fixing the file.
- You changed trim size, page count, or binding and need the wrap and margins re-verified for the new format.

## What you hand over

- The format facts: trim size, bleed or no-bleed, page count, binding, and colour.
- The exported interior PDF — the final file that will actually be uploaded, not the source files it was built from.
- The exported cover file, the full wrap (back, spine, front, plus bleed).
- The KDP spec values you are checking against: from your project's spec notes or the latest KDP notice. If the applicable spec cannot be found, say so — the skill holds the handoff rather than guessing a margin.

## How it works

1. Record the format facts first and confirm the format is eligible at that trim and page count before checking or fixing a cover wrap — do not build a wrap for an ineligible format.
2. Run your general PDF checks first if you have them. Passing them is necessary, not sufficient: they do not check KDP geometry.
3. Measure the exported interior PDF itself: confirm every page matches the declared trim plus bleed, then measure the inside (gutter) margin on page 1 and on a sample of the tightest-looking pages. Compare each measurement against the KDP inside-margin spec for that trim and page count — taken from the spec notes or the rejection notice, never from memory.
4. Measure the exported cover file: confirm the full wrap dimensions (back, spine, front, plus bleed), then check that no text and no important art sits within 0.375 in of any trim edge, on the front and the back. Rasterize and zoom-inspect the cover edges rather than eyeballing a thumbnail.
5. If any measurement fails, fix only that geometry, re-export, and re-measure the new export from step 3. A failing file is never handed over for upload, and no file is described as verified until its own measurements are recorded.

## What you get back

- A short preflight table with one row per check: format eligibility, interior page size, smallest inside margin measured (with the page it was measured on), cover wrap dimensions, and closest cover text/art distance to a trim edge. Each row states the spec value, the measured value, and pass or fail.
- The measured files plus exact click-by-click upload steps. A handoff without the table is not verified.

## The checkpoint

- **Checkpoint: you, the author, upload the files yourself.** You read the preflight table, confirm every row passes, and you do the upload. A builder's or a tool's "verified" never substitutes for re-opening and measuring the export yourself.

## The fences

- Measure the final export that will actually be uploaded; a fixed source file with an unmeasured export counts as unchecked.
- Scope a geometry fix to the failing cover or margin only; do not regenerate unrelated pages or art to fix a measurement.
- Specs come from KDP's published values or the rejection notice in hand — never from memory. If the spec cannot be found, the skill says so and holds.
- No upload, no account changes. The skill never attempts the KDP upload or edits your catalogue; it measures, reports, and hands over.
