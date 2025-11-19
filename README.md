
# Research-RAG-ChatBot

Research-RAG-ChatBot is a small Retrieval-Augmented Generation (RAG) demo that lets you interact with a research paper via a conversational interface inside a Jupyter notebook.

This repo contains a notebook implementation (based on LangChain-style components) that:
- extracts text from a PDF,
- splits text into chunks,
- embeds chunks and stores them in a local Chroma vector store, and
- runs semantic retrieval + LLM generation to answer user questions grounded in the paper.

This README documents the repository layout, how to run the notebook, and quick pointers to extend the project.

## Project Structure

```
Research-RAG-ChatBot/
├── chatbot.ipynb                 # Main Jupyter notebook (RAG pipeline + chat examples)
├── RAGPaper.pdf                  # Example research paper used in the notebook (may be large)
├── chroma_db/                    # Persisted Chroma vector DB (embeddings & metadata)
│   ├── chroma.sqlite3
│   └── f7da2e9f-1e8f-437b-b8e6-3ec567c7af4f/  # Chroma collection files
└── README.md                      # This file
```

Notes:
- `chatbot.ipynb` contains the full pipeline: loader → splitter → embedding → Chroma vectorstore → retriever → LLM chain.
- `chroma_db/` is created by the notebook when you build the vector store with `persist_directory="./chroma_db/"`.

## Features

- Load a PDF and split it into searchable chunks.
- Create embeddings (uses OpenAI embeddings by default in the notebook).
- Persist a local Chroma vectorstore for fast semantic search.
- Query the document with a conversational prompt and retrieve source snippets.

## Quickstart (local notebook)

1. Open the notebook in the `Research-RAG-ChatBot` folder:

   - `chatbot.ipynb`

2. Create and activate a Python environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # if you have one at project root
```

3. Set required environment variables (example uses OpenAI):

```bash
export OPENAI_API_KEY="your-openai-key-here"
```

4. Launch Jupyter and run cells:

```bash
jupyter notebook Research-RAG-ChatBot/chatbot.ipynb
```

5. Steps inside the notebook:
- Load the PDF using `PyPDFLoader` (or another loader).
- Split into chunks with a `RecursiveCharacterTextSplitter`.
- Build a `Chroma` vector store using `OpenAIEmbeddings()` (or other embeddings).
- Create a retriever and query with a Chat LLM.

## Usage tips & extensions

- Memory: you can implement multi-turn memory in two ways:
  - Use LangChain `ConversationBufferMemory` (simple, built-in).
  - Or manage `chat_history` manually (serialize, truncate or summarize older turns) — useful if you want fine-grained control.
- Prompting: include a system prompt that instructs the model to only answer from retrieved context and to cite sources.
- Citations: print `result['source_documents']` returned by the chain so users can verify where answers were sourced from.
- Persistence: call `vectorstore.persist()` (or re-run the creation cell) to keep `chroma_db/` between sessions.

## Troubleshooting

- If answers seem to hallucinate, tighten the system prompt to explicitly require citations and increase `k` for the retriever to fetch more documents.
- If the notebook runs out of tokens for long histories, summarize older turns or only include the last N turns in the prompt.
- If you see import errors, confirm your installed package versions match the notebook imports (the living ecosystem around LangChain and related packages changes frequently).

## Next steps / ideas

- Add a small FastAPI or Streamlit wrapper to serve the chain over HTTP or a web UI.
- Add session persistence to save per-user `chat_history` in a lightweight database.
- Add automated tests that assert the RAG pipeline returns source-backed answers for a small set of sample queries.

## License & Contributing

This demo is intended for educational use. Feel free to open issues or PRs if you improve the pipeline or add a UI.

---