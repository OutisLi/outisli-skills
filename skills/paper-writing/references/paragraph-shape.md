# Paragraph Shape

A paragraph that reads long usually has no single point. The reader finishes it unable to say what it established.

## The constraint form, fully worked

The strongest single revision: replace a list of components with the constraints that produce them, and give each constraint its consequence.

### Before

Six sentences. A sentence per component, each with its own small consequence. A sentence restating the list as a conclusion. A sentence restating both again with a slogan in parentheses. A closing sentence naming the combined property once more.

The same two properties appear three times, and none of the three statements says why the design takes this form. A specialist cannot check the paragraph; a non-specialist cannot enter it.

### After

Three sentences in the form given in the main file. Rendered on a neutral setting:

> Two constraints shape the procedure. Every step reads only the record it processes and one summary value carried forward, so the cost of a step can be computed from the record alone; and no intermediate result outlives the block of records that produced it, so the workspace the procedure needs is set by the block size rather than by the size of the input. Together they give the property the name announces: cheap per record, and a bounded footprint for the whole run.

Four things changed. The components became conditions. Each condition gained its consequence in the same clause. The three statements of the property collapsed to one. The slogan in parentheses disappeared.

### Why the consequences are not optional

A version with the conditions but no consequences

> Two constraints shape the procedure: every step reads only the record it processes, and no intermediate result outlives its block.

is a shorter list. It states what the design is, not what it buys, and a reader has no way to judge whether either condition matters. The consequence clause is the whole difference between a list and an argument. Keep it.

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

## One home per fact

| Kind of fact                 | Home                                         |
| ---------------------------- | -------------------------------------------- |
| Why the design has this form | the section that describes the design        |
| What was measured            | the results subsection that owns it          |
| How to reproduce it          | methods or a supplement                      |
| Every other mention          | a pointer with a section or figure reference |

A results subsection that opens by restating a protocol spends its first three sentences telling the reader what the previous subsection already said. Open with the comparison and the answer.

## Ordering

- **Design before results** in the introduction: state the approach, then the headline numbers.
- **Claim before mechanism** inside a results subsection.
- **Strongest finding last** in a paragraph that ends a subsection.
- **Parallel cases stay parallel**: same subsection, same paragraph group, one more paragraph for the larger case. A new case never gets its own section.
- **A new result joins an existing home.** A new variant becomes rows of the existing table; the cost of a technique goes to the note on that technique. A table or section created for one new result reads as an appendix.

## Quantities and formulas

- State what a quantity **is** before how it is computed, rounded or normalized.
- Keep inline only a symbol the next sentence uses; a display that interrupts the argument belongs in Methods.
- Define a symbol at first use in document order, not in the section where it was introduced.
- Check dimensional consistency across text, equations and captions; a unit that appears in one place and not another is a reader's first doubt.
