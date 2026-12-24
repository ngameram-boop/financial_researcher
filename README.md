# Nexora AI workspace

A Streamlit chat workspace for Nexora AI Technology. The app retrieves company context from Pinecone, sends answers through the Bifrost OpenAI compatible gateway, and uses Redis for a 10 request sliding window and short term conversation memory.

## Start

The app reads the repository root `.env` automatically. Add or confirm these variables there (the existing Pinecone and Bifrost entries are reused):

```dotenv
PINECONE_API_KEY=...
PINECONE_INDEX=munya
PINECONE_NAMESPACE=n8nrag
PINECONE_TEXT_FIELD=text
BIFROST_URL=http://localhost:9090
BIFROST_OPENAI_VIRTUALKEY=...
NEXORA_MODEL=provider/model-name
REDIS_HOST=localhost
REDIS_PORT=6379
```

`PINECONE_INDEX` and `PINECONE_NAMESPACE` default to `munya` and `n8nrag`; environment values can override them. Pinecone retrieval uses integrated text search and does not create or upload embeddings from this app. This requires `munya` to be a Pinecone document index with integrated embedding configured on the field named by `PINECONE_TEXT_FIELD` (defaults to `text`). For a legacy vector index, semantic retrieval still needs a query vector from its existing embedding model. `NEXORA_MODEL` is optional; if omitted, the app uses the existing `model` variable, then `openai/gpt-4o-mini`.

From the repository root:

```powershell
py -m pip install -r Nexora/requirements.txt
py -m streamlit run Nexora/app.py
```

Redis can use the existing `01. RESOURCES REDIS/docker-compose.yml` setup. Start that Redis service separately if it is not already running. Bifrost should be reachable at the configured URL and have a provider/model configured.

## Redis behavior

- Sliding window: at most 10 accepted requests per user session in the previous 900 seconds, checked atomically with a Redis Lua script.
- Short term memory: stores the most recent 12 exchanges per session and expires 900 seconds after the latest message.

Pinecone handles semantic retrieval with its configured integrated embedding model. Redis semantic caching is disabled because the app does not generate client-side query embeddings.

The background canvas reacts to pointer movement and resizes with the viewport. No credentials are sent to the browser.
