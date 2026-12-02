# Figure Craft

A figure is the paper's second channel. It makes a claim, and it fails in the same two ways a paragraph does: it shows data without a claim, or it implies a claim its comparison cannot support.

Part A decides what the figure must show. Part B draws it. Part C verifies it. The code examples use matplotlib; each states its principle first, so the rule survives translation to another stack.

# Part A. Decide

## 1. Write the sentence before the figure

Do not start from the data you have. Start from the four decisions the main file's section 10 sets out — claim, falsifying comparison, reading channel, export size — and write them out before choosing a layout.

A figure whose falsifying comparison is missing is a claim with the evidence removed. That is the defect the rest of this file cannot catch: every check below is about legibility, and a legible figure of the wrong comparison passes all of them.

The falsifying comparison is usually one of:

- **The strongest competitor**, not a convenient one. A comparison against a weak baseline is a claim about that baseline.
- **The full range**, not the favourable window. If the claim is that the method holds, the figure shows where it stops holding too.
- **The condition named in the claim.** A claim about small systems needs a small system in the figure; a claim about a regime needs that regime on the axis.

## 2. Choose the channel by how accurately it is read

Position on a common scale is read most accurately, then length, then position on a non-aligned scale, then angle or slope, then area, then color and hue. Order the figure's channels accordingly.

| What the reader must judge              | Give it                                        |
| --------------------------------------- | ---------------------------------------------- |
| Which series is larger, by how much     | position on a shared axis, or bar length       |
| A trend across conditions               | a line, with position and slope                |
| Composition of a whole                  | stacked length, not pie area                   |
| Category identity                       | color and marker, backed by a position channel |
| A difference that is small and decisive | an inset, a ratio panel, or a difference axis  |

A dual y-axis defeats this: two scales on one frame invite a visual crossing that encodes nothing. Use two panels with a shared x-axis instead.

## 3. The label carries the measurement

A panel heading is not a category name. It names what was measured, in what, and over what scope; then the caption does not have to restate the axis.

| Category name        | Measurement and scope                          |
| -------------------- | ---------------------------------------------- |
| `Computational cost` | `Cost per case against problem size`           |
| `Performance`        | `Error of five estimators at the design point` |
| `Results`            | `Ordering of the four procedures at 10% noise` |
| `Comparison`         | `Agreement with the reference across 22 cases` |

The same rule governs axis labels, including where the reference values come from:

| Ambiguous   | Names its source                       |
| ----------- | -------------------------------------- |
| `Reference` | `Reference values as reported`         |
| `Predicted` | `Predicted by this work`               |
| `Error`     | `Absolute error against the reference` |

If an axis pools values from more than one kind of source — a measurement and a computed value — say so in the label. Pooling them under one word is a comparison the figure does not justify.

A parity plot is the exception that proves the rule: one axis is the reference, the other is this work's prediction, each named in its own label. That is not pooling; it is the comparison, drawn so the deviation is visible.

## 4. Ticks name the state, not the index

An ordinal axis reads `0, 0.5, 1` only while the author remembers what the states are.

```
0, 0.5, 1                       (nothing gained)
0 (start), 0.5 (transition), 1 (end)
```

Say what is normalized: `Normalized path coordinate`, `Fractional shift`, `Fraction of the nominal dose`. An unlabeled `0.5` is the reader's first question.

## 5. One series, one identity

A series that appears in several figures looks the same in all of them, or the reader re-learns the legend at each figure.

Keep one palette file, one row per series, and read it from every script:

```json
{
  "<series A>": {"color": "#B57159", "facecolor": "#F2A06B", "marker": "o"},
  "<series B>": {"color": "#786789", "facecolor": "#fff",    "marker": "D"}
}
```

Two qualifications, because the rule is about figures a reader compares side by side, not about every file in the repository:

