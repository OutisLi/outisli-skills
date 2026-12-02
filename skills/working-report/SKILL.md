---
name: working-report
description: >-
  Write and maintain formal reports for ongoing research, using English and
  LaTeX by default. Explain the study and its evidence through accessible
  prose, equations and figures. Use also for an explicitly requested
  manuscript review, re-review or response to reviewer comments.
---

# Working Report

Write a self-contained account that lets a reader follow how the study reaches its answer and judge where that answer holds. For an explicit review or reply, start at [Requested manuscript review and reviewer responses](#requested-manuscript-review-and-reviewer-responses).

## Establish the Question and Its Evidence

Identify the question, the readers, what they need to understand and the deliverable in scope. Use the current draft on disk and the workspace requirements. Default to English and LaTeX and follow the user's requested language and format, including Markdown. For a LaTeX report, select the language template and shared table style before drafting. English defaults to `wlscirep`, with an arXiv layout on request. Chinese uses `ctexart` and XeLaTeX. See [LaTeX templates and table style](references/latex-style.md).

State the answer the available work establishes and what makes it follow. A theoretical result depends on its premises and derivation. An observational finding depends on what was measured, how cases were selected and under what conditions. A method comparison depends on a defined baseline and a fair comparison protocol. Use the evidence appropriate to the claim, including source code for implementation, tests for observed behavior, original measurements for empirical results and verified prior work for novelty or external comparison. For scientific references, read the relevant passage, reuse verified bibliography entries and cite the source beside the claim it supports. Use `article-reading` for discovery or close reading.

Keep attempts, commands, errors, pending operations and evidence paths in one English agent record. Reuse the existing record or keep `agent-notes.md` beside the report. Include software, hardware or implementation details in the report where they matter for interpretation or reproduction.

## Organize the Argument for the Reader

Order the sections by what the reader must understand to reach the conclusion. In the abstract, give the question, approach, decisive result and its scope, including the numbers or theoretical relation needed to judge it. Follow the specified length convention when one is supplied. Use the introduction to explain why the question matters, which gap or competing account motivates the work and how the results address it.

Give each result section a scientific purpose that makes sense when opened from the contents. Use short, specific, parallel noun phrases for headings. Introduce the object or reference condition, explain the necessary method where it is used, present the evidence and conclude with what it establishes. Describe shared setup once and use cross-references across tasks or stages. Plan figures alongside the sections that use them.

Keep a premise, comparison or result in the main text whenever removing it would change the answer or prevent the intended reader from judging the inference. This includes unfavorable evidence and scientifically meaningful negative findings. Place detailed protocols, supporting diagnostics and per-run values in Methods or supplementary information (SI), with a pointer from the passage they support.

## Explain the Concepts at the Point of Use

Assume secondary-school mathematics and science unless the user gives another baseline. Work back from the result to the first unfamiliar object or relationship on which it depends. Explain that prerequisite in familiar terms, introduce its established name and use it immediately in the argument. For a recurring set of unfamiliar quantities, a compact glossary can make sections easier to enter independently. Use established disciplinary terminology in Chinese and verify uncertain translations. Include the English term with a plain explanation when it helps the reader recognize the concept.

Use `tutorial-skill`'s prerequisite analysis and first-principles method when available. Apply them in the finished prose. Reserve the conversational delivery-choice question, pauses and understanding checks for a separately requested chat explanation.

Write in a natural academic register appropriate to an outside scientist. Give each paragraph one point and connect it to the next by the observation, comparison or inference that warrants the transition. Use one term per concept and words that reflect the strength of the evidence. Replace a mechanism label, generic praise, stock transition or comment about the writing process with the concrete statement the reader needs.

Before relying on a theorem or equation, explain what it says, the assumptions it uses and how the study applies it. Keep enough in the main text to use the result. For a complex supporting tool, link to a fuller explanation in SI at the same reader baseline. Include a proof when requested or when the derivation is itself a contribution.

Define symbols, indices, ranges, units and object types at first use. Give each symbol one meaning within its scope. Use italic scalars, bold lowercase vectors, bold uppercase matrices and tensors, and upright group, operator, function and descriptive subscript names. State departures explicitly. Give shapes and axes for non-scalar quantities. Specify domains, measures, normalization, cutoffs, boundary conditions and the coefficients the method requires. Match formulae to implemented tensor layouts and state the transformation law for symmetry claims. Define recurring LaTeX symbols in the shared preamble. Write unit division with `/` and positive denominator exponents throughout the report and SI, including in displays, as in `1/cm`, `m/s²` and `J/(mol K)`.

## Present the Evidence

For numerical results, start from the quantity the claim refers to, the conditions and cases included, and how the value was obtained. Use [Quantitative results](references/quantitative-results.md) to check a comparison, uncertainty or calibration and to generate prose values, tables and figures from the same analysis.

Choose a display by the work it saves the reader. A plot reveals a pattern or distribution, a table allows exact lookup, and a schematic makes a spatial relationship, mechanism or transformation visible. Distinguish a schematic or hypothetical example from measurements. Give a multi-panel figure one question and let each panel supply a different part of the answer. Compare like conditions on common axes. Show paired changes, the reference line or band, and the relevant range when they bear on the conclusion. Use an inset for detail or a compact overview for many cases. Keep table cells easy to read and split crowded tables at a meaningful boundary.

Use one publication-ready Nature/PRL-style design throughout the report and SI. Draw at the intended insertion width. Keep all figure text in English, including axes, legends and annotations. Use Times New Roman and compatible mathematical fonts at approximately body-text size on the finished page. Preserve editable sources, vector text and lines. Use the PDF figure in the report wherever the reading format supports it. For a Markdown renderer that needs a preview, embed SVG or PNG and link to the canonical PDF.

Use Seaborn's `muted` palette for categories, a sequential palette for magnitudes and a diverging palette around a meaningful midpoint. Use the existing plotting environment and install `seaborn` there when needed. Keep colors and axis labels consistent across figures, with distinguishable markers, line styles or direct labels for important comparisons.

Label panels in reading order using bold, upright lowercase letters without parentheses at the upper-left. Write captions in the report's language. Explain the marks, conditions, main observation and, where applicable, unit of replication and meaning of an interval. Interpret the result in the nearby prose. Place each display close to its first substantive citation, preferably on that page or the next. Use stable references, first-citation numbering and a separate SI series.

## Interpret Findings and Open Questions

Use the discussion to explain what the findings imply, how they relate to prior work and what evidence, counterexample or change of assumptions could alter the conclusion. When a result changes direction across conditions, state the dependence. When it gives a bound, explain the assumptions and direction. Keep the decisive qualification beside the claim wherever it recurs. Discuss other limitations together in order of consequence.

Write verified findings as ordinary prose. Use a bold bracketed prefix for an unresolved scientific point in the main text, SI, captions or notes. Use `\ReportStatus{...}` in LaTeX and bold bracketed text in Markdown.

| Flag              | What the reader needs                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **[Hypothesis]**  | A proposed explanation, its basis and an outcome that would help distinguish it from alternatives. |
| **[Preliminary]** | The evidence already obtained and the specific check needed to establish reliability or scope.     |
| **[TODO]**        | The outstanding scientific investigation and the question it should settle.                        |

Use an inexpensive authorized check when it can settle a point. Integrate its result where it changes the argument. If the user requests a follow-up research plan, develop it in the main text. For each step, connect the uncertainty, the method or relevant control, the possible outcomes and the decision each would inform. Preserve the user's chosen priorities.

## Revise, Verify and Deliver

Read author-maintained passages, bibliography and research plans from disk before revising them. Preserve a recoverable copy for restructuring and check the revision against the author's version. Trace a correction to its source. Regenerate affected numbers and displays, replace superseded claims and flags, and reconcile headings, notation, captions, cross-references and conclusions throughout the authorized deliverables. Organize the scientific account by reasoning, conditions or physical time. Record the history of writing and execution in the agent record. When a companion manuscript is requested, make it standalone and reuse the same verified evidence.

Inspect the report in its intended reading format. Include a `.gitignore` for generated or temporary files in every report directory, including outside Git. For LaTeX, keep chapters under `chap/` and build products under `build/`. Format authored prose one sentence per source line with `latexindent`, preserving paragraph breaks. Compile the selected template, inspect the log and scan the pages for broken citations or references, missing glyphs, misplaced floats and overflow. Inspect figures on the rendered page for label size, overlap, clipping and alignment. Correct the responsible source and verify the result.

For a completed draft or substantial revision, use a fresh subagent by default to check whether the intended reader can follow the argument and whether the evidence and rendered displays support it. Verify the findings, fix supported issues throughout the affected material and have the checker revisit substantive corrections. Small edits need a check of their direct consequences. If independent checking or rendering is unavailable, perform the remaining checks and identify the limit at handoff.

Deliver the requested source, referenced assets and any SI. For LaTeX, place the verified `main.pdf` beside `main.tex`. Summarize what was established and which scientific questions remain in the user's language.

## Requested Manuscript Review and Reviewer Responses

Use [Peer review and revision correspondence](references/peer-review.md) when the user explicitly requests a manuscript assessment, re-review or author response. For a review, return evidence-grounded findings on the supplied version. For a reply, address the concern using the actual status of the work. Keep manuscript editing, submission and correspondence within the requested scope.
