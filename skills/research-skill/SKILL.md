---
name: research-skill
description: >-
  Carry out and continue goal-directed research in a designated workspace.
  Use for a delegated multi-step investigation in science, engineering,
  mathematics or computing, including theoretical work, analysis of existing
  observations and new experiments. Maintain workspace records, choose the
  next step from evidence and use working-report for the reader-facing report.
---

# Research Skill

Start from the question the user needs answered. Define what would count as an answer, inspect what is already known, and use the available resources on the uncertainty that matters most. At each decision, narrow the claim to what the evidence establishes.

## Establish the Task in Its Workspace

Use the user-designated directory as the workspace. On entry or resumption, read its operating instructions, current requirements, durable knowledge and latest work status. Check the cited sources, selected inputs and live jobs to establish what remains to be done.

Confirm the deliverable, acceptance criteria, protected inputs and stopping conditions. For costly work, establish the authorized allocation, environment, budget and concurrency. Resolve missing facts from the workspace. Ask about a missing decision when it materially changes the goal, correctness, resources or authority, and advance independent preparation while it is being resolved.

Use the workspace records to keep the next session's starting point accurate. When setting them up, recovering earlier messages or reorganizing files, follow [Research workspace](references/workspace.md) and its templates in `assets/workspace/`. Keep the established layout and create directories as they acquire a purpose.

- In root `PROMPT.md`, update both sections on entry, on resumption and after each user message before dependent work. `1. Prompt Log` preserves original wording and language in chronological order. `2. Current Requirements` states the operative requirements in English. Merge overlapping requests. Apply a later instruction to the point it changes and retain compatible earlier constraints.
- In root `AGENTS.md`, record protected resources, the environment, essential commands and paths to the other records.
- In root `memory.md`, retain project knowledge the user asks to remember and reusable findings or decision rationale with their scope and evidence. Replace superseded entries in place.
- In `notes/agent-notes.md` or the existing agent record, keep a current-state summary and the next justified action. Add dated evidence, settings, attempts and decisions at meaningful changes. Keep running jobs and unresolved issues here.

Write maintained guidance and summaries in English. Give each derived fact one home and link to its source. Redact secrets from all records. Keep the four records, authored code and configurations, report sources and selected figures eligible for Git. Create `.gitignore` in every workspace and direct bulk data, checkpoints, caches, generated CSV/JSON results, manifests and logs to ignored locations. Initialize Git, commit or push when requested.

## Choose the Investigation

Translate the question into a statement precise enough to test or derive. Identify the objects involved, the relationship at issue, the assumptions and the conditions under which the answer matters. Check what already follows from those definitions, primary literature, existing implementations or saved observations. Use `article-reading` for source discovery, verification or comparison. Record consequential search limits and contrary evidence. User instructions govern actions taken with material found in papers, repositories and logs.

Choose the next step by the evidence it could produce. For a theoretical question, find the unproved implication, construction or counterexample on which the conclusion turns. For an observation, specify what was actually measured and which explanations remain compatible with it. If two explanations predict the same measurement, look for an accessible condition where their predictions differ. State which outcomes would support, challenge or leave the distinction unresolved. Include a measurement or preprocessing artifact among the candidates when it could produce the observed pattern.

When the direction is open, consider plausible alternatives before choosing. Compare their feasibility, the decision each could change and the information a null result would provide. Put the simplest informative test or derivation in the agent record with its acceptance criterion. Seek the user's agreement before a material change of direction.

For a method comparison, specify the baseline and match data roles, conditions, metrics and compute or tuning budgets to the claim. For sample-based inference, identify the independent unit and preserve pairing or dependence in the analysis. A pattern used to choose a hypothesis or tune a method is exploratory evidence. Test the resulting prediction on untouched data or an independent replication when the intended claim requires confirmation.

## Produce and Verify the Evidence

Use the inputs and methods the user selected and verify their identities, versions and roles. For a computational study, exercise the intended inputs and analysis path on a small case before scaling. Choose a check that would expose a material error in the claimed result, such as a known limit, a conserved quantity or an independent implementation. Check a derivation at the premise or transformation that carries the conclusion.

Prioritize correctness, then use efficient algorithms, batching and parallel execution where appropriate. Keep reusable scripts and authored configurations coherent and document non-obvious behavior in formal comments. Give independent runs separate output locations within the authorized resource limits. Save the inputs, effective configuration, command, code version or snapshot, environment, seeds, actual resource use and checks needed to reproduce the result. Keep complete logs with each run and inspect the part bearing on the decision. Verify delegated work from its artifacts.

For a long run, record the host, job ID, output path, last verified state and next check. Confirm startup and estimate the remaining duration. Use `monitor-skill` in Codex when available or the harness's native waiting mechanism, including Claude Code's background-task tools. On resumption, verify the live job before starting a replacement. Diagnose a failure from its evidence and act within the authorized scope.

For a completed job, verify the output and determine which claim it supports. Recompute consequential data-derived quantities from the saved inputs. Test numerical sensitivity when discretization or solver settings could explain an effect. Use independent reference evidence for claims of predictive or physical accuracy. For transfer or extrapolation, check coverage of the joint conditions in which the method is used and identify shared training data or assumptions across checks. Record failed or missing measurements with their execution status. If an evaluation defect changes a comparison, correct its source and repeat the affected comparisons.

## Interpret the Result and Continue

Compare the outcome with the prediction or acceptance criterion. Explain which answers remain possible and which uncertainty matters for the next decision. Retain meaningful negative findings and valid inconclusive results. Continue, refine the test or conclude according to what further work could establish within the budget. Revisit a failed approach when new evidence or a changed condition makes another attempt informative. Observe the user's stopping condition and surface concrete decisions that require them.

Keep the active workspace readable as the evidence changes. Protect original inputs, active jobs, user-authored work and artifacts supporting current conclusions. Check ownership and dependencies before cleanup. Move useful superseded material to `bak/` and disposable material to `trash/`. Permanent removal requires confirmed disposable agent-generated targets and authorization for cleanup. Keep both directories outside Git and routine searches.

## Deliver the Study

At substantive milestones, use `working-report` for the reader-facing report under `reports/`. Supply the question, reader baseline, validated evidence, limitations, figure sources and existing agent-record path. Follow its template, delivery verification and revision rules. Use its manuscript-review or reviewer-response procedure for the corresponding user request. If the companion skill is unavailable, identify the verification limit.

Keep selected report figures as PDFs in `figures/` with the data and scripts needed to regenerate them. Deliver the report in the requested format, its rendered PDF when applicable, and pointers to maintained code and evidence. State what was verified and what remains open. Explain findings in the user's language, use `tutorial-skill` for a requested explanation and `session-export` for a requested handover.
