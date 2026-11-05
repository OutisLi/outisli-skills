# Research Workspace

## Purpose and Task Entry Point

- Workspace purpose: [Overall research area or study.]
- Current objective, scope, and acceptance criteria: `PROMPT.md`, Section 2.
- Protected resources: [Preservation rules that apply throughout the workspace.]

## Workspace Map

- Maintained code and configurations: [Actual paths.]
- Data, model artifacts, and simulator inputs: [Actual local or external paths.]
- Generated run outputs: [Ignored run directory.]
- Selected report figures: [PDF figure directory.]
- User prompts and current requirements: `PROMPT.md`.
- Project memory: `memory.md`.
- Research record: [Primary English agent-record path.]
- Reader-facing report: [Report directory and entry point.]

## Execution Environment

- Interpreter and required tools: [Verified executables or environments.]
- Authorized resources: [Host, scheduler or devices, concurrency, memory, and other limits.]
- Task-specific allocations, budget, and stopping conditions: `PROMPT.md`, Section 2.
- Reproduction and validation commands: [Commands relevant to this study.]

## Working Conventions

Read this file, the current requirements in `PROMPT.md`, `memory.md`, and the research record's current-state summary when starting or resuming work. Capture unrecorded user messages and reconcile the requirements before acting. Verify live job state before continuing an interrupted operation.

Keep original user messages and their current requirements summary in `PROMPT.md`, reusable operating conventions and entry points in this file, durable knowledge in `memory.md`, and current status and dated experiment history in the research record. Give each derived requirement or fact one primary home and link to its source. Preserve original prompts in their original language; maintain summaries and other guidance in English. Keep these records eligible for Git and free of secrets.

Keep maintained source, authored configurations, report sources, and selected report figures separate from generated outputs. Route generated CSV/JSON results, manifests, logs, checkpoints, and caches to ignored locations. Preserve original data and evidence required to reproduce current conclusions.

Use `bak/` for useful superseded material and `trash/` for disposable material retained temporarily. Check exact targets, dependencies, and active jobs before cleanup. Keep both directories outside routine searches and Git.

Use `working-report` for the formal report, including its independent review. Keep scientific findings and limitations in the report; keep operational history in the research record. Prefer PDF figures in the report.
