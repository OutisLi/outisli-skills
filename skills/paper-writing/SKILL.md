---
name: paper-writing
description: >-
  Write and revise a scientific paper: draft from a claim instead of a component
  list, tighten or shorten a draft that has become long or padded, state each
  number and claim at the strength the evidence supports, and build the figures
  that carry the same argument. Covers title, abstract, introduction, results,
  related work, discussion, limitations, captions and length triage, plus what a
  panel must claim, series encoding, color-vision checks and print-size layout. Use when
  writing a section, asked to tighten or shorten text, told a claim is
  unsupported, or asked to fix, restyle or rebuild a figure. Field- and
  venue-agnostic, unlike a venue-specific template.
---

# Paper Writing

A paper is an argument with evidence attached. The writing succeeds when a reader can state, after one pass, what was asked, what was found, and how far the finding reaches.

Two failures account for most of the rest. A paragraph with no single point, and a claim wider than its evidence. Most of this file is about the first, because it is the one that appears at generation and is expensive to undo.

One decision sits above both, and it fixes how much space each part deserves: write down what this paper adds, separately from what it uses. Features that already exist do not earn space, however much work they took.

The first item of a contribution list is where this fails most often. An item that restates a design inherited from earlier work looks like a contribution and is not; rewrite it until every item is something that did not exist before this work. The same test decides what earns space at every scale: the title, what the introduction promises, which experiments are described in full, and which get one clause. A paragraph that is well written and answers a different question than the paper's is cut, not shortened.

## How to use this file

Match the size of the pass to the request. The full procedure is for a manuscript that is about to be submitted, not for one paragraph.

| Request                             | Do                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Write a section from scratch        | Section 3 for that section's job, then Part A; run section 2 before finishing, and section 6 on any number written. |
| Tighten one paragraph               | Section 5, then section 7 sentences of that paragraph. No ledger.                                                   |
| Tighten a section or a few pages    | Section 5 and 7, then section 6 claims that carry numbers.                                                          |
| Fix one claim a reviewer challenged | Section 6, on that claim only.                                                                                      |
| Fix, restyle or rebuild a figure    | Section 10, plus section 9 for the caption.                                                                         |
| Manuscript before submission        | Everything, in the order written below.                                                                             |
| Reviewer says the text is too long  | Section 9 length triage first; it usually resolves half the request.                                                |

The evidence rules in section 6 apply to writing as well as revision. A number typed for the first time is a number that has not been checked.

Where this file and the repository's own rule file disagree on format, build or naming, the repository wins. A paper need not have a repository, a LaTeX build or a template; when it has none, the rules below still apply and the build step in the checklist is dropped.

`working-report` owns the research report, the LaTeX template and build, the manuscript review letter and the reply to reviewers. This file owns the manuscript prose itself. Where both are loaded, use `working-report`'s status vocabulary for unresolved points (`\ReportStatus{}` in LaTeX, bold bracketed text in Markdown) so one convention governs the document.

## Part A. Write

### 1. Fix the argument before writing a sentence

Write these four lines before drafting. Not a section outline: four sentences.

```
Question   What is not known, and who needs it.
Answer     What this work establishes, in one sentence without hedging.
Warrant    What makes the answer follow: a derivation, a measurement, a comparison.
Scope      Where the answer stops holding.
```

A paper with several contributions states one primary answer and lists the others as support. `We report A, and additionally B` is a legitimate answer; the rule is that a reader must be able to say what the paper is mainly about.

If the warrant cannot be named, the claim is a hope. If the scope cannot be stated, the claim is probably too wide.

Every paragraph serves one of these four. A sentence that serves none is deleted, however good it sounds.

### 2. The padding a draft acquires, and how it is produced

Long text is a planning artifact, not a style choice. These are the moves that produce it. Read the list before drafting, because every one of them is easier not to write than to remove.

| Tic                                        | Example                                                  | Write instead                                                                                            |
| ------------------------------------------ | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Announcement opener                        | `In recent years, X has attracted increasing attention.` | The requirement itself, or nothing.                                                                      |
| Restating the requirement before answering | `To address this question, we first consider ...`        | Answer it.                                                                                               |
| Meta-comment                               | `This section describes how the model is built.`         | The first claim of the section.                                                                          |
| Nominalized verb                           | `performs an evaluation of`                              | `evaluates`                                                                                              |
| Generic importance                         | `X plays a crucial role in Y`                            | What X does to Y, concretely.                                                                            |
| Triadic list                               | three items where two are true                           | The two that are true.                                                                                   |
| Paired emphasis                            | `not only accurate but also fast`                        | `accurate and fast`                                                                                      |
| Throat-clearing                            | `It is worth noting that ...`                            | The note, if it is worth noting.                                                                         |
| Stacked hedge                              | `may potentially suggest`                                | `suggests`                                                                                               |
| Chained connective                         | `Furthermore, ... Moreover, ... Additionally, ...`       | Reorder so the sequence is visible; connect by content.                                                  |
| Closing recap                              | `Taken together, these results show A and B`             | The relation they establish. Keep the sentence when it joins results; delete it when it only lists them. |
| Empty intensifier                          | `significantly`, `crucially`, `notably`                  | The number that makes it significant, or the test when `significant` is meant statistically.             |

