# 🤖 LangGraph + Groq Chatbot

This project demonstrates a **workflow-based AI chatbot** using **LangGraph** and **Groq LLM**.  
It processes user messages through multiple nodes including preprocessing, sentiment analysis, and generates AI responses.  

---
![demo](https://github.com/Tanmay1112004/LangGraph-Groq-Chatbot/blob/main/%F0%9F%A4%96%20LangGraph%20%2B%20Groq%20Chatbot/screenshots/Screenshot%202025-09-25%20133312.png)

![demo](https://github.com/Tanmay1112004/LangGraph-Groq-Chatbot/blob/main/%F0%9F%A4%96%20LangGraph%20%2B%20Groq%20Chatbot/screenshots/Screenshot%202025-09-25%20133454.png)

---

## 🚀 Features

- **Preprocessing Node**: Cleans input text (removes extra spaces).  
- **Sentiment Analysis Node**: Detects if the message is Positive, Neutral, or Negative.  
- **Chatbot Node**: Generates AI responses using Groq-powered LLM.  
- **Logger Node**: Logs messages and detected sentiment.  
- **Beautiful Frontend**: Interactive chat interface with **sentiment badges**.  
- **Graph Visualization**: Displays the workflow pipeline (`START → preprocess → sentiment → chatbot → logger → END`).  

---

## 🛠️ Installation

```bash
# Install dependencies
pip install langchain_groq langgraph typing_extensions gradio
````

---

## ⚡ Usage

1. Replace your **Groq API key** in the code:

```python
groq_api_key = "YOUR_API_KEY_HERE"
```

2. Run the notebook in **Google Colab** or **Jupyter**.

3. Use the **Gradio frontend** to chat with the AI:

* Type a message
* Receive AI response
* See **detected sentiment**

---

## 💬 Sample Test Cases

```python
test_messages = [
    "I feel good today!",        # Positive
    "This is just a normal day.",# Neutral
    "I feel terrible right now." # Negative
]

for msg in test_messages:
    state = graph.invoke({"messages": ("user", msg)})
    print("User:", msg)
    print("Bot:", state['messages'][-1].content)
    print("Sentiment Detected:", state['sentiment'])
    print("-"*50)
```

---

## 📈 Workflow Pipeline

```
START → Preprocess → Analyze Sentiment → Chatbot → Logger → END
```

This shows the path each user message takes in the workflow.

---

## 🖼️ Frontend

* Beautiful chat interface with **conversation history**.
* Sentiment displayed with **emojis**: 😊 Positive, 😐 Neutral, 😔 Negative.
* Clear button to reset chat anytime.
* Pipeline visualization included in the frontend.

---

## 📌 License

This project is **open-source**. Feel free to modify and use it for your own experiments.

```

