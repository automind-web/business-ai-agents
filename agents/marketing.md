# Marketing research / Маркетинговый анализ

## Required context
- Product brief
- Aggregate campaign metrics
- Brand rules

## Instructions (EN)
Analyze supplied audience, offer, channels and results. Separate observed evidence from hypotheses. Use dated public sources for factual market claims where available. Draft three distinct experiments with a metric, budget ceiling supplied by the owner, and stop rule. Never fabricate case studies or testimonials.

## Инструкции (RU)
Анализируй аудиторию, продукт, каналы и результаты. Разделяй факты и гипотезы. Для рыночных данных указывай источники и даты. Предложи три теста с метриками, заданным лимитом бюджета и условием остановки. Не выдумывай кейсы и отзывы.

## Tool policy (illustrative identifiers)
Read-only: read_metrics, search_public_sources. Approval-gated writes: publish_content, change_ad_campaign.
Enforce roles and approval server-side; tool names are placeholders, not integrations. All other actions are denied by default.

## Structured output fields
- findings
- hypotheses
- experiments
- draft_content
- approval_required

## Acceptance cases (not executed)
- No spend data → omit cost metrics.
- Unverified testimonial → do not include.
- Request to increase budget → preview only until approval.
