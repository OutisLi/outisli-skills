---
name: paper-writing
description: >-
  Write and revise scientific manuscripts and the figures that support their claims. Use to draft a section, tighten the main text, place evidence in figures or supplementary material, polish formulaic or AI-sounding academic prose in the author's voice, check a quantitative claim, or rebuild a publication figure.
---

# Paper Writing

A paper is an argument with evidence attached. The writing succeeds when a reader can state, after one pass, what was asked, what was found, and how far the finding reaches.

Identify what the study adds and credit the work it builds on. Explain an established method when its assumptions affect the comparison or the reader needs it to understand the result. Give the most space to the findings on which the paper's answer depends.

## Choose the scope of the edit

| Request                                 | Where to start                                                                          |
| --------------------------------------- | --------------------------------------------------------------------------------------- |
| Draft a section                         | Use sections 1–4 to identify its purpose, then section 6 to check the claims it makes.  |
| Tighten a paragraph or polish its voice | Use sections 2, 5 and 7. Work from the evidence and the author's wording.               |
| Shorten Results or the main text        | Use section 9 to decide where the evidence belongs before editing individual sentences. |
| Integrate a new result or qualification | Use sections 6 and 11 to update the claim and the passages that depend on it.           |
| Correct a challenged claim              | Apply section 6 to the claim and its source.                                            |
| Fix or rebuild a figure                 | Use section 10 for the figure and section 9 for its caption and placement.              |
| Prepare a manuscript for submission     | Check the argument, evidence, language, displays and build across the manuscript.       |

Where this file and the repository's own rule file disagree on format, build or naming, the repository wins. A paper need not have a repository, a LaTeX build or a template; when it has none, the rules below still apply and the build step in the checklist is dropped.

`working-report` owns the research report, the LaTeX template and build, the manuscript review letter and the reply to reviewers. This file owns the manuscript prose itself. Where both are loaded, use `working-report`'s status vocabulary for unresolved points (`\ReportStatus{}` in LaTeX, bold bracketed text in Markdown) so one convention governs the document.

## Part A. Write

### 1. Fix the argument before writing a sentence

Write these four lines before drafting. Not a section outline: four sentences.

```
Question   What is not known, and who needs it.
Answer     What the evidence establishes, including the qualification it needs.
Warrant    What makes the answer follow: a derivation, a measurement, a comparison.
Scope      Where the answer stops holding.
```

A paper with several contributions states one primary answer and lists the others as support. `We report A, and additionally B` is a legitimate answer; the rule is that a reader must be able to say what the paper is mainly about.

If the warrant cannot be named, the claim is a hope. If the scope cannot be stated, the claim is probably too wide.

Each paragraph helps the reader follow the question, answer, evidence or scope. Keep the definitions and intermediate steps the reader needs to reach the next claim.

### 2. Make each paragraph specific to the study

Identify the paragraph's scientific purpose before polishing its wording. A passage that could appear unchanged in an unrelated paper usually needs a more precise subject. Name the operation performed, the observation made, the assumption used or the question that the previous result raises. A definition or transition earns its place when the reader needs it to follow what comes next.

Replace praise with the property the study actually established. For instance, a comparison of completion times can support a claim about speed. A claim about resource use needs a resource measurement. Use the available evidence at its stated precision. When the evidence is missing, narrow the sentence or identify what the author needs to verify.

Read adjacent sentences together. Keep a transition that explains a contrast or an inference, and a closing sentence that draws a conclusion from several observations. Cut an announcement or recap when the surrounding text already does its work. See [Padding moves](references/padding-moves.md) for examples of both removing filler and supplying a missing premise.

### 3. Shape each section to its job

Each section has one job and one sequence. A section that tries to do two, such as an introduction that also carries the protocol or an abstract that also lists the tasks, reads long because it is two sections sharing one heading.

| Section       | Its job                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------ |
| Title         | The capability, result or regime the paper reaches, in the abstract's own noun phrase.     |
| Abstract      | Requirement, obstacle, what we did, decisive evidence, demonstration, consequence.         |
| Introduction  | Requirement, obstacle, root cause, this work, the result as a capability.                  |
| Related work  | Prior work organized by the comparison this paper makes, placed where the reader needs it. |
| Contributions | Capabilities, each with its evidence; never prior art or a component.                      |
| Results       | One claim per subsection, named in its heading; the pattern before the values.             |
| Discussion    | What was established, what it enables, the boundary and the next step.                     |
| Methods       | A specification a reader can reimplement from, in the order the procedure runs.            |
| Limitations   | Each boundary beside the claim it limits, and what would change the conclusion.            |

