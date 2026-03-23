# n8n AI Automation Workflows

A collection of production-ready n8n workflows that demonstrate AI-powered data processing, lead classification, and automated content generation.

## Workflows

### 1. RSS News AI Summarizer
Pulls articles from RSS feeds, processes them through OpenAI, and generates a structured weekly digest.

**Nodes:** Schedule Trigger → RSS Feed Read → OpenAI (Summarize)

**Use case:** Automated content curation and blog post generation for media platforms.

![RSS News AI Summarizer](screenshots/RSS%20News%20AI%20Summarizer.png)

### 2. AI Lead Classifier
A webhook-based API that receives business information, classifies leads as hot/warm/cold using AI, and returns the score with reasoning.

**Nodes:** Webhook (POST) → OpenAI (Classify) → Respond to Webhook

**Use case:** Lead scoring for sales teams and CRM automation. Send business data to the webhook, get back an instant AI-powered qualification score.

![AI Lead Classifier](screenshots/AI%20Lead%20Classifier.png)

### 3. Scheduled Data Collector
Pulls data from external APIs on a schedule, processes it with AI for analysis, and formats the output for storage.

**Nodes:** Schedule Trigger → HTTP Request → OpenAI (Analyze) → Code (Format & Store)

**Use case:** Automated monitoring and reporting — price tracking, weather alerts, competitor analysis, or any scheduled data collection pipeline.

## Tech Stack
- **n8n** — Workflow automation platform
- **OpenAI API** — AI processing (GPT-4o-mini)
- **REST APIs** — Data collection
- **Webhooks** — Real-time event handling

## How to Use

1. Install n8n: `npm install -g n8n`
2. Start n8n: `n8n start`
3. Import any workflow: Open n8n → Settings → Import from File → select a JSON file from the `workflows/` folder
4. Add your OpenAI API key in the credentials
5. Execute the workflow

## Author
**Skyler Johnson**
- Portfolio: [skyler-johnson.github.io](https://skyler-johnson.github.io)
- GitHub: [github.com/skyler-johnson](https://github.com/skyler-johnson)
