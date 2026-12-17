# AutoFlow AI — Intelligent Automation

**Live demo:** https://rummansaqib.github.io/autoflow-ai/  
**Tech:** n8n · Webhooks · REST APIs · OpenAI

Two ready-to-import n8n workflows that use OpenAI to make decisions inside an automation:

1. **Lead qualifier** — a website form posts to a webhook; OpenAI scores the lead and drafts a reply; hot leads alert the sales channel on Slack and every lead gets a personal Gmail reply.
2. **Support email triage** — new emails are categorised (billing / bug / question / feedback), checked for urgency and sentiment, and routed to the right Slack channel.

## Features

- Webhook and Gmail triggers
- OpenAI called through the HTTP Request node with a JSON response format
- Code nodes to parse and merge AI output
- IF routing to Slack and Gmail

## Run it

1. In n8n, go to **Workflows → Import from file** and choose a file from `workflows/`.
2. Add your OpenAI, Slack and Gmail credentials to the nodes.
3. Activate the workflow. For the lead qualifier, POST JSON like `{"name":"…","email":"…","company":"…","budget":"…","message":"…"}` to the webhook URL.

The web demo animates both workflows. Its AI step uses a local scoring model, so it works without an API key.

## Files

- `workflows/lead-qualifier.json`
- `workflows/support-triage.json`
- `index.html` — interactive demo

---

Built by **Rumman Saqib** — AI / ML & automation engineer · [rummansaqib.com](https://rummansaqib.com) · [LinkedIn](https://www.linkedin.com/in/rumman-saqib)
