---
name: recover-projected-decks
description: Recover presentations photographed or filmed from a projected screen and deliver clean PowerPoint copies. Use when the supplied .pptx, Word, PDF, or image folder contains slides only as photos/screenshots with audience heads, presenters, chandeliers, room borders, reflections, or perspective; when users ask to remove those obstructions, preserve the projected slides, or turn them into a usable PowerPoint.
---

# Recuperar presentaciones fotografiadas

Produce a visually clean PowerPoint while preserving the source files. This is a visual-recovery workflow, not an automatic conversion to editable native slides.

## 1. Auditar antes de prometer calidad

- Inspect every supplied file without modifying it. For `.pptx`, count slides, images, and text-bearing objects; extract or render every source slide for review.
- State the distinction immediately: native text/charts can be retained or edited; a deck consisting of one JPEG per slide can only be visually recovered unless its contents are redrawn.
- Make a contact sheet of all source images. Note recurring obstructions (heads, speaker, ceiling, chandelier, borders), perspective, reflections, and areas where slide content is genuinely hidden.
- Preserve the originals. Write all intermediates to the task scratch area and final files only to the requested destination or `outputs/`.

## 2. Choose the recovery boundary

Use this skill with the `presentations` and `imagegen` skills.

- Aim first for a clean 16:9 slide image: remove people and room artifacts, straighten the projected frame, and preserve the visible slide design.
- Never present generated content as recovered fact. If an obstruction hides a metric, sentence, logo, or diagram, either leave it out, use an independently visible source for confirmation, or record it as unrecoverable.
- Do not promise a real resolution increase: upscaling can improve presentation, not recreate source detail.
- Reject a generated result when it changes a visible word, number, logo, chart, or diagram. Prefer the unaltered source for that slide over a plausible but inaccurate fabrication.

## 3. Restore images conservatively

For each local target image, inspect it with `view_image` before editing. Use image generation in `precise-object-edit` mode with these invariants:

```text
Clean this photographed projected slide. Remove only audience, presenters, room fixtures,
ceiling, chandeliers, flower arrangements, and non-slide borders. Output a straight 16:9 slide only.

Preserve every visible word, number, logo, chart, map, diagram, photo, layout, and colour exactly
as in the source. Do not redesign, replace, summarize, invent, or alter slide content. No watermark,
people, room elements, or additional text.
```

- Process in small, traceable batches. Keep a manifest mapping source slide number → generated image → acceptance/rejection; do not rely on generation completion order.
- Visually inspect each batch at usable size. Dense tables, charts, maps, diagrams, and text-heavy slides need extra scrutiny.
- Keep only accepted recovered images. For a rejected image, retain its source or ask the user for an original export; do not silently substitute it.

## 4. Build the PowerPoint

- Use `@oai/artifact-tool` to create a distinct `.pptx` copy. Use a 16:9 canvas and place each accepted recovered image edge-to-edge on one slide.
- Preserve the source slide order and slide count. Keep one raster image per slide unless the user explicitly requests a native editable rebuild.
- Do not modify the source `.pptx` in place unless the user expressly asks.

## 5. QA and handoff

- Render or preview every output slide; use a montage only as a second-level overview.
- Verify the final PPTX has the expected slide count and one corresponding media image per recovered slide. Check images fill the canvas without clipping or black room borders.
- Tell the user clearly that the delivered deck is a **PowerPoint with visually restored slide images**, not an editable reconstruction of underlying text, charts, or tables.
- Offer a separate editable-rebuild phase only for the slides the user genuinely needs to modify.