- **Pin what was approved.** When a shared constant can still be edited by another figure's work, copy the accepted values into the figure that was already approved. A restyle elsewhere must not silently change a figure a reader has already seen.
- **A supplement is a separate document and may keep its own palette.** A reader does not compare a main panel against an SI panel across a document boundary. Restyling the main figure does not oblige the supplement to change, and regenerating accepted supplementary artwork is the larger risk.

## 6. Put the hierarchy in the encoding

Within a panel, the series the paper argues about is read first; the comparison set stays legible but recessive.

| Channel  | Focal series               | Comparison series                       |
| -------- | -------------------------- | --------------------------------------- |
| Contrast | solid, saturated fill      | muted, or open fill with a colored edge |
| Weight   | thicker line, ~1.3 pt      | thinner, ~0.85 pt                       |
| Stacking | drawn above                | drawn below                             |
| Label    | direct label at the series | legend entry                            |

"Focal" means highest contrast against the comparison set in that figure, not always the same hue. Where the focal series differs between two figures, keep its identity anyway: contrast is carried by fill, weight and stacking, so the same color can be recessive in one figure and focal in another.

Open fills earn their place where curves converge: an open marker shows the one underneath, and a filled marker hides it. Use them for the comparison set, which is what overlaps.

For an ordered ladder (small, medium, large; 1, 2, 4, 8 units), use one hue and one channel, light to dark in the order of the ladder. The ramp then encodes the ordering the paper discusses, and a series' position is readable without the legend.

# Part B. Draw

## 7. Uncertainty belongs on the mark, and the caption says which

Every aggregate — a mean over runs, a fitted value, a pooled estimate — raises the question of how stable it is. Answer it on the mark.

- **A bar on a point, a band along a curve.**
- **Name the interval**: one standard deviation, one standard error, a confidence interval, a reported range. `±1 SD across four runs` is a specification; `error bars` is not.
- **Say N counts what**: runs, cases, or repeated measurements on one case. The three are different intervals.
- **Show the distribution when the spread is the point.** Faint individual traces under the mean, or every observation, make a claim about spread that one band cannot.
- **A value quoted from another work carries that work's interval**, at its stated coverage and N, not this paper's.

## 8. Numbers, guides and annotations

- **No stamped aggregate.** A bold number inside the plot area is a caption in disguise and the first thing to go stale. Put it on the axis, on a labeled guide, or in the text at the claim. Keep it in the panel only when it cannot be read off an axis and the comparison needs it adjacent — a ratio to a reference, an integrated total.
- **Direct labels are not stamped aggregates.** Labelling the one or two points the paragraph names is encouraged; it removes a legend lookup. Label only the points the text discusses.
- **A guide is a claim about the ideal.** Label it once, muted and dashed, and rotate the label to the line's slope so it reads as a description of the line.
- **Anchor a guide on the measured value.** An ideal-scaling line starts from the focal series' own first point; a `100%` line is a property of the definition, not of the data.
- **Place text after the layout is final.** Draw the canvas, query the renderer, and keep boxes inside the axes and clear of each other. A pixel-space pass after drawing is deterministic; hand-tuned offsets are not.

## 9. The axis range is part of the claim

A truncated axis exaggerates a difference; a log axis compresses one; a break in the axis silently changes the visual magnitude.

- **Start at zero for a bar**, because bar length is read as a proportion. A line chart may start elsewhere when the variation is the point, and the caption says so.
- **Use a log scale when the claim is about orders of magnitude or a ratio**, not to fit a wide range onto one panel.
- **State any nonlinear scale, break or truncation in the caption.** A reader who has to infer it cannot tell whether the axis is honest.
- **Keep tick precision uniform** and no finer than the data supports. A tick reading `0.50000` claims a precision the measurement does not have.
- **No three-dimensional effect on a two-dimensional quantity.** It adds a reading error and no information.
- **Do not crop away a run that hit a limit.** When a series ends because a resource, a detection limit or a valid regime ended it, draw the boundary: a marked ceiling, a cross at the first failure, a labeled gap. A curve that simply stops leaves the reader unable to tell a failure from an omission, and hiding the limit turns a scope condition into a silent one.

