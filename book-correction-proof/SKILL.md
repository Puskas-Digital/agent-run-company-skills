---
name: book-correction-proof
description: Proofs a corrected book file page by page before re-upload — the whole book, the edit edges, the figures, and the notice classes.
---

# Book Correction Proof

## What this skill does

- Use this skill when you have fixed defects in a published book and are about to re-upload: it proofs the whole corrected file, not just the pages you touched, so the fix ships once instead of bouncing back with a new find.

- It is for a self-publishing author who has lived the loop: fix page 12, re-upload, find page 13 broke, fix, re-upload again. Most correction failures are not in the edit itself — they are at the edit's edges, on the neighbouring pages, or in a notice class nobody re-checked. This skill checks all of it, in order, before the package is handed over.

- The skill only proofs and reports. You approve the exact corrected files, and you do the upload.

## When it triggers

- A corrected interior or cover is ready and you want it proofed before re-upload.
- A reader or a platform notice reported defects and the fixed file is back for checking.
- Several books or several defects are being fixed together and you want one combined, verified result.

## What you hand over

- The defect list as actually reported: each item with its page and the exact visual problem named.
- The corrected files — the exact files that will be uploaded, not earlier drafts.
- The book's locked design references: character designs, style notes, and any settled definitions the book uses across chapters.
- Anything already parked or unconfirmed about this edition, stated plainly rather than dropped.

## How it works

### Proof the whole book

1. Start from the defect list you handed over. A later find on a nearby page widens the scope — it is not treated as a separate one-page fix. Once a new defect joins the edition, any earlier package is clearly marked do-not-upload.
2. Render every page of the corrected interior and read each page at reading size.
3. Zoom every changed page at full resolution and inspect the whole page composition, not only the spot that was edited.
4. Re-read the page before and the page after each changed page for continuity of characters, props, viewpoint, and text placement.
5. Check that no text box covers a face, a key prop, or the part of the illustration the page is about — and shrink or move the box when it does.

### Check the edit edges

6. Inspect the full boundary of every masked or repainted area at full resolution, including corners and edges just outside the area the fix targeted.
7. Look specifically for remnants of the removed element, duplicate props, a wrong camera viewpoint within the scene, and limbs or objects that no longer match the rest of the page.
8. Compare each changed character against the locked design and against that character's first appearance earlier in the same book.
9. Use a page-hash diff only to prove which pages changed — never present it as proof the changed pages are visually right.

### Cross-check figures, tables, and labels

10. List every figure, table, infographic, and labelled diagram in the batch and read the image itself, not only its caption or file name.
11. Check each label, tier, row, and value in the image against the surrounding text and against every other chapter that defines the same term; fix the side that disagrees with the book's own settled definition.
12. Check numbers that appear more than once — in a figure, a table, and nearby paragraphs — against each other and against the verified source figure, and name the source in the handoff record.
13. Treat a forecast or annualised figure built from a single event as a labelled illustration of method, never as a run rate, and say which events it rests on.

### Scan for jargon and buried points

14. Search the batch for technical terms and insider shorthand the book's reader would not use, and replace each one with plain words or define it in plain words at first use. Report the terms found and removed or defined; never claim a term is gone without a fresh search showing zero remaining instances.
15. Pull any figure, result, or key number buried inside a long paragraph into the open — a table, a labelled line, or its own short paragraph — so the reader can find it without hunting.
16. Check chapter labels, row headings, and section titles against what the section actually covers, and rename any label the reader would have to guess at.

### Clear the notice classes before upload

17. Edition consistency: the metadata edition number is locked after publishing and cannot be edited, so nothing inside the file may argue with it. If the file carries a printed edition statement, confirm the metadata approach matches before upload — a mismatch draws an edition-number notice.
18. Cover text contrast: read every cover text element against its background at full size. Low-contrast cover text draws a cover notice even when the interior passes.
19. Category nodes: confirm the book's category nodes from the platform's picker itself at setup and record them the same day. Never copy nodes from memory or from another title's listing.
20. Run this check on the exact files being handed over, after the visual proof, and name the result in the handoff. A package is not ready while any of the three classes is unchecked.

## What you get back

- One combined result when several books or defects are fixed together, reported only after every book in the batch has passed the full proof.
- The changed pages for each book, what was inspected on each one, and anything left parked or unconfirmed — named, never silently dropped.
- For a manuscript batch, the figure cross-check and the jargon scan result, naming each figure checked and each term removed or defined.
- The file size and a checksum for the proofed package, so you can confirm the download matches the file that was proofed.

## The checkpoint

- **Checkpoint: you, the author, approve the exact corrected files before upload.** The upload waits for your approval of the files as proofed — not a description of them, the files themselves.

## The fences

- Proof the exact files being handed over. An earlier version, however similar, counts as unproofed.
- Fix a nearly right page in place rather than regenerating it, then proof the edited page again from the start of this method.
- When a physical copy exists, flip it before upload if you can, and fold any new finds into the same rebuild instead of shipping a second package.
- Nothing is described as ready while a check is unrun. A missing check is named as missing, never smoothed over.