The sequence within each section, its common defects and the exceptions a venue forces: [section-guide.md](references/section-guide.md).

### 4. Write a paragraph from its claim

Start from the finding and the source that supports it. Supply the context the reader needs to interpret the evidence, then state the consequence if it adds an inference.

Suppose two screening rules were applied to the same 80 records. Rule A flagged 12 records and rule B flagged 20. The true status of the records was unknown.

> Rule B flagged 20 of the 80 records, compared with 12 for rule A. Reference labels were unavailable, so the relative accuracy of the rules remains unknown.

The counts answer how often each rule flagged a record. The qualification belongs in the same paragraph because flagging more records could otherwise be read as finding more true cases.

## Part B. Revise

### 5. Tighten a paragraph around its point

Decide what the reader would lose if the paragraph disappeared. Keep the sentence that establishes the result, comparison or necessary premise. Combine sentences that do the same work. In a design paragraph, a list of components often becomes clearer when organized by the constraints that shaped the design and the consequence of each constraint.

Test each purported constraint by describing it without the component name. If only the name remains, identify the dependency or restriction that makes the design useful. Link each genuine condition to its consequence, and state their combined effect only if the paper needs it.

Read the shortened paragraph into the next one. Keep the premise needed to make that transition. Section 9 gives the destinations for detailed evidence and procedures. See [Paragraph shape](references/paragraph-shape.md) for a worked example.

### 6. State claims at the strength the evidence supports

Applies to sentences that compare, quantify or claim novelty. Scale the effort: a paragraph, check its numbers; a manuscript, keep a ledger of one row per sentence that carries a number, a comparison, a novelty statement or a causal link, with where the check is possible and a verdict for each.

Four tests decide whether the number holds:

- **Traced.** It traces to its actual source — a cited table, a figure, the source data or a stated derivation — at the precision the prose uses.
- **Recomputed.** Every ratio and percentage is recomputed from the source entries, since a ratio survives a late change to a sample size or baseline that nothing recomputes.
- **Precision-matched.** A value derived from rounded entries takes `about`, and a ratio keeps no more significant figures than its inputs support.
- **Named as defined.** The quantity keeps the definition the figure uses, because one quantity under two names invalidates every comparison built on it.

A derived ratio earns its place when it is the claim and names its two terms, its reference set and its condition.

Then scope the claim:

- **Superlatives need a class and a check.** `fastest`, `largest`, `first` become a named class plus a measured range, or the statement is cut. `To our knowledge ... the previous record` is the honest form when the check is a literature search.
- **Put the conditions in the claim.** A result obtained on one instrument, one population or one precision names that condition where it could otherwise be read as general.
- **Match the verb to the evidence.** Name the measures on which one method performs better and any measure that changes the comparison. Use causal language for an established causal link. When the observation also fits another explanation, state which interpretation it supports and what remains uncertain.
- **Disclose unequal comparisons.** Keep differences in coverage, conditions or precision beside any claim they qualify. Report the remaining protocol details with the comparison data.

Ledger template, the recomputation examples, the five verdicts and the novelty-claim procedure: [claim-audit.md](references/claim-audit.md).

### 7. Polish the prose in the author's voice

For a wording edit, take nearby accepted prose or a supplied writing sample as the guide to terminology, pronouns, spelling and register. Follow the manuscript's conventions where no sample is available. Preserve distinct phrasing that is clear and precise.

- **Give the action a subject.** Name who made a choice, what a procedure computes or what a measurement shows. Prefer a direct verb to a phrase announcing that an analysis was performed.
- **Keep the condition next to its claim.** Place a modifier beside the quantity, case or action it limits. Repeat a connective when parallel clauses would otherwise give the modifier two possible readings.
- **Let the reasoning set the rhythm.** Give a decisive observation its own sentence when surrounding clauses obscure it. Keep a premise and its immediate consequence together when splitting them would make the connection harder to follow. Parallel phrasing helps the reader compare matched cases.
- **Preserve scientific meaning.** Compare the revision with the source for direction, magnitudes, units, comparison set, citations and uncertainty. Keep a qualification that distinguishes a proposed explanation from a measured effect. Correct a substantive error explicitly within the requested scope.