Two habits prevent the rest: write each paragraph's point as one line before writing the paragraph, and keep one assertion per sentence, so an assertion you have not decided shows up as a sentence you cannot finish rather than hiding inside a longer one.

For the full inventory, with the test that distinguishes a recap from a thesis and the cases where the fix is to add a sentence rather than cut one, see [padding-moves.md](references/padding-moves.md).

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

Do not assemble a paragraph from sentences you already have. Write the claim, then the evidence, then the consequence, and stop.

A worked sequence, in a neutral setting:

**Claim line (written first, not in the paper):** `The two estimation routes disagree about whether the effect is established at all.`

**Paragraph, written from it:**

> The two estimation routes point in the same direction but disagree about whether the effect is established. The first, applied to the full sample, gives a reduction of about 12 percent with an interval that excludes zero. The second, restricted to the subsample with complete records, gives about 4 percent and an interval that includes zero. The difference tracks the dropout: records missing from the subsample are concentrated among the larger effects, so the restricted estimate is pulled toward zero rather than being more precise.

**What was deliberately not written:** `In order to investigate this question, we first describe the two estimation routes. The first route is based on ...` (throat-clearing and restatement), a sentence announcing that the two routes were compared (the first sentence already does that), `Taken together, these results have important implications` (a recap that names no relation), and an adjective in front of each number (the numbers carry the argument).

The paragraph has one point, four sentences, one claim each, and no sentence that could be deleted without losing something the next sentence needs.

## Part B. Revise

### 5. Cut a paragraph to its constraint

The highest-yield single revision: replace a list of components with the constraints that produce them, and give each constraint its consequence.

**Before.** A sentence per component with its own consequence, a sentence restating the list, a closing sentence naming the combined property: three statements, one claim.

**After.** Three sentences: the count, each condition with what it buys, the resulting property under one name.

```
<N> constraints shape the design.
<Condition 1>, so <consequence 1>; and <condition 2>, so <consequence 2>.
Together they give the property the name announces: <name>.
```

Both halves of each clause are required. A version that gives the two conditions without their consequences is a shorter list, not an argument, and it is the most common way this move is applied wrongly. A condition that names a component of the design is also a description: delete every such noun, and if nothing remains, push up one level and ask what property of the problem forces the component to exist.

The reduction is done only if it still says why the design has this form and leaves a reader who skipped the deleted sentences able to follow the next paragraph. Two rules then decide where the removed material goes. The shortest explanation the reader needs in order to follow the argument from one result to the next stays in the body. Reproduction detail — parameters, per-case values, alternative settings — moves to Methods or a supplement; only material the reader can reconstruct from what remains is dropped outright.

Worked example, the constraint table and the three content tests: [paragraph-shape.md](references/paragraph-shape.md).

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
- **Do not undersell either.** `more accurate than` where `at least as accurate as` understates, and `consistent with` where the evidence does establish the mechanism, are errors of the same kind.
- **Disclose unequal comparisons** in one clause, or move them out of the win/loss sentence.

Ledger template, the recomputation examples, the five verdicts and the novelty-claim procedure: [claim-audit.md](references/claim-audit.md).

### 7. Write sentences that carry one assertion each

- **One assertion per sentence.** Two independent clauses joined by a semicolon are usually two claims, and the second is under-served.
- **Split the chain.** Semicolons, mid-sentence colons and dashes joining independent clauses become separate sentences, except in a list, a formula introduction, or a parenthetical citation.
- **Subject before its qualification, and the qualification beside what it limits.** A long clause in front makes the reader hold it before knowing what it qualifies; a condition left in the sentence's tail attaches to everything before it. Move it to the item it restricts, and repeat the connective when a parallel list shares it.
- **Delete the pseudo-inference.** A sentence beginning `Thus`, `Therefore` or `Taken together` that restates the previous sentence adds nothing. If the paragraph then feels unfinished, the missing content was the point.
- **No personified method.** `The metric rewards X` becomes `X scored higher`. In fields whose style requires impersonal Methods, use the passive rather than `we`; journal style overrides this preference.

