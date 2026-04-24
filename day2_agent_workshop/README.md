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

## 🧠 LLM & Agent Concepts

### 1. Simple LLM Call vs. LLM-Powered Agent
A **simple LLM call** is a single-turn, stateless request where the model generates a response based only on the current prompt. An **LLM-powered agent**, however, uses the LLM as a "reasoning engine" within a loop. It can maintain state, break down complex goals into sub-tasks, and autonomously decide which actions to take next.

### 2. The Role of the System Prompt
The **system prompt** serves as the agent's core identity and "rulebook." It defines the agent's constraints, available tools, and desired behavior. By setting the system prompt, developers can control the agent's persona, prioritize certain actions, and ensure it adheres to safety or formatting guidelines.

### 3. Extending Capabilities with Tool Use
**Tool use** (or function calling) allows an LLM to interact with the external world. While an LLM is limited to its training data, tools allow it to perform real-time web searches, execute code, query databases, or call APIs. This transforms the model from a passive information retriever into an active problem solver.

### 4. Memory Trade-offs: Short-term vs. Long-term
*   **Short-term (Window Buffer)**: Provides immediate, high-fidelity context for the current conversation. It is fast but limited by the model's "context window" (it eventually forgets older messages).
*   **Long-term (Database/Vector Store)**: Allows the agent to remember information across different sessions (e.g., user preferences or past project details). The trade-off is increased complexity in retrieval and potential latency.

### 5. n8n: AI Agent Node vs. LLM Chain Node
*   **LLM Chain Node**: Performs a fixed, linear task (e.g., "summarize this text"). It follows a predetermined path.
*   **AI Agent Node**: Uses a reasoning loop (like ReAct) to dynamically decide which steps to take. It is designed for multi-step tasks where the path isn't known in advance and requires tool interaction.

### 6. Risks & Failure Modes
During development and testing, common failure modes include:
*   **Reasoning Loops**: Getting stuck in a circular logic pattern or repeating the same failed tool call.
*   **Tool Hallucination**: Attempting to use tools or parameters that haven't been defined.
*   **Context Saturation**: Filling the context window with too many tool logs, causing the agent to "forget" the original user request.

### 7. Evaluating Production Performance
Evaluating agents requires more than just checking for "correct" answers:
*   **Task Success Rate**: The percentage of user requests successfully fulfilled without manual intervention.
*   **Efficiency**: The number of steps/tokens required to reach a solution.
*   **Reliability**: Consistency in following system constraints and tool schemas.
*   **User Feedback**: Qualitative data on whether the agent's multi-step reasoning felt logical and helpful.
