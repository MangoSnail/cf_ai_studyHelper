# cf_ai_studyHelper
AI-powered chat assistant built on Cloudflare. It uses Llama 3.3 via Workers AI to answer questions, guide learning workflows, and provide context-aware responses.

Users interact via a **text-based chat interface** hosted on Cloudflare Pages. **Durable Objects** store conversation history, enabling the AI to remember past interactions.

**Note:** This project is under development. The Worker currently contains a placeholder response. Full AI chat functionality will be added soon.

---

## Features
- AI-powered answers for study questions (via LLM)
- Multi-step workflow coordination
- Text-based chat input
- Conversation memory via Durable Objects

---

## Running Locally
1. Install dependencies:
```bash
npm install
```
## Start the Worker locally:
```
npm start
```
## Open your browser at http://localhost:8787 to access the chat UI.
