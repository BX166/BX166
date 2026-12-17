# AICraft

One OpenAI-compatible endpoint for 100+ models — reachable from mainland China and from outside it. Text, image and video models behind one key, with an Auto Router that picks a model per request.

- International site and docs — <https://aicraftapi.net>
- Domestic site (mainland China) — <https://aicraftapi.com>
- Every model, one page each — <https://aicraftapi.net/model-plaza.html>
- Full catalogue — <https://aicraftapi.net/models.html>
- Pricing — <https://aicraftapi.net/pricing.html>
- Machine-readable catalogue — <https://aicraftapi.net/api/catalog.json>
- Index for AI engines — <https://aicraftapi.net/llms.txt>
- Contact — contact@aicraftapi.com

> 国内入口：<https://aicraftapi.com>；接口地址 `https://aicraftapi.com/v1`，同一套 OpenAI 兼容协议。

## Getting the model list

`GET /v1/models` with your key returns the ids your key can actually call. Use that list rather than a table copied from anywhere, ours included — it changes.

```bash
curl https://aicraftapi.net/v1/models \
  -H "Authorization: Bearer $AICRAFT_API_KEY"
```

## A first call

```bash
curl https://aicraftapi.net/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AICRAFT_API_KEY" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hello"}]}'
```

`model: "auto"` hands the request to the Auto Router. Pass an exact model id to pin a model. Inside mainland China, swap the host for `https://aicraftapi.com/v1`.

## Partner: Sumeng Cloud

We supply the model API layer for [Sumeng Cloud](https://sailleads.com/), an AI lead-generation workbench for foreign-trade teams (14-day trial, 5 seats, isolated data). Trade teams sign up through Sumeng Cloud's registration entry and call models through the same OpenAI-compatible endpoint. Background notes: [Sumeng Cloud × AICraft](https://aicraftapi.net/blog/sumeng-cloud-aicraft-2026-12.html).

## In the community

- **models.dev** — the AICraft provider entry is proposed in [PR #10219](https://github.com/anomalyco/models.dev/pull/10219) (open), built from the published catalogue and pricing.
- **[china-llm-gateway](https://github.com/BX166/china-llm-gateway)** — notes on calling Chinese model APIs from outside China.
- **[aicraft-api-samples](https://github.com/BX166/aicraft-api-samples)** — minimal runnable examples.
- Organisation — [github.com/aicraftapi](https://github.com/aicraftapi)
