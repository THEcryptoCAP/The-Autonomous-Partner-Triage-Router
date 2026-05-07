# The-Autonomous-Partner-Triage-Router
A workflow automation that "listens" to a specific Slack channel, uses a lightweight LLM to parse the unstructured text into structured JSON (Issue Type, Hardware ID, Severity), and automatically logs it into an Airtable database while routing high-severity alerts back to the engineering team.

# 🏛️ Adalat AI: Autonomous Partner Triage Router

An MVP workflow automation designed for the Adalat AI CTO's office. This tool intercepts unstructured field operator reports via Slack, utilizes an LLM to enforce a structured schema, and routes actionable telemetry to Airtable and engineering teams.

🎥 **[Watch the 90-Second Loom Demo Here](YOUR_LOOM_LINK_HERE)**

![Architecture Visualization](assets/architecture.png)

## 🧠 Architecture
- **Ingestion:** Slack API (Webhook) catches `message.channels` events from field operators.
- **Intelligence:** Anthropic Claude 3 / OpenAI `gpt-4o-mini` extracts `court_id`, `category`, and `severity` into a strict JSON schema.
- **Routing:** High-severity issues alert the `#engineering-urgent` Slack channel. All events are logged relationally in an Airtable deployment tracker.
- **Observability:** Global error-trigger catches LLM hallucinations or API timeouts to prevent silent failures.

## 🚀 How to Run Locally (n8n)
1. Clone this repository and start local n8n:
   ```bash
   git clone [https://github.com/THEcryptoCAP/adalat-triage-router.git](https://github.com/THEcryptoCAP/adalat-triage-router.git)
   npx n8n
