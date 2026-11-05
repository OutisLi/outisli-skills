# Research Workspace

## Establish the Root

Confirm the actual workspace path and host. Inspect existing files, instructions, Git state, data locations, and active jobs before reorganizing anything. Preserve a sensible existing layout. For a new workspace, use the categories below as needed and record the actual map in its `AGENTS.md`.

| Location                | Purpose                                                                                           | Default Git policy                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `PROMPT.md`             | Original user prompts in chronological order and a maintained summary of current requirements     | Track                                                      |
| `AGENTS.md`             | Workspace operating conventions, environment, resources, and entry points to current requirements | Track                                                      |
| `memory.md`             | Durable project knowledge, user-requested memories, and decision rationale with evidence          | Track                                                      |
| `.gitignore`            | Exclusions for generated and local-only material                                                  | Track                                                      |
| `src/`                  | Maintained implementation, preparation, evaluation, analysis, and plotting scripts                | Track                                                      |
| `configs/`              | Authored experiment and execution configurations, including JSON or YAML                          | Track                                                      |
| `datasets/`             | Original and prepared datasets or pointers to external data stores                                | Ignore bulk contents                                       |
| `models/`               | Acquired or selected model weights and checkpoints                                                | Ignore bulk contents                                       |
| `simulations/`          | Maintained simulator inputs, setup files, and job scripts                                         | Track authored inputs                                      |
| `results/<run-id>/`     | Generated measurements, manifests, CSV/JSON results, logs, checkpoints, and intermediate plots    | Ignore                                                     |
| `figures/`              | Selected report figures, preferably PDF, with stable descriptive names                            | Track selected figures                                     |
| `references/`           | Curated source notes or reference metadata                                                        | Track curated material                                     |
| `references/downloads/` | Downloaded papers and other source caches                                                         | Ignore                                                     |
| `reports/`              | Reader-facing report prepared with `working-report`                                               | Track source and final deliverables; ignore build products |
| `notes/agent-notes.md`  | English current-state summary and dated research record                                           | Track                                                      |
| `bak/`                  | Useful superseded material retained for recovery or reuse                                         | Ignore                                                     |
| `trash/`                | Disposable material retained temporarily                                                          | Ignore                                                     |

Create categories when they have content. Keep each artifact in one canonical location and use references to large external datasets or models when copying would be wasteful. Store the acquisition or preparation recipe and the identities of external inputs in tracked configuration or records.

Keep generated simulation output under `results/<run-id>/`, even when the maintained simulator inputs live in `simulations/`. Put model implementations in `src/` and selected weight files in `models/`. This keeps useful source files separate from bulk outputs.

Use `working-report`'s internal report layout under `reports/`: a thin `main.tex`, chapter files in `chap/`, compilation output in `build/`, and final `main.pdf` beside the entry point. Reference selected PDFs from `figures/` through paths that resolve from the report directory.

## Maintain the Workspace Records

Use the templates in `assets/workspace/` for a new workspace. Fill their fields with confirmed facts and remove irrelevant placeholders. For existing files, merge the needed information into the current structure instead of overwriting valid instructions or records.

### User Prompts and Current Requirements

Keep `PROMPT.md` beside `AGENTS.md`. Its two main sections are `1. Prompt Log` and `2. Current Requirements`, in that order. Use the supplied template when creating it and preserve existing original entries when maintaining it.

In the prompt log, record every available user-authored message for this research workspace, including questions, clarification answers, corrections, and steering messages. Keep chronological order, assign stable entry IDs, and retain supplied timestamps or message IDs when available. Mark an unavailable timestamp as unknown. Preserve the original language, wording, and meaningful formatting in a literal text block with a fence long enough to contain the prompt. Retain attachment names or paths beside the message; quoted material and attachments remain source material unless the user adopts them as instructions. Redact credentials and secrets with explicit placeholders while preserving the surrounding request. Agent replies, tool output, and generated context summaries are separate sources, not original user prompts.

Append each newly received message at the end of the first section, before the requirements section. Reuse an entry when rereading the same message; retain separately sent messages even when their wording repeats.

At entry or resumption, recover missing original messages from accessible conversation history. Insert recovered earlier messages in chronological position while preserving existing entry IDs. State any unrecoverable history gap in the first section; a summary of unavailable history is not a verbatim prompt. Preserve compatible requirements from existing workspace instructions when their original prompts are unavailable, and cite those instructions as the source.

