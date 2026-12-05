# Claim Audit

A claim enters the prose only if a reader can check it. This file gives the ledger, the recomputation pass, the precision rules and the novelty-claim procedure. Use it for a claims pass on a section or a manuscript, not for a single sentence.

## The ledger

One row per sentence that carries a number, a comparison, a novelty statement or a causal link.

```
location | claim as written | number or relation | checkable at | verdict
```

`verdict` takes one of five values:

- `holds` — the source supports the statement at the stated precision and scope.
- `recompute` — the value is derived; recompute it from the source entries.
- `restate` — the claim is wider or narrower than the evidence.
- `move` — the ratio is not the claim; the sentence is about something else, so the derived number goes to a caption or leaves the prose.
- `flag` — the underlying data is not available; leave a marker.

## Test 1. Re-derivable

Every number in prose can be reproduced from the cited table, figure, source data or a stated derivation, at the precision the prose uses. Whether it is printed verbatim is a separate question: a ratio that no table prints is still a legitimate number when the comparison it names is the claim.

```
prose: "reduces the error by 61.4%"
table: 85.5 -> 33.0
check: (85.5 - 33.0) / 85.5 = 61.4%          recompute
```

```
prose: "at 3.27 times the baseline speed"
table: 16.4 vs 8.6
check: 16.4 / 8.6 = 1.9                       not 3.27; a stale ratio
```

A derived ratio earns its place when it is the claim, provided three things are named: what it is a ratio of, against what reference, and under what condition. `Matching or improving accuracy at roughly 50--1,400 times the throughput of several reference models` states the comparison; `a thousandfold advantage` does not, and is the form to replace.

Stale ratios are the most common late-draft defect. A ratio survives a change in sample size, baseline or dataset because nothing recomputes it. A range computed across several references goes stale whenever the reference set changes, so recompute both ends.

When the prose number cannot be reproduced, decide which is wrong, the prose or the table, before changing anything.

## Test 2. Precision-matched

A value computed from rounded entries is not accurate to the digits it is printed with.

- **`about` or `approximately`** when the value comes from rounded entries. `about 50 to 1,400 times` is honest; `50.3 to 1,412 times` from entries rounded to three significant figures is not.
- **Keep no more significant figures than the inputs support.** A ratio of entries carrying three significant figures keeps three (`61.4%` from `85.5` and `33.0`); entries carrying two keep two.
- **A derived ratio names its two terms and the conditions of comparison.** Keep a consequential exception or coverage difference beside the ratio. Place a long breakdown in the supporting table.
- **A range needs both ends anchored.** `1.8 and 2.5 times` names the two cases: `for the two settings, respectively`. A range across several references names the set and, if any reference is an outlier, says so.

## Test 3. Named as defined

Use the definition the table or figure uses.

| Measured                     | Wrong name    | Right name                                     |
| ---------------------------- | ------------- | ---------------------------------------------- |
| the plateau of a sweep       | peak value    | saturated value                                |
| the largest mean across runs | maximum value | saturated value (largest mean over three runs) |
| the best single run          | mean          | peak or best, with the run count               |

One quantity under two names is one inconsistency, and every comparison built on it inherits the ambiguity. Grep the name before renaming: it will appear in the abstract, several sections, two captions and a table note.

## Test 4. Scoped

Ask what would have to be true for the claim to be false, then check whether the paper shows that condition.

- **Superlatives** (`fastest`, `largest`, `first`, `only`) need a named class, a measured range and a check. `The fastest method tested` is checkable; `the fastest method` is a claim about the literature.
- **Universal quantifiers** (`every`, `all`, `none`) need a stated comparison set.
- **Conditions belong in the claim.** A result obtained on one instrument, one population, one precision or one dataset names that condition where it could otherwise be read as general.
- **A causal claim names the cause it has evidence for, and no more.** If the design shows the effect needs two conditions, name both; if it shows only that one cause is necessary, say the effect requires it, not that it produces it. Claiming a sufficient cause from a design that removes only one is the most common overclaim in a methods paper.

## Test 5. Direction of strength

Errors run both ways.

| Understating                | The evidence supports                                                        |
| --------------------------- | ---------------------------------------------------------------------------- |
| `at least as accurate as X` | `more accurate than X` (better on most measures)                             |
| `comparable to X`           | the numeric relation, plus the one measure where X is better                 |
| `consistent with X`         | the numeric relation and its interval; equivalence only under the test below |

| Overstating        | The evidence supports                                                        |
| ------------------ | ---------------------------------------------------------------------------- |
| `matches X`        | `reaches the accuracy of X on measure A`, with the other measure still worse |
| `equivalent`       | `the same ordering`, when only the ordering was reproduced                   |
| `generalizes to Y` | `holds on Y under the same protocol`                                         |

**Equivalence needs a bound, not an overlap.** Two marginal intervals that overlap do not show that two methods agree, and they do not even settle whether the difference is nonzero. Take two independent estimates, that of method A at `0` and that of method B at `3`, each with standard error `1`: their own 95% intervals overlap, yet the 95% interval on `B - A` is `[0.23, 5.77]` and excludes zero. Read the interval on the difference, not the two intervals side by side. To claim equivalence, state a tolerance in advance and show that the interval on the difference lies inside it; `agrees with X to within the 5% tolerance of the comparison` is a claim, `the two intervals overlap, so the methods are equivalent` is not. When no tolerance is defined, write the difference and its interval and let the reader judge.

## Unequal comparisons

A comparison across different coverage, precision or conditions needs the difference stated in one clause, or removed from the win/loss sentence.

```
prose:  "more accurate than X for five of six measures"
note:   the sixth has different coverage (14 cases against 8)
fix:    "more accurate than X on four of the five comparable measures."
        # Identify the exception in the main text if it changes the aggregate claim.
        # Give the detailed coverage and matched values with the table.
```

Report the primary comparison used to answer the question, including relevant uncertainty and differences in coverage. Group secondary estimates in a table or supplement when they give the same interpretation. If an alternative analysis reverses or materially weakens the conclusion, state that finding next to the primary result and cite the complete analysis.

## Novelty claims

A novelty claim is a literature claim and needs a search.

1. Search the specific claim, not the field. `largest X of class Y` finds the record; `X` finds the field.
1. Compare against what the search found, and let the comparison decide the form. If a larger record exists in the same scope, the paper does not hold the record: state the result against that value, with its condition. If an earlier work established the same class of result, say which step this work advances. Only when the searched comparison supports it does the paper claim `the largest X of class Y`, naming the previous record in the same sentence.
1. If no record is found, the claim is `to our knowledge` plus the class, never a bare superlative.
1. A record is specific to its conditions. State them: the input distribution, the operating range, the precision, the platform. A record without conditions is a claim about a setting that may not exist.

## Citations in a claims pass

Two rules that catch most citation defects:

- **The citation sits at the claim it supports**, not at the end of a paragraph covering three claims.
- **The number taken from another source carries that source's conditions.** A value quoted from a paper with a different protocol is not comparable to this paper's value, and the comparison sentence must say so or restate the value under the same protocol.

## What to do with an unverifiable claim

Three options, in order of preference:

1. **Verify** against the source data, the code or the cited paper.
1. **Weaken** to what the available evidence supports.
1. **Flag** with an open marker and report it.

A sentence that reads well and cannot be checked is worse than a marked gap: it survives review and fails after publication.
