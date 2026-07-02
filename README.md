# E-Commerce AI Chatbot

FastAPI backend plus Streamlit frontend for an e-commerce RAG chatbot.

## Project Structure

```text
.
|-- app/
|   |-- main.py                 # FastAPI app factory and route registration
|   |-- core/                   # settings and security
|   |-- db/                     # SQLAlchemy engine/session/base
|   |-- models/                 # ORM models
|   |-- schemas/                # Pydantic request/response schemas
|   |-- services/               # business logic
|   `-- rag/                    # embeddings, vector store, RAG pipeline
|-- frontend/
|   |-- streamlit_app.py        # Streamlit entry point
|   |-- pages/                  # Streamlit pages
|   `-- utils/                  # frontend API/session helpers
|-- main.py                     # ASGI compatibility entry point
|-- requirements.txt
`-- .env.example
```

## Run Locally

```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn main:app --reload
```

In another terminal:

```bash
streamlit run frontend/streamlit_app.py
```

The Streamlit frontend calls `http://localhost:8000/api/v1` by default. To point it somewhere else, set `API_BASE_URL` before starting Streamlit.

The default local database is SQLite at `./data/ecommerce_rag.db`. For production, set `DATABASE_URL` to PostgreSQL, for example `postgresql://postgres:password@localhost:5432/ecommerce_rag`.

Set `DATABASE_URL`, `CHROMA_HOST`, `OLLAMA_BASE_URL`, and `SECRET_KEY` for your deployment environment.