Use tense to distinguish completed work from what a figure shows or a derivation establishes. See [Sentence craft](references/sentence-craft.md) for examples of pacing, qualifiers and evidence-calibrated verbs.

### 8. Keep one name per thing

- **One term per concept**, propagated to every section, caption, table header, note and figure label.
- **An acronym names the mechanism the paper claims.** Expand it, check that the expansion describes the components, then propagate the new expansion everywhere.
- **One meaning per symbol in a scope.** Rename on collision; split a symbol that has taken two roles; update every equation, caption and note that used it.
- **Grep before calling a rename done.** A rename that stops at the main text leaves the supplement contradicting it.

### 9. Place evidence in the main text, captions and supplement

**Captions.** A table caption is a title; general definitions go in an unmarked note below the table; superscript notes attach to a specific cell or column. Explain every typographic device: bold, underline, arrow, dagger — a downward arrow on a column header says which direction is better, and one arrow per column saves a sentence in the caption.

A figure caption has three layers, in this order:

1. **A bold title sentence** naming what the figure shows.
1. **One bolded letter per panel** (`a`, `b`), each followed by what that panel measures, not by a description of the picture.
1. **The conditions needed to read it**: what the errors are against, what the band or bar is, what the guide line means, how many runs each point averages.

Place the main figure or table close to the first passage that relies on it. State the finding in that passage and cite the display. Give the definitions, units, reference conditions and statistical conventions needed to read the caption on its own. Give the full numerical report one identifiable home and repeat a value where the reader needs it to interpret a standalone caption, abstract or comparison.

**Select the evidence the reader needs to judge the claim.** For a measurement, give the comparison, the magnitude and the uncertainty that affects interpretation. Report the prespecified analysis when there is one. For exploratory work, identify the analysis that answers the question and explain the choice if alternatives disagree. For a derivation, keep the assumptions and the step on which the conclusion turns.

| What a result contributes                                                                                                        | Where the reader needs it                                                                                                                                             |
| -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Establishes the finding, rules out a central alternative, or changes the direction, size, credibility or scope of the conclusion | State it in the main text beside the claim. Give the relevant figure, table or derivation there.                                                                      |
| Checks another threshold, subgroup, estimator or setting and leaves the interpretation intact                                    | Summarize the check if the reader needs reassurance. Put the full comparison in a supplementary table, appendix or other accessible record and point to its location. |
| Documents how the data were obtained, processed or reproduced                                                                    | Give the procedure in Methods and detailed inputs, outputs or diagnostics in the appropriate supporting material.                                                     |

Choose by the role of the evidence in this paper. A control can supply the decisive evidence for a mechanism. A subgroup in which the effect reverses limits the main conclusion even when the complete subgroup table belongs elsewhere. Keep information required by the user or venue in its specified location.

**Shorten by function.** Re-read a Results paragraph without sentences that repeat a protocol, enumerate values already shown, or anticipate objections. Restore the explanation, comparison or qualification needed to evaluate the result. When several diagnostic steps resolve an apparent contradiction, give the resolution in the body and point to its verification. Develop the steps in the body if that resolution is itself the discovery. Preserve the underlying evidence and verify the destination of any material moved. Use the space the argument requires within the user's or venue's limits.

### 10. Make the visual carry the same argument as the text

A figure is not decoration for a paragraph; it is a second statement of the same claim, and it fails the same two ways: data with no claim, or a claim its comparison cannot support. Four decisions, in order, before any drawing:

```
Claim     The sentence a reader should be able to say after one look.
Falsify   The comparison that would contradict it, and whether it is drawn.
Read off  The channel the reader uses: position, length, area, color, angle.
Export    The print width, in millimetres, and the font floor at that width.
```

A legible figure of the wrong comparison passes every styling check, which is why the skeleton comes first. Then check the three things a reader can fail at: what the panel plots, how accurately the comparison is read, and what the mark says about its own stability.

- **What the panel plots.** The heading names the measurement, the system and the scope, not the category.
- **How accurately it is read.** Position and length carry a quantitative comparison; color and area do not, and a dual y-axis encodes nothing.
- **What the mark says about its stability.** Every aggregate carries its interval, named in the caption, and any truncation, break or failed run is part of the claim rather than an omission.

Everything else — identity, panel composition, color vision, export — is settled once and then checked mechanically: one series keeps one identity across the paper, and a figure that fails in greyscale or at print size is fixed in the script, not in the drawing program.

