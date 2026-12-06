# AI Data Analyst Agent (n8n + Google Gemini)

An autonomous **AI Data Analyst Agent** built in **n8n** powered by **Google Gemini**, **Google Sheets**, and **Gmail**. Instead of manually writing queries or building dashboards for quick questions, users can ask natural-language questions in a chat interface, maintain multi-turn conversation context, analyze spreadsheet rows, and trigger automated email reports on demand.

![n8n Workflow](./assets/architecture_workflow.png)

---

## Key Features

- **Conversational Data Analysis:** Ask natural-language questions about spreadsheet records (counts, city-wise breakdowns, customer lists, sales insights) through an n8n Chat Trigger.
- **Google Gemini Reasoning:** Uses the **Google Gemini Chat Model** node as the agent's language model to interpret requests, select tools, and summarize findings.
- **Multi-Turn Memory:** Uses **Simple Memory** (configured with a 10-message context window) so follow-up questions build on previous turns.
- **Live Google Sheets Tool:** Reads rows dynamically from a connected Google Sheet dataset.
- **Automated Gmail Reporting:** Formats analytical insights cleanly and dispatches reports via Gmail when requested.

---

## Architecture

| Component / Node | Role in Workflow |
| :--- | :--- |
| **Chat Trigger** | Receives user prompts and returns final responses once tool execution completes. |
| **AI Agent** | Central orchestrator guided by a custom system prompt; decides when to read data, use memory, or send email. |
| **Google Gemini Chat Model** | LLM sub-node providing reasoning, aggregation, and response formatting. |
| **Simple Memory** | Retains recent chat history across a 10-message window for contextual follow-ups. |
| **Google Sheets Tool** | Fetches rows from the target spreadsheet sheet/tab. |
| **Gmail Tool** | Sends structured email summaries to the target recipient. |

---

## Repository Structure

```text
n8n-ai-data-analyst-agent/
├── README.md
├── workflow/
│   └── ai-data-analyst-agent.json
├── prompts/
│   └── system_prompt.md
├── data/
│   └── sample_sales_data.csv
└── assets/
    ├── architecture_workflow.png
    └── sample_email_output.png
