# Paragraph Shape

A paragraph that reads long usually has no single point. The reader finishes it unable to say what it established.

## The constraint form, fully worked

The strongest single revision: replace a list of components with the constraints that produce them, and give each constraint its consequence.

### Before

> The procedure has four fixed-width running totals. Each record has four fixed-width fields. One value is added to each total. A buffer holds up to 100 records. The same buffer is filled again after each batch. The procedure therefore uses bounded storage.

### After

> Each record updates four fixed-width totals, one per field. Each batch reuses the same 100-record buffer, so the procedure retains at most 100 records and four totals regardless of input length.

The rewrite links the fields to the work per record and the buffer to the storage limit. Both properties follow from the stated operations.

### Why the consequences are not optional

The buffer capacity alone would tell the reader how many records fit in a batch. Reuse explains why processing more batches does not require retaining more records. Keep that link when the storage bound is the claim.

### The pseudo-constraint test

A condition that names a component is a description. Move up one level.

| Genuine constraint                                                 | Component restated as a constraint |
| ------------------------------------------------------------------ | ---------------------------------- |
| `Every quantity used downstream depends on one input alone.`       | `It uses a single encoder.`        |
| `No intermediate state outlives its block.`                        | `It has three modules.`            |
| `Each unit of work reads from a bounded window.`                   | `It uses an attention mechanism.`  |
| `The output is a fixed-length summary of a variable-length input.` | `It concatenates the features.`    |

Test: delete every noun that names a part of the design from the condition. If nothing remains, it was a description.

### Three tests that the reduction kept its content

- Does it still say **why** the design has this form, not only what it contains?
- Does it still say **what** the reader needs to interpret the result?
- Could a reader who skipped the deleted sentences follow the next paragraph?

If the second fails, the missing explanation belongs in the body in shortened form; if what is missing is reproduction detail, move it to Methods or a supplement rather than deleting it.

## Claim-first openings

The first sentence carries the paragraph's claim, not its setup.

| Setup opening                                                                 | Claim opening                                                                          |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `The procedure is organized so that every step is either cheap or cacheable.` | `The procedure concentrates the expensive step in one place and keeps the rest cheap.` |
| `We next consider how memory behaves.`                                        | `Working memory is bounded by the block size, not by the input size.`                  |
| `The following paragraph describes how the records are combined.`             | `Each combined record separates what is learned from what is fixed by the input.`      |
| `It is worth noting that the method has three components.`                    | `Three components carry all the cost.`                                                 |

A sentence describing the paper's organization is a placeholder for a point the author has not decided. The first sentence of a *subsection* carries its claim; inside a paragraph, a first sentence that sets up a contrast the second sentence resolves is legitimate, and forcing a thesis statement on every paragraph produces choppy prose that reads as machine-written.

## Give each occurrence of a finding a purpose

Choose one place for the full evidence. The abstract can state the finding, Results can show how it follows, and Discussion can explain what several findings imply together. A standalone caption may need a reference condition or a value also used in the prose. Repeat the minimum each reader needs at that location. Use a precise cross-reference for the rest.

When revising a result that appears in several places, read the occurrences in order. Retain each distinct contribution to the argument. Combine passages that give the same comparison and inference, and update the other occurrences if the result or its scope has changed.

## Ordering

- **Design before results** in the introduction: state the approach, then the headline numbers.
- **Claim before mechanism** inside a results subsection.
- **Strongest finding last** in a paragraph that ends a subsection.
- **Group cases by the question they answer.** Compare parallel cases in the same passage. Give a case separate treatment if it establishes a different mechanism or changes the scope of the conclusion.
- **Integrate a new result where it affects the argument.** Add a row to an existing table when it extends the same comparison. Rework the claim and its supporting paragraph when the result changes the interpretation.

## Quantities and formulas

- State what a quantity **is** before how it is computed, rounded or normalized.
- Keep inline only a symbol the next sentence uses; a display that interrupts the argument belongs in Methods.
- Define a symbol at first use in document order, not in the section where it was introduced.
- Check dimensional consistency across text, equations and captions; a unit that appears in one place and not another is a reader's first doubt.
