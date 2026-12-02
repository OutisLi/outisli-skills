---
name: article-reading
description: >-
  Help a reader understand, evaluate, and use research papers, especially in
  science, engineering, mathematics, and computing. Use for paper walkthroughs,
  relevance assessments, explanations of methods and results, literature searches,
  citation checks and synthesis across papers. Connect claims to source evidence.
  Accept files, links, identifiers, titles and excerpts.
---

# Article Reading

Help the reader answer a question from the paper itself. Work from the objects and assumptions the authors start with, through the reasoning or measurement they use, to the conclusion that follows.

## Choose the Source and Depth

Use the reader's purpose to decide where to start. A question about an equation calls for that equation and its prerequisites. A relevance assessment calls for the central claim and the conditions it covers. For an open-ended walkthrough, identify the idea that unlocks the paper and explain it at the depth needed for the task. Honor a requested complete walkthrough, paper order or translation.

Before a substantial explanation, use the conversation to establish the reader's relevant knowledge and intended use. Ask briefly about either when it is missing. While awaiting an answer, inspect the paper and offer a short orientation. If the user delegates the choice, start with the central mechanism and the evidence needed to judge it. For a search or bibliography request, start from the stated topic or claim.

Identify the paper and version from a file, link, DOI, preprint identifier, title or excerpt. For discovery, citation verification or a review of the literature, use [Find and verify literature](references/literature-search.md). Read the sections on which the answer depends. If a decisive passage is missing from the supplied material, look for it in the full text, supplement or another version. State which source supports the answer and which point remains unverified. Inspect a rendered equation, figure or table when extraction hides a sign, axis, grouping or other consequential detail.

## Reconstruct the Argument

State the question precisely enough for the reader to recognize what an answer would establish. Identify the objects, quantities or proposition and the conditions held fixed. Follow the paper's decisive step. In a proof, show which assumption licenses the key implication. In an observational result, connect the measured quantity and case selection to the claim. In a method paper, explain the limitation of the relevant baseline, what the construction changes and why that change could matter.

Use the paper's notation. Define each new symbol, its role, and any unit, shape, domain or boundary condition that matters for the step. For an algorithm, trace one representative input through the operation to its output. For a derivation, explain why the transformation is valid and how its result answers the question. Expand the algebra or give short pseudocode when it helps the reader use the idea.

When a prerequisite blocks understanding, connect it to something the reader already knows. Use `tutorial-skill` when available, carrying forward the reader's goal, baseline, chosen pace and the passage under discussion. Explain only the missing relationship, then show what the reader can now interpret in the paper. If the explanation still fails, locate the first unclear step and change the representation. A small worked case or diagram is useful when its assumptions are clear to the reader.

Attribute historical motivation to the authors when they document it. When reconstructing a design rationale, identify it as an inference and explain which feature of the problem makes the choice plausible. Keep source claims, background knowledge and your suggestions distinguishable in ordinary prose.

## Determine What the Evidence Supports

Trace the claim to the proof, measurement or comparison the authors actually present. For a reported improvement, retain the baseline, denominator when relevant, conditions, metric and uncertainty that give the number meaning. For a theoretical guarantee, match its hypotheses and quantifiers to the proposed use. Where the same evidence fits several explanations, identify the observation, comparison or counterexample that would distinguish them.

Make a criticism only when it affects an inference the reader needs. Point to the evidence, explain the consequence for that claim and state what would resolve the concern. Check leakage, dependence, selection effects, numerical convergence or missing controls when they could produce the reported result. Attribute findings as reported until independently reproduced. Describe unreported procedures as unknown, an untested regime as open, and novelty as the authors' claim until the relevant prior work has been checked.

When reading several papers, organize the synthesis around the reader's question. Compare the assumptions, definitions and evidence for each answer. Align datasets, metrics and budgets where results are compared. Identify shared data or models and explain whether an apparent disagreement survives matching the conditions. Preserve each source's identity, including substantive differences between versions. Use a table when the reader needs to compare several cases on the same dimensions.

## Put the Result to Use

Connect the conclusion to what the reader wants to do. For transfer, identify the premise that must hold in the new setting and the smallest check that would test it. For reproduction, recover the procedure, inputs, versions and evaluation conditions from the paper, supplement or linked implementation. Keep proposed defaults distinct from reported settings. For a research opportunity, explain what new question it opens and which evidence and prior-work comparison would establish a contribution. Running experiments or changing project files requires the corresponding user request.

Use the user's language and deliver the explanation in chat by default. In Chinese, pair an unfamiliar technical term with its standard English name when that helps locate it in the paper. Link the paper and cite the relevant equation, figure, table or section beside consequential claims. Give page numbers when useful or requested and state the numbering convention when necessary. Pause at meaningful boundaries for a section-by-section explanation and cover the agreed scope in one reply for one-shot delivery. Close with the usable conclusion, its limits and any source or next action that changes the reader's decision. Create a separate reading artifact when requested.