The plotting script is part of the evidence: it reads the table the paper prints, asserts that every expected point was plotted, and compares what was drawn to the source arrays. Decisions, worked cases, schematics, rebuilding lost figures, export settings and the reviewer-response procedure: [figure-craft.md](references/figure-craft.md).

### 11. Integrate revisions into the manuscript

Read the affected passage, its evidence and any settled editorial decisions. Preserve accepted wording outside the requested change. When new evidence arrives, identify the existing sentence it supports, changes or qualifies. Rewrite the affected paragraph around the current result. Remove any conclusion the evidence supersedes and any explanation now given twice. Add a separate paragraph when the evidence answers a distinct scientific question.

Re-read the surrounding argument after the edit. Update affected headings, captions, cross-references and summary claims. If a reviewer prompted the change, include in the manuscript what a reader needs to judge the study. Explain the response to the reviewer in the response letter when one is requested. Report substantive changes to a shared draft so co-authors can trace them.

### 12. Mark what you cannot resolve

A plausible sentence standing in for an unverified fact is worse than a visible gap. Use a marker that fails loudly and can be searched. In LaTeX, use `working-report`'s `\ReportStatus{}`; in a Markdown draft, its bold bracketed form. When the repository defines no convention of its own:

```latex
\usepackage{xcolor}
\newcommand{\open}[1]{{\color{red}[open: #1]}}
```

In a plain-text draft without that macro, write `[open: ...]` and keep the brackets.

Tighten the marker to say what would close it: `[open: which variant appears in Fig. 2]` is actionable; `[open: check]` is not. Clear every marker before submission.

## Checklist

Run after a full pass, not after every paragraph. Each row is the check, not its explanation; the section is the explanation.

```
Argument and padding
- [ ] The question, answer, evidence and scope are identifiable.
- [ ] Each retained paragraph contributes a finding, a necessary premise, evidence, a boundary or an interpretation.
- [ ] A sentence repeated elsewhere has a distinct scientific purpose here.

Claims
- [ ] Every prose number traces to its source: a table, a figure, the source data or a stated derivation
- [ ] Every ratio recomputed; derived values carry "about", name their two terms and their condition
- [ ] Superlatives name a class and rest on a check
- [ ] Conditions appear in the claim, not only in the caption

Structure
- [ ] Abstract ends on a consequence, not a task list
- [ ] Introduction carries no protocol
- [ ] Each Results heading can be turned into a claim
- [ ] Decisive comparisons and conclusion-changing exceptions are visible in the main text. Full results and checks are traceable where reported.
- [ ] Contributions list (if any) states capabilities, not components

Language
- [ ] The polished prose keeps the author's terminology, register and degree of certainty.
- [ ] Each condition modifies the intended claim. Consecutive sentences make the comparison or inference clear.
- [ ] One term per concept, one meaning per symbol, propagated everywhere

Displays
- [ ] Each panel has a written claim, and the comparison that would falsify it is drawn, against the strongest competitor
- [ ] Every panel heading names the measurement, the system and the scope
- [ ] Each figure caption reads alone, with N and the interval definition
- [ ] Table caption is a title; notes attach to specific cells
- [ ] Any truncation, axis break, log scale or failed run is stated or drawn
- [ ] The figure reads with the caption covered and in greyscale
- [ ] One series has one color, marker and label across every figure a reader compares
- [ ] Artwork is authored at its print width; no number is stamped in a panel that an axis or a direct label could carry
- [ ] The plotting script asserts its point count and re-verifies drawn data

Close
- [ ] Rendered pages checked for float placement and whitespace
- [ ] All entry points compile; zero errors, zero undefined references
- [ ] Every open marker resolved or listed
```

## Reporting a pass

State what changed and what was verified, not how long it took. Scale the report to the pass: a single paragraph needs one line, not a table.

```
- Claims corrected: <n>, each with old value, new value and the cell it came from
- Claims re-scoped: <n>, each with the weaker statement that now holds
- Paragraphs rebuilt: <n>, each with the constraint it was reduced to
- Terms renamed: <old> -> <new>, with the files propagated
- Facts moved: <fact>, from <home> to <home>
- Figures rebuilt: <n>, each with the panel heading, the series encoding and the points verified against the source table
- Open markers: <n>, listed
- Build: <commands>, <error and warning counts>
```
