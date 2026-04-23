# 🚀 LinkedIn Post Generator (n8n + AI Agent)

An AI-powered workflow built with **n8n** that converts blog posts into high-quality, engaging LinkedIn content using an LLM + scraping tool pipeline.

---

## 📌 Overview

This project automates content repurposing by:
1. Accepting a blog URL via webhook
2. Scraping the blog content using Firecrawl
3. Processing the content with Gemini LLM
4. Generating a polished LinkedIn post in Markdown format

---

## ⚙️ Workflow

![n8n Workflow](./assets/n8n_workflow.png)

---

## 🔧 Tech Stack

- **n8n** – Workflow automation  
- **Google Gemini** – LLM for content generation  
- **Firecrawl** – Web scraping tool  
- **Webhook API** – Input trigger  

---

## 🧠 Features

- 🔗 Blog URL → LinkedIn post automation  
- ✍️ Structured, high-engagement content generation  
- 🧩 Tool-augmented AI agent (LLM + scraper)  
- ⚠️ Error handling with fallback flow  
- 📝 Markdown-formatted output (web-ready)  

---

## Input

Send a POST request to the webhook:

```json
{
  "blog_url": "https://example.com/blog-post"
}
```

## Output

Example generated Post:

```markdown
# Why AI Agents Fail in Production

Most AI workflows don’t fail because of the model—they fail because of poor orchestration...

• Weak error handling  
• No tool enforcement  
• Lack of fallback strategies  

What’s been your biggest challenge with AI systems?

👉 Read more: https://example.com/blog-post

#AI #Automation #n8n #LLM #Tech
```


## Interactive UI

![Loading State](./assets/LoadingState.png)

![UI](./assets/OutputUI1.png)

![UI2](./assets/OutputUI2.png)

## Future Improvements
- Retry + fallback LLM support
- Edit Functionality to the Post
- Button to directly post to LinkedIn
- Analytics-driven content optimization