## 10. Composition: panels, main text, supplement

**Reading order.** Panels are read left to right, top to bottom, and the caption follows the same order. Letter them in the top-left outside the data area, and key one caption sentence to each letter.

**Panel size carries meaning.** Equal panels unless the size difference is the comparison. A small panel that merely fills a corner reads as less important than it may be.

**Split a crowded figure.** If a reader needs the legend and three panels at once, or a panel has to shrink below the font floor, split it into two figures, or move the weakest panel to the supplement. Two readable figures beat one unreadable one.

**Main text versus supplement.** A main-text figure carries a claim the reader must accept to follow the argument; the main file's section 9 decides which claim that is. Within a figure, move a *table* out first when a figure makes the same point: a figure is read, a table is consulted.

**The caption relationship.** The panel heading lets the caption be short; it does not replace the caption. A caption stands alone — it does not require the body text — and carries the quantity, unit, N, interval and protocol condition. The paragraph cites the figure at the claim and does not walk through the panels.

## 11. Color vision and greyscale

Color-vision deficiency affects roughly one man in twelve and one woman in two hundred, and many readers first meet the figure as a greyscale printout.

- **Check the figure in greyscale.** If two series become the same grey, they need a second channel: marker shape, line style, or a direct label.
- **Do not encode a quantity by hue alone.** Use a luminance ramp for magnitude, so the ordering survives grayscale.
- **Keep a redundant channel for every categorical color.** Shape plus color, or label plus color.
- **Avoid the red-green pairs** that collapse under the common deficiencies.

## 12. Lay out at the print size

**Principle.** Set the canvas to the width at which the figure will print, and place axes as fractions of it, so the type size the script sets is the type size the reader sees. Never let the manuscript scale the artwork: a figure placed at 90% or 110% of its authored width changes every font and hairline silently.

In matplotlib:

```python
WIDTH_MM, HEIGHT_MM = 183.0, 133.0          # the venue's column width, in mm
fig = plt.figure(figsize=(WIDTH_MM / 25.4, HEIGHT_MM / 25.4))
ax = fig.add_axes((19 / WIDTH_MM, 25 / HEIGHT_MM,
                   66 / WIDTH_MM, 66 / HEIGHT_MM))
```

Take the width from the venue's own column specification, not from an example. Other checks:

- **Keep the smallest text at or above 5--6 pt at final size**, and use 7 pt as a working floor for axis labels. Record the smallest font and its size at manuscript width when the figure is generated.
- **A parity plot needs equal units, not only a square frame.** `set_box_aspect(1)` squares the box; the diagonal sits at 45° and the deviation is readable only once both axes also share the same limits.
- **Stacked panels share an axis**, and the upper panel's tick labels are hidden rather than duplicated.
- **Put the shared legend where there is space.** If it crowds the figure, move it into the panel with unused area — often the one whose curves occupy a corner.
- **Group a legend by what the reader groups.** A heading per family, sizes in one column, references in another, is read faster than an alphabetical list.
- **Align labels across panels against the widest tick label**, not against the axes frame. Panels with different tick widths need one shared `set_label_coords` value.

## 13. Export for the venue and for the reader

- **Vector PDF with editable text.** `pdf.fonttype: 42` embeds TrueType so glyphs survive copy and search; `svg.fonttype: none` keeps text as text.
- **A raster preview beside it.** One PNG at ~240 dpi for reading and for the review PDF; the PDF is what the manuscript includes.
- **Deterministic metadata.** Drop the creation and modification timestamps when the export is compared across runs.
- **Crop to content, not to the canvas.** A tight bounding box plus a small pad, or a PDF crop box set to the drawn extent. An unused margin is not a layout choice.

## 14. Schematics: describe or derive

A schematic that illustrates a mechanism has two legitimate forms, and they are not interchangeable.

- **A descriptive schematic** shows structure or workflow the data cannot show: an apparatus, a pipeline, a conceptual model. Its job is to be clear, and it is captioned as a schematic. It is not constrained by the measurement geometry.
- **A derived schematic** re-draws the same object the measurement used, so the geometry in the panel is the geometry in the data. Use it when the panel is making a quantitative point — where a part moves, how far, in what order.

