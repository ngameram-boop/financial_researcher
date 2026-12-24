# Nexora AI workspace

A Streamlit chat workspace for Nexora AI Technology. The app retrieves company context from Pinecone, sends answers through the Bifrost OpenAI compatible gateway, and uses Redis for a 10 request sliding window, semantic response cache, and short term conversation memory.

## Start

The app reads the repository root `.env` automatically. Add or confirm these variables there (the existing Pinecone and Bifrost entries are reused):

```dotenv
PINECONE_API_KEY=...
PINECONE_INDEX=...
PINECONE_NAMESPACE=...
JINA_API_KEY=...
BIFROST_URL=http://localhost:8080
BIFROST_OPENAI_VIRTUALKEY=...
NEXORA_MODEL=provider/model-name
REDIS_HOST=localhost
REDIS_PORT=6379
```

`NEXORA_MODEL` is optional; if omitted, the app uses the existing `model` variable, then `openai/gpt-4o-mini`. Jina embeddings use `jina-embeddings-v3` at 1024 dimensions by default. The Pinecone index should use vectors produced by the same embedding model and dimensions, with text stored in metadata under `text`, `content`, `chunk`, or `page_content`.

From the repository root:

```powershell
py -m pip install -r Nexora/requirements.txt
py -m streamlit run Nexora/app.py
```

Redis can use the existing `01. RESOURCES REDIS/docker-compose.yml` setup. Start that Redis service separately if it is not already running. Bifrost should be reachable at the configured URL and have a provider/model configured.

## Redis behavior

- Sliding window: at most 10 accepted requests per user session in the previous 900 seconds, checked atomically with a Redis Lua script.
- Semantic cache: compares normalized Jina query embeddings with up to 80 recent answers per session; cache entries expire after 900 seconds.
- Short term memory: stores the most recent 12 exchanges per session and expires 900 seconds after the latest message.

The background canvas reacts to pointer movement and resizes with the viewport. No credentials are sent to the browser.
