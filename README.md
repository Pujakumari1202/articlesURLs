# 🧠✨ Article Research Tool (RAG Chatbot)

![Python](https://img.shields.io/badge/Python-3.9+-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red?style=for-the-badge&logo=streamlit)
![OpenAI](https://img.shields.io/badge/OpenAI-API-black?style=for-the-badge&logo=openai)
![LangChain](https://img.shields.io/badge/LangChain-Framework-green?style=for-the-badge)
![FAISS](https://img.shields.io/badge/FAISS-VectorDB-orange?style=for-the-badge)

---

## 🌟 Overview

🚀 A **powerful AI research assistant** that lets users:
- 🔗 Add article URLs  
- ❓ Ask questions  
- 🧠 Get intelligent, context-aware answers  

Built using **RAG (Retrieval-Augmented Generation)** to ensure high accuracy and relevance.

---

## ❗ Problem Statement

In today’s digital world:
- 🌐 Massive amount of articles & news are published daily  
- ⏳ Users spend too much time reading multiple sources  
- ❌ Important insights are often missed  
- 🔍 Searching manually is inefficient and time-consuming  

👉 **Need:** A smart system that can **read, understand, and answer questions from multiple articles instantly.**

---

## 💼 Business Use Cases

🏢 **1. Financial Research & Stock Analysis**
- Analyze company performance from multiple sources  
- Example: “What is Tata Motors Q3 performance?”  

📰 **2. News Aggregation Platforms**
- Provide summarized insights instead of full articles  
- Improve user engagement with AI-powered Q&A  

📊 **3. Market Research Teams**
- Quickly extract insights from competitor reports  
- Reduce manual research time by 80%+  

📚 **4. Academic & Student Research**
- Gather knowledge from blogs, papers, and articles  
- Ask questions instead of reading entire documents  

🏢 **5. Enterprise Knowledge Systems**
- Internal documentation Q&A system  
- Helps employees find answers instantly  

---

## 🎯 What This Project Does

✅ Converts article URLs into structured knowledge  
✅ Uses embeddings to understand semantic meaning  
✅ Retrieves only relevant information  
✅ Generates accurate answers using LLM  
✅ Reduces research time drastically  

---

## ⚡ Features

✨ 🔗 Multi-URL input  
✨ 📄 Automatic article extraction  
✨ ✂️ Smart text chunking  
✨ 🧠 Semantic search (Embeddings)  
✨ 💬 ChatGPT-like Q&A  
✨ 📌 Context-aware answers  
✨ ⚡ Fast retrieval using FAISS  

---

## 🏗️ Tech Stack

| Layer        | Technology |
|-------------|-----------|
| 🎨 Frontend | Streamlit |
| ⚙️ Backend  | Python |
| 🧠 LLM      | OpenAI |
| 🔗 Framework| LangChain |
| 🗄️ Vector DB| FAISS |
| 🌐 Scraping | BeautifulSoup / URL Loader |

---

## 🧩 RAG Pipeline

```bash
text
🌐 URLs 
   ↓
📄 Text Loader
   ↓
✂️ Text Splitter
   ↓
🧠 Embeddings (OpenAI)
   ↓
🗄️ FAISS Vector DB
   ↓
❓ User Query
   ↓
🔍 Similarity Search
   ↓
🤖 LLM Response
   ↓
✅ Final Answer
```


```bash 
💡 Example

💬 Question:

What was Q3 2023 EPS for Tata Motors?

🤖 System:

Retrieves relevant chunks
Understands context
Generates accurate answer
```

## Installation


## 📁 Project Structure
📦 article-research-tool
 ┣ 📜 app.py
 ┣ 📜 requirements.txt
 ┣ 📜 .env
 ┣ 📂 utils
 ┃ ┣ loader.py
 ┃ ┣ splitter.py
 ┃ ┣ embeddings.py
 ┃ ┗ retriever.py
 ┗ 📂 vector_store


```bash 
🧠 Key Concepts

🔹 RAG → Combines retrieval + generation
🔹 Embeddings → Text → Vector
🔹 FAISS → Fast similarity search
🔹 LangChain → Pipeline orchestration

🚀 Future Improvements

🔮 PDF upload support
🔮 Real-time scraping (cron jobs)
🔮 Source highlighting UI
🔮 Multi-agent system
🔮 Cloud deployment

```


