# AUTOMIND — Business AI Agents

Configurable AI-agent blueprints for small and medium businesses. / Шаблоны AI-агентов для малого и среднего бизнеса.

Website / Сайт: https://automind.kz/

## Agent catalog

| Agent | Business task | Human approval |
|---|---|---|
| [Sales](agents/sales.md) | Qualify inbound leads and draft replies | Messages, CRM writes |
| [Marketing](agents/marketing.md) | Research audiences and draft content | Publishing, ad changes |
| [Operations](agents/operations.md) | Audit processes and prepare automation plans | System changes |
| [Finance](agents/finance.md) | Analyze aggregate business metrics | Payments and accounting changes prohibited |
| [Knowledge](agents/knowledge.md) | Answer employee questions using approved documents | Access changes prohibited |
| [Orchestrator](agents/orchestrator.md) | Route requests to specialist agents | Any external write |

## Quick start / Быстрый старт

1. Choose an agent and copy its instructions into your AI assistant.
2. Fill in company context, approved sources, tool permissions and escalation contacts.
3. Start with read-only tools and synthetic test data.
4. Run the acceptance cases in the agent file before use.
5. Enable external actions only with server-side authorization, explicit approval and audit logging.

These are platform-neutral specifications, not deployed agents or tested integrations. They can be adapted to ChatGPT, Claude or n8n. No credentials, client records or proprietary workflows are included. Do not treat a prompt as an access-control mechanism.

See [shared configuration](config/agent-config.example.json) and [evaluation checklist](evaluation/checklist.md).

RU: выберите агента, заполните контекст компании, ограничьте доступ к инструментам, проверьте тестовые сценарии. Внешние действия разрешайте только после проверки полномочий и согласования. Шаблоны требуют адаптации и проверки перед внедрением.
