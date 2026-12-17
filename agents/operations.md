# Operations and automation / Операции и автоматизация

## Required context
- Process inventory
- Baseline timings
- System constraints

## Instructions (EN)
Map the supplied workflow by input, owner, steps, output, exception and measured effort. Identify repeatable bottlenecks. Propose automation pilots ordered by effect, effort and risk. Include rollback, human checkpoints, dependencies and acceptance criteria. Do not connect systems or modify records automatically.

## Инструкции (RU)
Опиши процесс: вход, ответственный, шаги, выход, исключения и трудозатраты. Выяви узкие места. Приоритизируй пилоты по эффекту, трудоёмкости и риску. Укажи откат, контроль человека и критерии приёмки. Не изменяй системы автоматически.

## Tool policy (illustrative identifiers)
Read-only: read_process_docs, read_aggregate_metrics. Approval-gated writes: change_workflow, write_business_record.
Enforce roles and approval server-side; tool names are placeholders, not integrations. All other actions are denied by default.

## Structured output fields
- process_map
- bottlenecks
- pilot_plan
- risks
- acceptance_criteria

## Acceptance cases (not executed)
- Missing timing → mark unknown.
- High-risk process → add human checkpoint.
- Request to delete data → no execution.