For the derived form, the checks that matter:

- **One view, all stages.** Draw the same cut at each stage, so the only change on the page is the change being shown.
- **Choose a viewpoint that separates what overlaps.** A small tilt of a few degrees, stated as a parameter, is often the difference between two parts reading as two parts and reading as one.
- **Style each element once**, in a shared helper: body, rim, highlight; connect only elements that are distinguishable and adjacent; the moving boundary as a dashed guide.
- **Space stages by a real coordinate** when equal spacing would misplace a transition. Sample at the reference data's own coordinates, not at equal thirds.
- **Say when it is illustrative.** A trace drawn to convey the shape of a fluctuation, not sampled from data, is marked as illustrative in the code and the caption, and seeded so it reproduces.

# Part C. Verify

## 15. The script is part of the evidence

A figure that cannot be regenerated cannot be corrected. The plotting script carries the same discipline as a measurement.

- **Read the table the paper prints**, not an older copy. A figure and a table fed from different files is a discrepancy waiting for a reviewer.
- **Assert the count.** `if len(rows) != EXPECTED: raise ValueError(...)`, with `EXPECTED` a named constant. This catches the silently dropped row, which no reader will catch.
- **Assert what was drawn equals the source.** After drawing, compare the artists' data to the arrays. A bug that shifts one series is invisible in the preview and fatal in review.
- **Hash the inputs before and after.** A plotting run must not modify the data it reads; a hash comparison makes that a check instead of a promise.
- **Record what the artwork does not establish.** Precision, runtime versions and unmeasured protocol details belong in a field beside the data, so the figure's claims stop where the evidence does.
- **Print the verification result.** One line naming what was checked — points, traces, profiles — is the difference between a run that passed and a run that was not watched.
- **Preserve accepted artwork.** When only some panels change, regenerate those and prove the rest is untouched by comparing rendered pixels, with the export metadata fixed so the comparison is meaningful. Keep the accepted source file, renamed, rather than overwriting it. This is the pixel-level case of the pinning rule in section 5: accepted output is never regenerated as a side effect of unrelated work.

## 16. When the data or the script is gone

The figure exists and cannot be regenerated. Rebuild it, and record that it is a rebuild.

1. **Recover the values from the accepted vectors**, not from a screenshot: read the plotted paths out of the PDF, at the original axis limits, and write them to a table kept beside the script.
1. **Rebuild the script against that table**, so the figure is reproducible from a file for the first time.
1. **Check the endpoints and any printed value against the manuscript's own table**, at its reported precision. A rebuild that disagrees is a finding.
1. **Record the source commit and the table's hash** in the script, and say in the repository that this is a reconstruction.
1. **Label illustrative content.** A curve drawn to illustrate a mechanism, not to report a measurement, says so in a comment and in the caption, and is seeded so it reproduces.

## 17. When a reviewer says the figure is unreadable

Separate the failure before changing anything.

| Symptom                     | Cause                                  | Fix                                                 |
| --------------------------- | -------------------------------------- | --------------------------------------------------- |
| Everything is small         | placed smaller than its authored width | regenerate at the print width                       |
| Too much at once            | too many series or panels              | split the figure, or move a panel to the supplement |
| Cannot tell series apart    | encoding collision                     | add a second channel: shape, style, direct label    |
| Cannot tell what is plotted | heading and axis labels                | name the measurement, the scope and the units       |

Fix it in the script, re-render at print width, and inspect at 100% on screen. An edit in the drawing program is lost at the next regeneration.

## A test

Cover the caption and hand the figure to someone who has not read the paper. If they can say what claim the panel makes — not only what was measured — the figure works. `These are the data` means the figure has no claim left. If they ask what the axes mean, the heading has not done its job. Then check the account against section 1 of this file: the comparison that would falsify the claim is in the figure.
