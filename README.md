# cryostat-rag

Chat assistant that answers questions about the Molecular Foundry's attocube cryostat from its manuals, spec sheets and support tickets. It retrieves passages from the PDFs and has Gemini answer with citations and figures. Sign-in is with Google and limited to `@lbl.gov` accounts. Title, sign-in domain and prompt are settings, so the same image can serve other instruments.

Runs as Cloud Run service `attocube-support` in GCP project `mf-imaging`. Deployment is managed in [mf-imaging-deploy](https://github.com/MolecularFoundryImaging/mf-imaging-deploy).

## How it works

- `app.py`: Flask app with Google sign-in, the chat API, PDF and image endpoints, and `/health`.
- `rag.py`: the RAG pipeline. On startup it hashes the PDFs in `GCS_BUCKET_NAME` (prefix `pdfs/`) and loads the index from `VECTORSTORE_GCS_BUCKET`; if the PDFs or the bucket changed, it rebuilds the index and uploads it. Retrieval is hybrid (Chroma vectors with Vertex AI `text-embedding-005`, plus BM25), reranked with the Vertex AI ranking API, and answered by Gemini.
- `templates/`: the chat and login pages.
- `prompts/`: system prompts; `attocube.txt` is the default.
- `run_local.py`: local development server.

`/health` reports `initializing` until the index is loaded, then `healthy`, or HTTP 500 if startup failed.

## Configuration

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `GCP_PROJECT_ID` | yes | | Project for Vertex AI and Cloud Storage |
| `GCS_BUCKET_NAME` | yes | | Bucket holding the PDFs under `pdfs/` |
| `GOOGLE_CLIENT_ID` | yes, unless `LOCAL_DEV_MODE` | | OAuth client for Google sign-in |
| `FLASK_SECRET_KEY` | yes in production | random per process | Signs session cookies |
| `VECTORSTORE_GCS_BUCKET` | no | | Bucket that persists the index; without it every start rebuilds |
| `VECTORSTORE_GCS_PREFIX` | no | `vectorstore/` | Prefix of the index in that bucket |
| `GCP_LOCATION` | no | `us-central1` | Region for embeddings |
| `GEMINI_MODEL` | no | `gemini-3.8-flash` | Chat model |
| `GEMINI_LOCATION` | no | `global` | Location of the chat model |
| `APP_TITLE` | no | `Attocube RAG Assistant` | Title on the chat and login pages |
| `ALLOWED_DOMAIN` | no | `@lbl.gov` | Email suffix allowed to sign in |
| `PROMPT_FILE` | no | `prompts/attocube.txt` | System prompt; keep the `{context}` and `{previous_context}` placeholders |
| `LOCAL_DEV_MODE` | no | `false` | Skips sign-in; local use only |

Retrieval tuning variables (`CHUNK_SIZE`, `RERANK_TOP_N`, `RETRIEVAL_MODE` and others) are read at the top of `rag.py`.

## Run locally

Needs Python 3.11 and Google credentials with access to the project (`gcloud auth application-default login`).

```sh
python -m venv venv && . venv/bin/activate
pip install -r requirements.txt
export GCP_PROJECT_ID=mf-imaging GCS_BUCKET_NAME=mf-imaging-attocube-pdfs
python run_local.py
```

`run_local.py` sets `LOCAL_DEV_MODE`, which skips sign-in, and serves on http://127.0.0.1:5000.

## Deploy

A push to `main` builds `us-central1-docker.pkg.dev/mf-imaging/apps/attocube-support:<commit>` with Cloud Build; it does not deploy. A pull request in mf-imaging-deploy pins the new digest, and merging it deploys.

## Documents

Add or replace PDFs under `pdfs/` in the PDF bucket. The next instance start detects the change and rebuilds the index.
