# 🤖 LangGraph + Groq Workflow Chatbot

### ⚡ Production-Style AI Workflow with Sentiment Intelligence

---

## 📌 Overview

This project showcases a **workflow-driven AI chatbot** built using:

* 🧠 **LangGraph** – Structured AI workflow orchestration
* 🚀 **Groq LLM** – Ultra-fast inference engine
* 🎛 **Gradio** – Interactive UI
* 🔄 **Node-based Pipeline Architecture**

Unlike traditional chatbots, this implementation follows a **graph-based execution model**, where each user message passes through structured processing stages before generating a response.

> This demonstrates real-world AI system design principles — not just prompt engineering.

---

## 🧠 Architecture

```
START 
   ↓
Preprocessing Node 
   ↓
Sentiment Analysis Node 
   ↓
LLM Response Node (Groq)
   ↓
Logger Node 
   ↓
END
```

Each message flows through deterministic processing steps, enabling modularity and extensibility.

---

## 🖼 Demo Preview

### 💬 Chat Interface

![Image](https://miro.medium.com/v2/resize%3Afit%3A1200/1%2AP2HxFG4uWPImyxnUB8RywQ.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A42CaenMWAjUgN9w3tDnD9g.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A2000/1%2AkPMQlxSsiR2UIpc8uYOlZg.gif)

![Image](https://gradio-builds.s3.amazonaws.com/assets/MultimodalChatbot.png)

---

## 🚀 Key Features

### 🧹 1. Preprocessing Node

* Removes extra whitespace
* Cleans and normalizes user input
* Ready for extension (token filtering, profanity checks, etc.)

### 😊 2. Sentiment Analysis Node

Classifies input into:

* **😊 Positive**
* **😐 Neutral**
* **😔 Negative**

Enables contextual awareness and emotional intelligence.

### 🤖 3. Groq LLM Response Node

* Powered by Groq’s ultra-fast inference
* Structured prompt design
* Clean response handling

### 📝 4. Logger Node

* Tracks:

  * User message
  * Sentiment
  * AI response
* Easy to extend for:

  * Database storage
  * Analytics dashboards
  * Observability tools

### 🎨 5. Interactive Frontend

* Real-time chat UI
* Sentiment badge display
* Conversation memory
* Reset button
* Workflow visualization panel

---

## 🛠 Tech Stack

| Component              | Technology |
| ---------------------- | ---------- |
| LLM Engine             | Groq       |
| Workflow Orchestration | LangGraph  |
| Prompt Framework       | LangChain  |
| UI                     | Gradio     |
| Language               | Python     |

---

## ⚡ Installation

```bash
pip install langchain_groq langgraph typing_extensions gradio
```

---

## 🔐 Setup

Replace your Groq API key:

```python
groq_api_key = "YOUR_API_KEY_HERE"
```

⚠️ Recommended:
Use environment variables in production:

```python
import os
groq_api_key = os.getenv("GROQ_API_KEY")
```

---

## ▶️ Running the Project

1. Open in **Google Colab** or **Jupyter Notebook**
2. Execute all cells
3. Launch Gradio interface
4. Start chatting 🚀

---

## 🧪 Sample Test Cases

```python
test_messages = [
    "I feel good today!",
    "This is just a normal day.",
    "I feel terrible right now."
]

for msg in test_messages:
    state = graph.invoke({"messages": ("user", msg)})
    print("User:", msg)
    print("Bot:", state['messages'][-1].content)
    print("Sentiment:", state['sentiment'])
    print("-"*50)
```

---

## 🏗 Why This Project Matters

This is not just a chatbot.

It demonstrates:

✔ Graph-based AI orchestration
✔ Modular AI system design
✔ Multi-node processing pipelines
✔ Emotional context integration
✔ Clean UI integration
✔ Extendable architecture

This is the kind of architecture used in:

* AI Agents
* Multi-step reasoning systems
* Enterprise conversational AI
* Agentic workflows

---

## 📈 Extensibility Roadmap

Future upgrades you can add:

* 🔐 User authentication
* 📊 Sentiment analytics dashboard
* 💾 Database logging (MongoDB / PostgreSQL)
* 🧠 Memory node (conversation persistence)
* 🛡 Guardrails & moderation layer
* 🌐 FastAPI backend deployment
* 🐳 Docker containerization

---

## 🧑‍💻 Project Structure

```
LangGraph-Groq-Chatbot/
│
├── app.ipynb
├── screenshots/
├── README.md
└── requirements.txt
```

---

## 🌟 Recruiter Takeaway

This project demonstrates:

* AI system thinking
* Workflow orchestration
* LLM integration
* Frontend + backend cohesion
* Production awareness

It shows you understand **how AI systems are built**, not just how to call an API.

---

## 📌 License

MIT License — free to use, modify, and build upon.

---
