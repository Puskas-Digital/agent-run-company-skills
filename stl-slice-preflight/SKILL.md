---
name: stl-slice-preflight
description: Audits the sliced layers of an STL before you print, catching the bridging, overhang, and channel failures the slice already predicts.
---

# STL Slice Preflight

## What this skill does

- Use this skill to stop wasting test prints on failures the slice already predicts: it inspects the sliced layers of a design before green-lighting a print, instead of diagnosing bridging and overhang failures after the fact.

- It is for anyone who designs or sells 3D-printable parts. The slicer already knows where a print will fail — the unsupported span, the sagging channel ceiling, the tiny top layer cooking in its own heat. Most failed prints were visible in the preview before the printer ever started. This skill reads that evidence first.

- The skill only audits and reports. You decide whether to print, and you run your own printer.

## When it triggers

- A design is finished and you want it checked before a first test print.
- A print failed and you want the cause found in the slice before changing anything.
- A design was revised and the new file needs its own audit before it replaces the old one.

## What you hand over

- The exact STL that will be printed or delivered — not the source model, not an earlier version.
- The design constraints as the designer states them: the material, rigid or moving parts, and the clearances the design claims. Note the moving or captive parts and the gaps they depend on.
- The slicer profile the print will use, and the slice report or layer preview it produces.
- After a failed print: which layer region failed, as best you can tell, so the audit starts from that evidence.

## How it works

1. Confirm the design constraints first: material, rigid parts or moving mechanisms, and the clearances the design claims. Note the moving or captive parts and the gaps they depend on.
2. Slice the exact STL that will be sent, using the profile the print will use. Do not audit a source model or an earlier version in its place.
3. Read the slice evidence before forming any theory: total bridging time and area, the layers where bridging occurs, and the layer-by-layer preview around every moving part, channel, and underside.
4. Check each predictable failure class and record the result:
   - Flat undersides that start mid-air (a slab whose first layer rests on nothing). Measure the unsupported span; a large flat span is a fail, not a print-and-see.
   - Enclosed or captive channels: confirm the channel ceiling is self-supporting (conical, diamond, or chamfered profile) and that the designed gap survives the slice — no sagging bridge layers inside the gap.
   - Steep overhangs and tiny top layers: flag small isolated top features (a ball or knob on a thin shaft) where layer area is tiny and heat builds up; require a tapered or chamfered redesign, or a documented mitigation, before printing.
   - Corridors between moving parts: verify the sliced gap is continuous along the whole travel path, with no bridging strands anchored across it.
5. If any check fails, fix the geometry (chamfer the underside, reprofile the channel, taper the feature), re-slice the new STL, and re-audit from step 3. A failing design is never sent for a test print, and no design is described as print-ready until its own slice has been audited.
6. After a failed print, pull the slice evidence for that exact layer region before proposing a cause. Change one variable at a time; do not send a revised design built on an untested theory (filament, settings, or a single gap dimension) when the slice has not been checked.

## What you get back

- A short slice-audit table: unsupported spans found (with dimensions and layer), bridging time and area and where it occurs, channel-ceiling profile and sliced gap for each captive part, tiny-top-layer or steep-overhang flags, and a pass or fail per row.
- The audit verdict and, for any fail, the geometry fix applied and the re-audit result. A design handed over without this table is not print-ready.
- When you share a finished STL with someone else, share it as a file with its expected size stated, so they can confirm the file arrived whole.

## The checkpoint

- **Checkpoint: you print, or don't.** The audit ends in a verdict with evidence; the test print is the last verification step, not the diagnostic tool. Predictable slice failures get resolved in the model, not at your printer.

## The fences

- Audit the slice of the exact file being delivered; an audited earlier version counts as unchecked.
- Scope a fix to the failing geometry only; do not redesign unrelated features to fix a bridging or overhang flag.
- Evidence before theory. No cause is proposed for a failed print until the slice for that layer region has been read.
- If the slicer profile or slice report is unavailable, the skill says so and holds the green-light rather than guessing from the model's appearance.
