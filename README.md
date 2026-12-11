# 🤖 AI Content Repurposing Automation

<p align="center">
  <img src="assets/content-repurposing-banner.svg" alt="AI Content Repurposing Automation — One article, 21 content variations" width="100%" />
</p>

<p align="center">
  <strong>Turn one blog article into a complete, multi-platform content pack — automatically.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Gemini-Generative_AI-8E75B2?logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Outputs-21_Variations-16A085" />
  <img src="https://img.shields.io/badge/Delivery-Gmail-EA4335?logo=gmail&logoColor=white" />
</p>

---

## 🌟💡 What it does

Creating content for several social platforms from the same source article can take time. This project automates the first-draft process with **n8n and Google Gemini**.

Submit a publicly accessible blog URL. The workflow retrieves the page, extracts its text, asks an AI agent to repurpose the material into platform-specific formats and sends the generated content pack to your inbox.

**One source article → 7 content formats → 3 writing tones → 21 variations.**

## ✨📱 What gets generated?

| Platform / format | What the workflow creates |
|---|---|
| 💼 LinkedIn | Professional-style post |
| 📸 Instagram | Caption |
| 🎨 Instagram | Post idea |
| 🎬 Instagram | Reel idea |
| 🎤 Instagram | Reel script |
| 🧵 Twitter / X | Thread |
| 💬 WhatsApp | Shareable message |

### ✨ 🎭 Three writing tones

Each format is generated in three tones:

- ✨ **Professional** — clear, polished and informative
- ✨ **Friendly** — conversational and approachable
- ✨ **Persuasive** — engaging and action-oriented

💡 The generated content is a starting point: review facts, adapt the wording and tailor it to the audience before publishing.

## 🔄🗺️ Workflow architecture

```mermaid
flowchart TD
    A[Submit Blog URL] --> B[HTTP Request]
    B --> C[Extract Article Text]
    C --> D[AI Agent]
    E[Google Gemini] --> D
    D --> F[7 Content Formats]
    F --> G[3 Tones per Format]
    G --> H[21 Content Variations]
    H --> I[Format Email]
    I --> J[Gmail Delivery]
```

## 🧩⚙️ How it works

1. 🔗 **Submit a URL** through the n8n form trigger.
2. 🌐 **Fetch the webpage** using the HTTP Request node.
3. 📄 **Extract the article text** from the page HTML.
4. 🧠 **Generate content** with an n8n AI Agent connected to Google Gemini.
5. ✨ **Prepare the content pack** with seven formats in three tones.
6. 📩 **Deliver the results** as a formatted email through Gmail.

## 🛠️🧰 Built with

| ⚙️ Tool / node | 🎯 Purpose |
|---|---|
| 🔁 n8n | Orchestrates the end-to-end workflow |
| 📝 Form Trigger | Collects the source blog URL |
| 🌐 HTTP Request | Retrieves the source webpage |
| 📄 HTML Extract | Extracts readable article content |
| 🤖 AI Agent | Coordinates the content-generation task |
| 🧠 Google Gemini | Generates platform-specific drafts |
| 📧 Gmail | Delivers the formatted content pack |

## 📦🚀 Try the workflow

📦 The repository includes a sanitized n8n workflow export:

**[📥 Open the workflow JSON](workflow/content-repurposing-workflow.json)**

### 🚀 Import and configure

1. Download or open the workflow JSON from this repository.
2. In your n8n workspace, choose **Import from File** and select the JSON.
3. Configure your own Google Gemini credentials in the relevant AI/model node.
4. Configure your own Gmail credentials and set the intended recipient in the email node.
5. Review the workflow, test it with a public article URL and confirm the output before enabling it for regular use.

> **Credential safety:** The shared workflow export is sanitized. Add credentials through n8n's credential manager; do not place API keys, OAuth tokens, passwords or private webhook URLs in the workflow file or Git repository.

## 📌⚠️ Scope & limitations

- ✨ The source webpage must be publicly accessible.
- ✨ Extraction quality depends on the webpage structure and the text available to the workflow.
- ✨ The generated drafts may contain inaccuracies or omit context; human review is essential.
- ✨ WhatsApp content is generated as a text format. Automated WhatsApp message delivery is not part of the current workflow.
- ✨ The workflow sends the content pack through Gmail; it does not automatically publish posts to social platforms.

## 🔮🚀 Possible next steps

- 🎛️ Add configurable audience, tone and content-length inputs.
- ✨ 🌐 Support more platforms and content formats.
- 🧠 Improve extraction for complex article layouts.
- ✨ ✅ Add optional approval and editing steps before email delivery.
- ✨ 🔗 Explore publishing integrations with appropriate platform permissions.

## 📊✅ Project status

- 🏷️ **Version:** 1.1
- ✨ ✅ **Status:** Core workflow implemented and tested with Gmail delivery
- 📦 **Workflow export:** Sanitized JSON included in the repository

---

<p align="center">
  <strong>Less repetitive formatting. More time for the ideas.</strong><br/>
  Built with n8n + Google Gemini ✨
</p>
