# n8n ColdMailer 🚀

**n8n ColdMailer** is an automated cold email outreach system built entirely inside [n8n](https://n8n.io/). It combines AI-powered email generation, lead enrichment, and scheduled sending — all through visual automation workflows.

---

## 📌 Features

- ✅ AI-generated emails using Groq/OpenAI
- ✅ Lead merging and personalization
- ✅ Automated subject line formatting
- ✅ Integration with Gmail, Google Sheets, Airtable, etc.
- ✅ Webhook-ready for tracking opens, replies, and follow-ups
- ✅ Modular and easy to customize for your own stack

---

## 📁 Project Structure

```bash
📂 n8n-coldmailer/
├── workflows/
│   ├── coldmailer-main.json         # Main n8n workflow
│   ├── email-formatter.json         # Subject + body formatting
│   └── follow-up-handler.json       # (Optional) for tracking replies
├── assets/
│   ├── loom-demo.mp4                # Loom walkthrough (optional)
│   └── preview.png                  # Screenshot of the workflow
├── .env.example                     # Sample environment config
└── README.md                        # This file
