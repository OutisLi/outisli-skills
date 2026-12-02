# Sentence Craft

Before/after pairs for the sentence rules in the main file. Each entry is a pattern; the content of the examples is incidental.

## 1. Split a clause chain

A semicolon, a mid-sentence colon or a dash joining two independent clauses is usually two claims sharing one sentence. The second is under-served.

**Before**

```
The restriction, and not the approximation itself, is where precision is lost; relaxing the restriction recovers it.
```

**After**

```
The restriction, and not the approximation itself, is where precision is lost.
Relaxing the restriction recovers it.
```

Keep three forms, which are not chains:

- **List separators**: `ranks 1, 2, 3; widths 64, 96, 192`.
- **Formula introductions**: `the following conditions fix the interpolant:`.
- **Parenthetical glosses**: `these two properties, the first structural and the second numerical, are ...`.

## 2. Say what a quantity is before how it is computed

**Before**

```
The reported figure is obtained by taking the measured value, dividing by the reference width and rounding to three significant digits.
```

**After**

```
The reported figure is the measured value divided by the reference width, rounded to three significant digits.
```

The first version makes the reader hold an unlabeled procedure. The second names the object, then modifies it.

## 3. Split a chain that hides a second claim

**Before**

```
...so that 62% of the cases survive, compared with 28% (Fig. 7c); a smaller surviving fraction for the first method than for the second was also reported for a single case.
```

**After**

```
...so that 62% of the cases survive, compared with 28% (Fig. 7c).
A smaller surviving fraction for the first method than for the second was also reported for a single case.
```

The second half was an independent comparison with its own citation. Behind a semicolon it reads as a qualification of the first number and gets skipped.

## 4. Replace a stock phrase with the specific relation

**Before** (four uses of `in line with` in one supplementary section)

```
...underestimates the deficit by 1.4--2.9 units, in line with the softening of the reference relation reported for similar systems.
```

**After**

```
...underestimates the deficit by 1.4--2.9 units, as expected from the softening of the reference relation reported for similar systems.
```

Stock phrases are a sign that the relation between two facts was not identified. `in line with`, `consistent with`, `serves as`, `notably`, `importantly` and `additionally` each replace a relation the reader needs. Name it: `as expected from`, `because`, `unlike`, `whereas`.

## 5. Delete the pseudo-inference

**Before**

```
The method is fast. The method is also accurate. Taken together, the method is fast and accurate.
```

**After**

```
The method is fast and accurate.
```

`Therefore` earns its place only when the conclusion needs both premises and is stated in neither.

## 6. Do not personify a method

| Personified                                       | Direct                                                               |
| ------------------------------------------------- | -------------------------------------------------------------------- |
| `The test probes the model far from equilibrium.` | `We then tested the model far from equilibrium.`                     |
| `The process takes the system from A to B.`       | `The process advanced the system from A to B, reaching B after ....` |
| `The metric rewards conservative tuning.`         | `Conservative tuning scored higher on the metric.`                   |
| `The mechanism prefers narrow channels.`          | `Narrow channels gave lower error.`                                  |

A method does not test, prefer, take or reward. Name the actor and the action. Where the venue requires impersonal Methods, use the passive (`The model was tested far from equilibrium`) rather than `we`.

## 7. Front-load the subject

A sentence opening with a long qualification makes the reader hold the qualification before knowing what it qualifies.

| Qualification first                                                                               | Subject first                                                                                     |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `Although the method was designed for a different regime, it also performs well here.`            | `The method also performs well here, although it was designed for a different regime.`            |
| `Because the measurement isolates only the first stage, the conclusion is limited to that stage.` | `The conclusion is limited to the first stage, because the measurement isolates only that stage.` |
| `In the limit where the width is large and the depth is small, the cost is dominated by memory.`  | `The cost is dominated by memory when the width is large and the depth is small.`                 |

## 8. Keep a qualification next to what it qualifies

A condition stated at the end of a sentence attaches to the whole sentence, even when it was meant for one part of it. Put it beside that part; when a list of parallel items is meant to share a condition, repeat the connective so the reader knows where the condition starts and stops.

**Before**

```
We demonstrate the approach through a reconstruction experiment and held-out
predictions that agree with the reference within the stated tolerance without
per-case adjustment.
```

**After**

```
We demonstrate the approach through a reconstruction experiment and through
held-out predictions that, without per-case adjustment, agree with the reference
within the stated tolerance.
```

Three moves: the condition sits before the verb it limits, `through` is repeated to pair the two kinds of evidence, and the reader can now tell that the exemption from per-case adjustment scopes the predictions and not the whole sentence. The move is general — a caveat, a regime, a protocol, or an "in the absence of X" belongs beside the item it restricts, not in the tail of the sentence.

## 9. One term per concept

- Pick the term the field would use. A coined term is a cost; use one only when the paper introduces the concept.
- Never use two terms for one thing, even where each is locally natural. A full name and its acronym, or two near-synonyms for one component, become one term, propagated to every caption, header and supplement.
- A term that names a mechanism must match the mechanism. If the expanded form describes a construction the paper no longer uses, change the expansion or the term; do not keep the old word for continuity.
- Symbols carry one meaning per scope. When a symbol changes role, rename it and find every equation, caption and note that used the old form.
- Grep the term before declaring a rename done.

## 10. Mechanical consistency

- One spelling convention throughout, set by the venue.
- Consistent capitalization in headings and table headers.
- Consistent unit notation and spacing across text, captions and supplement.
- A number appearing in three places appears with the same precision and the same rounding.
- Past tense for what was done, present for what holds, present for what the figures show. A paragraph that switches tense mid-argument reads as two drafts.
