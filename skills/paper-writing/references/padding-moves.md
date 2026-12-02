# Padding Moves

The paragraph patterns that make a draft long. Each entry gives the tic, why it appears, and the replacement. Read this before drafting; every entry is cheaper not to write than to remove.

## Openers

### Announcement opener

> In recent years, X has attracted increasing attention.

A paper rarely needs to establish that its topic matters in the abstract sense. The first sentence earns its place by stating a requirement.

Write instead: the requirement, stated as a property of a problem. `Predictions that hold far from the calibration range need a bound, not a point estimate.`

### Field survey opener

> The study of X has a long history, beginning with ... and continuing through ...

A survey belongs in a review. In a paper, use one landmark result that establishes the requirement, and cite the rest.

### Definition opener

> Before proceeding, we define X as ...

Define at first use in the sentence that uses it. A separate definition sentence counts as setup the reader pays for twice.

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

## What to add, not what to cut

Compression is not the only move. The edits that improved drafts most often **added** one sentence — a prerequisite, a reason, or a link — that the reader would otherwise have had to reconstruct.

Add a sentence when the removal or absence leaves the reader unable to see:

- **Why this design and not another.** A method paragraph that states what was done, without the constraint that made it necessary, reads as arbitrary. One clause on the dominant cost, or on which part is expensive and by how much, earns the rest.
- **The step between two results.** Two findings stated in sequence imply a relation the reader may not see. Name it: contrast, agreement, or the condition under which one explains the other.
- **The condition that scopes a number.** A ratio without its reference set, a prediction without the regime it was made in, a comparison without the accuracy at which it holds.
- **What a reader needs to interpret a quantity.** The definition, the normalization, or the direction of preference, stated once, before it is used.

The test for both directions is the same: after the edit, can a reader who was not in the analysis follow the argument without supplying a premise the text drops? If they must supply one, write it. If they must not, cut.

### The under-explained comparison

The mirror of too much text: a results paragraph that reports each value and never says what the comparison shows.

```
before:  "A is 12.1, B is 11.8, C is 11.9, D is 8.2, E is 12.0."
after:   "A, B, C and E fall between 11.8 and 12.1; D is 3.6 lower, at 8.2."
```

The rewrite groups what agrees into one range, then names the exception by how far it departs. It is shorter and it makes a claim. The rule: report the pattern, the representative value and the exception, not the list.

The range must be the one these numbers support. A figure may also show that the five series reproduce one curve shape, and that sentence belongs in the paper — but it is a claim about the curves, not about five scalars, and no compression of the list recovers it. Compress what the numbers say; report a shape only where the figure is cited for it.

A related move in the same direction: replace a vague comparison with its two components. `The error is higher` becomes `the first error measure is 5.2% higher and the second is nearly unchanged` — two numbers where the reader needs them, and the asymmetry is the actual finding.

## Word level

| Tic                                     | Replacement                                                                    |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `performs an evaluation of`             | `evaluates`                                                                    |
| `is capable of producing`               | `produces`                                                                     |
| `in order to`                           | `to`                                                                           |
| `due to the fact that`                  | `because`                                                                      |
| `a large number of`                     | a number, or the number                                                        |
| `plays a crucial role in`               | what it does                                                                   |
| `not only A but also B`                 | `A and B`                                                                      |
| `may potentially suggest`               | `suggests`                                                                     |
| `significantly`, `crucially`, `notably` | the number that makes it so; in the statistical sense, the test and its result |
| `very`, `quite`, `rather`               | delete                                                                         |
| `respectively` (when order is obvious)  | delete, or split the sentence                                                  |

### Triadic lists

Three items appear because three sounds complete. Check each: if one is weaker, cut it. Two true items are stronger than three, one of which is filler. Same for three adjectives and three examples.

### Empty parallelism

> The method is simple, efficient and interpretable.

Three claims in one sentence, none supported. Either support one, or state the one the evidence shows.

### Hedge stacking

> It seems that the model may possibly tend to overestimate.

One hedge is a claim about uncertainty; three is a claim that the author has not looked. `The model overestimates by about 6 percent on this subset` is both more modest and more informative.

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

### Component inventory

One sentence per component, each with its own small consequence, and no sentence that says what the components together achieve. See the constraint form in the main file: the paragraph needs a count, a condition per component with what it buys, and one combined consequence.

### The over-long paragraph

More than six sentences usually means two points. Split at the point where the reader would want a heading.

### The paragraph with no topic sentence

If the first sentence could be deleted without changing the paragraph, it was not the topic sentence. The paragraph either has none, or a later sentence is the real opening and the paragraph should start there.

## A test

Cover the middle. If it still reads as one argument, the middle was evidence. Then read the first sentence against the last two: if it can be deleted with no loss, it was still a topic sentence the paragraph does not need — which means the paragraph has a second, later claim that should have opened it. A paragraph whose opener is dispensable and whose body still holds is a paragraph with two points in the wrong order, not a paragraph without a topic sentence.