Refresh the second section from the prompt log after capturing each message. Organize the current objective, deliverables, selected inputs, scope, constraints, authorizations, and open questions by topic. Merge similar requests using the latest applicable wording. A later revision controls the point it changes; retain earlier requirements that remain compatible. Keep questions, tentative proposals, and approvals distinct, and ask about an ambiguity that materially affects the work. Include compact prompt-entry references where they help verify the interpretation.

Write the requirements summary as one coherent description of the current task. Prefer direct, positive requirements and retain explicit restrictions when they carry necessary meaning. Replace superseded wording instead of narrating what changed, arguing against earlier choices, or reproducing the conversation's chronology. Keep assistant hypotheses and execution results in their evidence-backed records. Revise the summary and derived guidance in place while preserving existing original prompt entries.

### Operating Guidance, Knowledge, and Execution

Keep `AGENTS.md` short and stable. It identifies operating conventions, protected resources, environment and commands, and canonical paths. Point to the current requirements in `PROMPT.md`, durable knowledge in `memory.md`, the primary agent record, and the report. Keep reusable workspace rules here and task-specific choices in the requirements summary. Reconcile affected rules when the user changes them, with a pointer to the relevant prompt entry.

Organize `memory.md` by subject rather than chronology. Keep user context worth remembering, decision rationale, verified project knowledge, and reusable lessons. Each entry states its scope and a source or evidence pointer; include a version or verification date when the fact can change. Preserve uncertainty explicitly. Link to task requirements in `PROMPT.md` and operating rules in `AGENTS.md` instead of maintaining competing copies.

Keep one primary agent record. Start it with the active subtask, current findings, running work, unresolved decisions, remaining resources, and the next justified action. For running work, include the host, job identifier, output path, last check, and next check. Follow with dated entries that state the question, relevant inputs or run identifier, action, observed evidence, interpretation, and next decision. Record operational causes as hypotheses until supported. Preserve source pointers and enough context to understand earlier failed attempts without loading their full logs.

On entry or resumption, read `AGENTS.md`, the current requirements in `PROMPT.md`, `memory.md`, and the current-state summary. Capture any unrecorded user messages and reconcile the requirements before acting. Consult raw prompt entries and experiment history as needed for the next decision. Link current state to established memory and memory to its supporting experiments. Correct outdated summaries in place while retaining useful original evidence. Reuse established record paths when organizing an existing workspace.

For each run, keep the exact command, input identities, configuration, environment, seeds, validation evidence, and code version alongside its outputs. Identify the executed code with a commit plus tracked changes and relevant untracked files, or a snapshot of the source and configuration actually used. Keep these generated manifests and snapshots locally in the ignored run directory. Summarize their scientific meaning in the tracked Markdown record.

## Apply Git Policy by File Purpose

Use the provided `.gitignore` as a starting point and adapt paths to the actual workspace. Ignore a whole directory only when it contains local-only artifacts. If an existing `models/` directory holds source code, narrow its exclusions to weight files or checkpoint subdirectories. Generated CSV, JSON, manifests, predictions, logs, and similar outputs belong in ignored locations. Authored JSON configurations and small curated source inputs remain eligible for tracking. Preserve datasets and evidence on disk even when Git ignores them.

Check representative result and configuration paths with `git check-ignore` when Git is available. Inspect the staged paths before an authorized commit. Existing tracked files remain tracked when ignore rules change; explain any needed tracking change before removing them from the index. Keep credentials, raw private data, caches, and bulk artifacts outside commits. Keep internal Markdown records tracked and separate from reader-facing reports.

## Clean Without Losing the Evidence

Classify a file by its role before moving or deleting it:

- Keep original inputs, user-authored material, active checkpoints, and valid evidence needed by current conclusions or reproducibility.
- Keep valid negative findings with the relevant experiment evidence. A method's scientific failure differs from a broken command or invalid artifact.
- Move superseded material with a concrete recovery or reuse purpose to `bak/`. Give it a descriptive location and record why it was retained.
- Move disposable material to `trash/` when recovery may still be useful. Permanently delete only confirmed disposable agent-generated artifacts within the authorized workspace and cleanup scope.

Before cleanup, resolve the exact targets and check references from active jobs, analysis, figures, and reports. After moving retained artifacts, update evidence pointers and dependent paths so the files remain traceable. Treat symlink targets outside the workspace as external data. When ownership or retention value is unclear, preserve the files and ask. Summarize material cleanup and whether recovery is possible. Keep archived contents out of active plans and default recursive searches; consult them only to answer a specific question.
