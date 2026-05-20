# Execute the RAG Chatbot

# 1. Activate Virtual Environment

## Windows

```bash
venv\Scripts\activate
```

## Linux / Mac

```bash
source venv/bin/activate
```

---

# 2. Set Groq API Key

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

# 3. Run Streamlit Application

```bash
streamlit run app.py
```

---

# 4. Open Browser

Open:

```bash
http://localhost:8501
```

---

# 5. Usage

1. Upload PDF
2. Wait for processing
3. Ask questions
4. Get answers based on uploaded PDF context

---

# 6. Stop Application

Press:

```bash
CTRL + C
```

---

# 7. Common Errors

## ModuleNotFoundError

```bash
pip install missing_package_name
```

---

## No module named 'faiss'

```bash
pip install faiss-cpu
```

---

## GROQ_API_KEY not found

Set API key again before running the app.

---

## Slow First Run

The embedding model downloads automatically during first execution.