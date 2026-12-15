<img src=".github/banner.svg" width="100%" alt="DocDialogue: chat with your documents"/>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangChain-RAG-1C3C3C?style=flat-square"/>
  <img src="https://img.shields.io/badge/ChromaDB-vector_store-FF6F61?style=flat-square"/>
  <img src="https://img.shields.io/badge/LLM-Mistral_7B_(local)-F97316?style=flat-square"/>
  <img src="https://img.shields.io/badge/UI-Chainlit-8B5CF6?style=flat-square"/>
</p>

> **Your notes, but they talk back.** 💬
> DocDialogue reads a folder of documents, remembers them in a vector database, and answers questions with a **local** Mistral-7B model. No API keys, and nothing leaves your machine.

## ✨ What it does

- 📚 **Ingests** PDFs, Markdown and plain-text files from `data/`
- ✂️ **Chunks** them (500 chars, 40 overlap) and embeds them with `all-MiniLM-L6-v2`
- 🧠 **Stores** the embeddings in a persistent **ChromaDB** index
- 🔎 **Retrieves** the top 3 most relevant chunks for each question
- 🤖 **Answers** with a quantized **Mistral-7B-Instruct** (GGUF) running locally through CTransformers
- 💻 **Chats** through a clean **Chainlit** web UI

I tested it on 150+ pages of my own UX-design course notes. Ask it about *"Gestalt principles"* or *"how to run a competitive audit"* and it cites the right notes.

## 🧭 How it works

```mermaid
flowchart LR
    A[📄 data/<br/>PDF · MD · TXT] --> B[✂️ Split into chunks]
    B --> C[🔢 MiniLM embeddings]
    C --> D[(🗄️ ChromaDB)]
    Q[🙋 Your question] --> E[🔎 Top-3 retrieval]
    D --> E
    E --> F[🤖 Mistral-7B<br/>local GGUF]
    F --> G[💬 Answer in Chainlit]
```

## 🚀 Run it

```bash
git clone https://github.com/moezmustafa/DocDialogue.git
cd DocDialogue
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

1. **Get the model:** download `mistral-7b-instruct-v0.1.Q4_K_M.gguf` (e.g. from Hugging Face, TheBloke) into `model/`
2. **Add your docs:** drop PDFs, `.md` or `.txt` files into `data/`. A sample doc is included, so you can skip this step to try it first
3. **Build the index:**
   ```bash
   python ingest.py
   ```
4. **Start chatting:**
   ```bash
   chainlit run main.py
   ```

> 💡 On Apple Silicon, embeddings run on `mps`. Change `device` in `main.py` to `cpu` or `cuda` for other machines.

## 🗂️ Project layout

```
ingest.py      Load → split → embed → persist to ChromaDB
main.py        Retrieval QA chain + Chainlit chat handlers
chat.py        Quick CLI search against the vector store
constants.py   Chroma settings
data/          Your documents (only sample.md is tracked)
db/            Vector index, built locally by ingest.py (git-ignored)
```

## 🛣️ Ideas for next

- [ ] Upload documents straight from the chat UI
- [ ] Show source snippets beside each answer
- [ ] Swap in newer open models (Llama 3, Mistral v0.3)

---

<p align="center"><sub>Made with ☕ by <a href="https://github.com/moezmustafa">Moeez Mustafa</a></sub></p>