Tense and voice: past for what was done, present for what holds, present for what the figures show.

Before/after pairs for each rule: [sentence-craft.md](references/sentence-craft.md).

### 8. Keep one name per thing

- **One term per concept**, propagated to every section, caption, table header, note and figure label.
- **An acronym names the mechanism the paper claims.** Expand it, check that the expansion describes the components, then propagate the new expansion everywhere.
- **One meaning per symbol in a scope.** Rename on collision; split a symbol that has taken two roles; update every equation, caption and note that used it.
- **Grep before calling a rename done.** A rename that stops at the main text leaves the supplement contradicting it.

### 9. Displays and length

**Captions.** A table caption is a title; general definitions go in an unmarked note below the table; superscript notes attach to a specific cell or column. Explain every typographic device: bold, underline, arrow, dagger — a downward arrow on a column header says which direction is better, and one arrow per column saves a sentence in the caption.

A figure caption has three layers, in this order:

1. **A bold title sentence** naming what the figure shows.
1. **One bolded letter per panel** (`a`, `b`), each followed by what that panel measures, not by a description of the picture.
1. **The conditions needed to read it**: what the errors are against, what the band or bar is, what the guide line means, how many runs each point averages.

Anything longer belongs in the text or a supplement. A caption that carries a table of reference values is doing the supplement's job: keep the pointer and move the numbers. A caption that repeats a number the text already gives at the claim spends its length twice.

**The headline display.** One figure or table carries the main result. Put it where the paragraph making the claim can cite it without a page turn; cite it in that sentence and stop, rather than walking through its panels in prose.

**Main text versus supplement.** Where a result belongs depends on where the reader needs it, in either direction.

- **Evidence that supports a claim the argument makes belongs in the main text.** A control or ablation that tests the design reason is not background: if the paper argues that a component is necessary, the experiment removing it belongs beside the argument, not in the supplement. Promoting it to a main figure is the right move.
- **Detail for checking and reproducing belongs where it is easiest to find.** Per-case values, alternative settings and protocol parameters move to the supplement, with a pointer.
- **Move a table out first** when a figure makes the same point: a figure is read, a table is consulted.

**Length triage.** When a section is too long, cut in this order:

1. Protocol recaps that appear a second time.
1. Restatements of a result already given in another section.
1. The second-best baseline, or a case that repeats a pattern.
1. Detail that belongs in Methods or a supplement, moved rather than cut.
1. Never the decisive number, the condition under which it holds, or the comparison that makes the claim meaningful.

There is no target length. A section is as long as its claim and its evidence require, and the venue's page limit is the only hard number. What the ranges below are good for is detecting a section that has drifted, not prescribing one:

- **An abstract that exceeds ~200 words** usually restates its own elements.
- **A sentence over ~35 words** usually holds two assertions.
- **A paragraph over ~6 sentences** usually holds two points.

If a draft exceeds one of these by a little and every sentence earns its place, keep it. If it exceeds by a lot, the excess is padding, not content.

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

### 11. Revise without destroying what others decided

Applies when the draft is shared, co-authored or under revision.

- **Learn why the text reads as it does before changing it.** Never reintroduce a number or claim that was deliberately removed.
- **Change a sentence only for a factual error, a broken causal link, an unsupported claim, or an explicitly requested point.** Paraphrasing valid text forces a re-audit of unchanged claims and buries the real change.
- **Prefer a line-local edit.** If a paragraph must be rebuilt, say why.
- **Removing content is a normal revision; silently removing someone's recent addition is not.**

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
- [ ] Question, answer, warrant and scope each fit in one sentence
- [ ] Each paragraph serves the paper's answer, its warrant or its scope, and its claim is in its first or second sentence
- [ ] No opener, meta-comment, recap or intensifier from the section 2 table
- [ ] No sentence restates the one before it

Claims
- [ ] Every prose number traces to its source: a table, a figure, the source data or a stated derivation
- [ ] Every ratio recomputed; derived values carry "about", name their two terms and their condition
- [ ] Superlatives name a class and rest on a check
- [ ] Conditions appear in the claim, not only in the caption

Structure
- [ ] Abstract ends on a consequence, not a task list
- [ ] Introduction carries no protocol
- [ ] Each Results heading can be turned into a claim
- [ ] One home per fact; other mentions are pointers
- [ ] Contributions list (if any) states capabilities, not components

Language
- [ ] No clause chain joining two assertions into one sentence
- [ ] Subject before its qualification; the qualification beside what it limits; past for what was done, present for what holds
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
