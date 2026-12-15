---
name: "image-to-native-pptx"
description: "Convert an infographic or diagram image on a slide into fully editable native PowerPoint shapes, text and connectors that match the original's layout, colors, fonts, sizes and content exactly."
---

## When to use
- The user asks to recreate, rebuild, convert or "make editable" an infographic, diagram, architecture graphic, flow, or screenshot of a slide that sits on a slide as a picture.
- Typical phrasing: "turn the image on slide X into native shapes on slide Y", "make this graphic editable", "recreate this diagram in PowerPoint".
- Not for photos, charts with real data (use the chart tools instead), or logos/icons (keep those as images or use insert_icon).

## Inputs to confirm (only if not given)
- Source slide (has the image) and target slide (a new or duplicated slide). Default: build on a duplicate or the next slide and never modify the source slide.
- Exact replica vs. readability-adjusted. Default: exact replica. Mention afterwards if the text comes out under about 9pt.

## Step 1: Inspect the source
1. `list_slide_shapes` on the source slide. Record the picture's EMU offset and extent, the title shape and the layout.
2. Use `edit_slide_xml` on the source slide (read only, no markDirty) to save the title `<p:sp>` XML to a blob (`blobs.setText("titleSp", ...)`) so the target slide can reuse it verbatim.
3. Render the source slide at width 1920 (`getImageAsBase64` + `attachImage`).
Done when: you know the image frame in EMU and the title is stashed.

## Step 2: Read the details with zoomed crops
- Small text cannot be read from a full-slide render. Temporarily put an enlarged copy of the image on the target slide (a `<p:pic>` with a known id such as 900, scaled 2 to 3x and offset so one quadrant fills the slide). Render it, then move or scale it to the next quadrant.
- From each crop, record every element: box bounds, fill hex, border hex and weight, corner radius, text strings verbatim, text color, weight, relative size and letter spacing (eyebrow labels in caps are usually spaced out).
- Remove the temporary picture, its relationship and its media file afterwards.
Done when: every text string and color in the graphic is written down and the zoom picture is gone.

## Step 3: Work in screenshot space
- Write all coordinates in 1920px render space and convert them once: `F = slideWidthPt/1920; EMU = px*F*12700`.
- Map the image frame first: add a white (or matching) canvas rectangle at the picture's exact EMU frame so the background matches.

## Step 4: Build everything in ONE edit_slide_xml call
Write small helpers inside the code:
- `shape(name, x1,y1,x2,y2, {fill, line, lw, r (corner radius px → roundRect adj), prst, anchor, ins, nowrap, vert, shadow, paras})`
- `path(name, cmds)` for custom geometry (connectors with rounded elbows using quadBezTo, triangle arrowheads, dashed lines via prstDash)
- `arrowR`, `line` helpers built on `path`
- Text: explicit `<a:rPr sz b spc>` with `<a:solidFill><a:srgbClr/>`, `<a:latin>` and `<a:cs>` set to the deck's font. Use `<a:noAutofit/>`, explicit insets and `<a:buNone/>`.
- Convert image font sizes: pt = pixel cap height measured in the 1920 render × F × ~1.4. Check against a known element.
- Use the deck's theme font unless the user names another. Use a monospace font (Consolas) for code tags.
- Give every shape a descriptive name ("Col 02 frame", "Tag Web") so the user can find it in the Selection Pane.
- Z-order: canvas → panels → cards → tags → connectors → title.
- Add the saved title XML with a fresh id.
Done when: the call succeeds and returns the shape count. Note the new slide_id from slide_id_update.

## Step 5: Compare and fix
1. Render the target at 1920 and compare it with the source render side by side: positions, colors, wraps, clipping.
2. Common fixes in a single DOM-based `edit_slide_xml` pass:
   - Pills, badges and tags that wrap: `wrap="none"` on bodyPr, or reduce `spc`.
   - Titles that wrap differently from the original: `spc="-20"` or reduce the size by 0.5 to 1pt.
   - Spaced-out eyebrow labels too wide: lower `spc` (about 80).
   - Vertical tags: `vert="vert270"` with `wrap="none"`.
3. Run `verify_slide_visual` with expected_changes describing the structure. For an exact replica, ignore "text too small" and "margins" findings that come from the source design itself, and fix real defects (clipping, overlap, wrong color, wrong text).
Done when: a render matches the source within a few pixels and no text clips or wraps unexpectedly. Stop after 3 fix rounds.

## Step 6: Report
- Say where the native version is, that the source is untouched, and the approximate shape count.
- List any deliberate deviations (font substitution, letter-spacing tweaks, size nudges).
- Flag readability if the body text is under about 9pt and offer to scale up.

## Pitfalls
- Never rebuild with execute_office_js shape by shape. It is slow and loses precision. Use one XML pass.
- Always escapeXml text (the "&" in "API & DB").
- Do not leave the zoom picture, its relationship or media behind.
- Slide ids change after each edit_slide_xml. Always use the returned id.