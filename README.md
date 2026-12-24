# Nexora AI workspace

A Streamlit chat workspace for Nexora AI Technology. The app retrieves company context from Pinecone, sends answers through the Bifrost OpenAI compatible gateway, and uses Redis for a 10 request sliding window and short term conversation memory.

## Start

The app reads the repository root `.env` automatically. Add or confirm these variables there (the existing Pinecone and Bifrost entries are reused):

```dotenv
PINECONE_API_KEY=...
PINECONE_INDEX=munya
PINECONE_NAMESPACE=n8nrag
BIFROST_URL=http://localhost:9090
BIFROST_OPENAI_VIRTUALKEY=...
NEXORA_MODEL=provider/model-name
NEXORA_EMBED_MODEL=openai/text-embedding-3-small
REDIS_HOST=localhost
REDIS_PORT=6379
```

`PINECONE_INDEX` and `PINECONE_NAMESPACE` default to `munya` and `n8nrag`; environment values can override them. Nexora sends each question to Bifrost's embeddings endpoint, then queries the existing Pinecone vectors API. The default embedding model is `openai/text-embedding-3-small`, which returns 1536 dimensions. Set `NEXORA_EMBED_MODEL` to the exact model used by the n8n workflow that populated the index; matching the dimension alone does not guarantee compatible vectors. The chat model setting `NEXORA_MODEL` is optional; if omitted, the app uses the existing `model` variable, then `openai/gpt-4o-mini`.

From the repository root:

```powershell
py -m pip install -r Nexora/requirements.txt
Set-Location Nexora
py -m streamlit run app.py
```

Run Streamlit from the `Nexora` folder so it loads Nexora's local dark theme and styles the fixed chat input bar to match the workspace.

Redis can use the existing `01. RESOURCES REDIS/docker-compose.yml` setup. Start that Redis service separately if it is not already running. Bifrost should be reachable at the configured URL and have a provider/model configured.

## Redis behavior

- Sliding window: at most 10 accepted requests per user session in the previous 900 seconds, checked atomically with a Redis Lua script.
- Short term memory: stores the most recent 12 exchanges per session and expires 900 seconds after the latest message.

Redis semantic caching is disabled. Query embeddings are generated through Bifrost only to retrieve matching vectors from Pinecone.

The background canvas reacts to pointer movement and resizes with the viewport. No credentials are sent to the browser.
