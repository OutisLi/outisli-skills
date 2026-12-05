# Padding Moves

Use these examples when a passage sounds fluent but the reader cannot tell what happened or why it belongs in the paper. Read the sentence in context. Its scientific purpose determines whether to keep it, revise it or remove it.

## Openers

### Announcement opener

> In recent years, X has attracted increasing attention.

Open with the problem the paper actually addresses. If earlier measurements agree near the calibration point but disagree beyond it, identify the range in which they diverge and cite those measurements.

### Field survey opener

> The study of X has a long history, beginning with ... and continuing through ...

Credit the prior result the reader needs in order to understand the open question. A historical sequence earns space where the order of developments helps explain that question.

### Definition opener

> Before proceeding, we define X as ...

Define the term before relying on it. A brief definition can share the sentence that uses it. Give a definition its own sentence or equation when a reader will need to apply it through the rest of the argument.

## Setup before the point

### Restating the requirement

> To address this question, we first consider the two estimation strategies. The first strategy is ...

Answer the question. The reader already knows it was asked, because the last paragraph asked it.

### Meta-comment

> This section describes how the model is built.

The section's first claim makes that clear. A meta-comment is a placeholder for a point the author has not decided; decide it.

### Announcing the structure

> The remainder of this paper is organized as follows.

Use it only in venues that require it, and keep it to one sentence. In prose-driven journals, it is dead weight.

### Throat-clearing

> It is worth noting that ..., It should be emphasized that ..., Importantly, ...

Delete the frame and keep the note. If the note cannot stand alone, it was not worth noting.

## Redundancy

### The closing recap

> Taken together, these results show that A, B and C.

A conclusion that lists what the paragraph already established adds nothing. But a closing sentence that **joins two results into a claim neither states alone** is not a recap, and deleting it costs the paper its point.

```
recap:      "Taken together, these results show that A and B."        delete
thesis:     "Together, these results show that X now reaches the regime of
             Y, at higher accuracy than the fastest existing Z."      keep
```

The test: does the sentence contain a relation between the results that appears in neither? If yes, keep it and make the relation explicit. If it only lists them, delete it. A restored closing sentence is usually the paper's thesis, and its absence is felt as a paragraph that ends without landing.

### The circular inference

> X is fast. X is also accurate. Therefore X is fast and accurate.

`Thus`, `Therefore` and `Hence` are correct when the conclusion needs both premises and is not stated in either. Otherwise, delete.

### The doubled property

Stating the same two properties once as a list, once as a consequence, and once under a name. Pick one form: the list if the properties are independent, the consequence if one follows from the other, the name if the reader will need to reuse it.

### The restated caption

> Figure 1 shows the accuracy of the five variants. As can be seen, the variants differ in accuracy.

Cite the figure in the sentence making the claim, then continue the argument.

## Supply a missing premise

Re-read the passage as a colleague who knows the field but has not seen the analysis. Supply the missing detail at the point where the reader would have to guess.

- **Why this design and not another.** A method paragraph that states what was done, without the constraint that made it necessary, reads as arbitrary. One clause on the dominant cost, or on which part is expensive and by how much, earns the rest.
- **The step between two results.** Two findings stated in sequence imply a relation the reader may not see. Name it: contrast, agreement, or the condition under which one explains the other.
- **The condition that scopes a number.** A ratio without its reference set, a prediction without the regime it was made in, a comparison without the accuracy at which it holds.
- **What a reader needs to interpret a quantity.** The definition, the normalization, or the direction of preference, stated once, before it is used.

After the edit, read the paragraph into the next one. Keep the premise that makes the next step intelligible. Remove a sentence that only repeats work already done.

### The under-explained comparison

The mirror of too much text: a results paragraph that reports each value and never says what the comparison shows.

```
before:  "A is 12.1, B is 11.8, C is 11.9, D is 8.2, E is 12.0."
after:   "A, B, C and E fall between 11.8 and 12.1; D is 3.6 lower, at 8.2."
```

The rewrite groups what agrees into one range, then names the exception by how far it departs. It is shorter and it makes a claim. The rule: report the pattern, the representative value and the exception, not the list.

The range must be the one these numbers support. A figure may also show that the five series reproduce one curve shape, and that sentence belongs in the paper — but it is a claim about the curves, not about five scalars, and no compression of the list recovers it. Compress what the numbers say; report a shape only where the figure is cited for it.

A related move in the same direction: replace a vague comparison with its two components. `The error is higher` becomes `the first error measure is 5.2% higher and the second is nearly unchanged` — two numbers where the reader needs them, and the asymmetry is the actual finding.

## Word choice

Test vague praise against the source. In `robust regression`, the adjective names an established class of estimators. In `a robust finding`, it makes a claim about what could change without overturning the result. Name the check and its outcome if the study supplies them. With only the primary analysis available, report that finding at its tested scope.

| Tic                                     | Replacement                                                                    |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `performs an evaluation of`             | `evaluates`                                                                    |
| `is capable of producing`               | `produces`                                                                     |
| `paves the way for`                     | the supported use or concrete open question, if it matters here                |
| `delves into the complexities of`       | the quantities measured, compared or derived                                   |
| `in order to`                           | `to`                                                                           |
| `due to the fact that`                  | `because`                                                                      |
| `a large number of`                     | the documented count or range, when it matters                                 |
| `plays a crucial role in`               | the observed relation or the supported mechanism                               |
| `not only A but also B`                 | state the supported properties and the relation between them                   |
| `may potentially suggest`               | the qualification that expresses the actual uncertainty                        |
| `significantly`, `crucially`, `notably` | the measured difference, an applicable test result or the concrete consequence |
| `very`, `quite`, `rather`               | delete                                                                         |
| `respectively` (when order is obvious)  | delete, or split the sentence                                                  |

### Triadic lists

Check each item against the evidence. Keep parallel wording when several properties were genuinely assessed. Remove an item included only to complete the list.

### Empty parallelism

> The method is simple, efficient and interpretable.

Three claims in one sentence, none supported. Either support one, or state the one the evidence shows.

### Hedge stacking

> The estimate might perhaps be too high in the smallest samples.

`The estimate may be too high in the smallest samples` keeps both uncertainty about the direction and the condition under which it applies. Supply a magnitude only if it can be verified. A single qualifier can replace several words that express the same uncertainty.

## Sentence shape

### The chained qualification

> In the case where the sample is small and the variance is large, which happens frequently in the early stage of the study, the estimate becomes unstable.

Subject first: `The estimate becomes unstable when the sample is small and the variance is large, as it often is early in a study.`

### The buried claim

> It is interesting to observe that, in contrast to the first set of results, and consistent with earlier reports, the second set behaves differently.

The claim is `the second set behaves differently`. Everything before it is a qualification of a claim the reader has not yet read.

### The nominalized chain

> The implementation of the optimization of the parameterization of the model

Three nominalizations. Each turns a verb into a noun and adds a phrase to carry the lost object. `Optimizing the model parameters` is the same content, one third the length.

## Paragraph-level

### A list of components

Group components by the constraint, operation or result they jointly explain. Keep an individual component where its role changes the reader's understanding. See [Paragraph shape](paragraph-shape.md) for a worked example.

### A paragraph that seems long

Read it once without the suspected repetition. If the reader can still identify the finding and judge its support, condense the repeated material. If removing it hides a definition, comparison, contrary result or necessary reasoning step, keep that content where it is used. Split a paragraph where the scientific question changes.

### Text left over from editing

Keep conversation openers, alternative wordings and comments about editing in the reply to the author. A manuscript sentence addresses its scientific reader directly. Preserve venue-required disclosures in their designated location.
