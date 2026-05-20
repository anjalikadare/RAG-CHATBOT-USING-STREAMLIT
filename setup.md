# RAG Chatbot Setup Guide

## Prerequisites

Install:

- Python 3.10+
- pip
- Groq API Key

---

# 1. Create Project Folder

```bash
mkdir rag-chatbot
cd rag-chatbot
```

---

# 2. Create Virtual Environment

## Windows

```bash
python -m venv venv
venv\Scripts\activate
```

## Linux / Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# 3. Install Required Packages

```bash
pip install streamlit pdfplumber langchain langchain-community langchain-core langchain-text-splitters langchain-huggingface langchain-groq faiss-cpu sentence-transformers
```

---

# 4. Create app.py

Create a file named:

```bash
app.py
```

Paste your chatbot code inside it.

---

# 5. Add Missing Import

Add this at the top of your code:

```python
import os
```

---

# 6. Set Groq API Key

## Windows CMD

```cmd
set GROQ_API_KEY=your_api_key_here
```

## Windows PowerShell

```powershell
$env:GROQ_API_KEY="your_api_key_here"
```

## Linux / Mac

```bash
export GROQ_API_KEY="your_api_key_here"
```

---

# 7. Project Structure

```bash
rag-chatbot/
│
├── app.py
├── venv/
├── setup.md
└── execute.md
```

---

# 8. Notes

- Max PDF size supported: 5 MB
- First run may take time because embedding model downloads automatically
- FAISS is used as vector database
- Embeddings run on CPU