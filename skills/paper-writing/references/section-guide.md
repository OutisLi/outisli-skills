# Section Guide

What each part of a paper must do, and the sequence within it. These are defaults for an empirical paper in the IMRaD family. Skip or merge sections the venue does not use, and read the venue's own conventions first.

## Title

Name the capability, result or regime the paper reaches, not the technique used to reach it. A reader outside the subfield should be able to decide whether the paper is relevant. Use the same noun phrase as the abstract's "what we did" sentence, so the two reinforce each other. An acronym costs the reader and earns nothing unless it already exists in the field. State whether the title names a result (`X exceeds Y at Z`) or a capability (`X for Z`); do not mix them.

## Abstract

Six elements, in this order. Merge or drop one where the venue's length or the paper's content leaves no room for it; do not repeat an element to fill the space.

1. **The requirement.** What the field needs, as a property of the problem.
1. **The obstacle.** What current approaches cannot deliver together, or cost.
1. **What we did.** `Here we introduce/show X, which ...`, naming the mechanism in plain words.
1. **The decisive evidence.** The one or two numbers that make the claim checkable, each with the reference the reader needs: a baseline, a ratio, an order of magnitude.
1. **The demonstration.** Which cases show it, as evidence rather than a task list.
1. **The consequence.** What becomes possible, computable or measurable.

The last sentence is the one readers remember. Do not spend it on a summary.

## Introduction

One paragraph per step, in this order; merge two steps when the venue's length or the argument's weight forces it:

1. **The requirement.** What the field provides, and what it still needs. One concrete landmark example; not a list.
1. **The obstacle.** What the state of the art costs, or which two desirable properties it cannot hold at once. Name the mechanism of the trade-off.
1. **The root cause.** Why the obstacle exists. This paragraph earns the novelty, because it says what a fix must change.
1. **This work.** What was built or found, and which cause it removes.
1. **The result, as a capability.** What is now possible, with the few headline numbers that make it concrete.

Three rules prevent most introduction problems:

- **Each paragraph opens with its own claim.** A paragraph opening `In addition,` or `Furthermore,` is a continuation and should be merged into the previous one.
- **No protocol.** Which datasets, baselines, instruments and aggregation rules belong to Results or Methods. The introduction says what was compared.
- **Do not enumerate contributions here** if the paper has a contributions list; one sentence naming the main answer, then a pointer.

## Related work

Write prior work where the reader needs it.

- **In the introduction, by position.** One or two sentences and two or three representative citations establish the obstacle. Ten citations saying the same thing tell the reader nothing.
- **A separate section where the field expects one.** Organize it by the criteria this paper uses, so each entry sets up a comparison, not an annotated bibliography.
- **Position, then delta.** After naming what prior work achieved, say what changed: cost, regime, accuracy, or the condition under which the earlier limitation no longer holds.
- **Cite the specific claim.** A citation beside a general statement supports nothing. Cite the source of the number, at the number.

## Contributions

One bulleted list is the one legitimate enumeration in a paper, and it is exempt from the reduction rule applied to paragraphs. Use it when the venue or field expects one.

- Each item is something that did not exist before this work. An item describing prior art, or a capability already published, is not a contribution and is the most common defect of this list.
- Each item is a capability, not a component.
- Each item names its evidence in the same breath, or points to the section that proves it.
- Do not restate the abstract. The list says what was contributed; the abstract says what it means.

## Results

Each subsection owns one claim, named in its heading as a short noun phrase. A heading that cannot be turned into a claim means the subsection holds measurements without a conclusion.

Inside a subsection:

1. Open with what was tested or found, not with the setup.
1. Say what the comparison shows before the individual values: which cases agree and within how much, which case is the exception and by how much.
1. Give the number if the reader needs it to judge the claim, split when the components differ. `The error is higher` becomes `the first error measure is 5% higher and the second is nearly unchanged`; the asymmetry is the finding.
1. Name the scope: which cases, conditions, baseline.
1. End on the strongest fact established, not on a recap.

A subsection that reports each value in turn and never states the pattern has not made a claim, however accurate the values. State the pattern, the representative value and the exception; a list of values states none of the three.

## Discussion

Three questions. Answer each where the paper has something to say about it, and merge them when the answers are short:

1. **What was established**, in the terms of the introduction's obstacle, without repeating the Results numbers.
1. **What it enables**, and what it does not.
1. **The boundary and the next step**, one sentence per unimplemented extension, ending on the transferable principle rather than on a narrow case.

## Methods

A specification, not an argument. A reader should be able to reimplement from it. Order it as the procedure runs, which for an experiment means materials and apparatus, measurement, analysis, then validation; for a computation, inputs, then training, then representation, operation, output and deployment.

State what a quantity **is** before how it is computed or rounded. `The retention figure is the fraction of cases still within tolerance after the second stage, reported as a percentage` puts the object first; the reverse order makes the reader hold an unlabeled number.

Move parameters that no reader needs in order to reimplement into a supplementary note, and leave a cross-reference.

## Limitations

Put a limitation where a reader would otherwise over-read the result.

- **The caveat that changes the reading sits beside the claim**, in the same sentence or caption, not three sections later.
- **The limitations paragraph covers scope**, not everything not attempted. One sentence per genuine boundary.
- **Say what would change the conclusion.** `This holds for X; outside X the argument does not apply` is useful. `Future work could explore Y` is not, unless it names why Y could change the answer.
