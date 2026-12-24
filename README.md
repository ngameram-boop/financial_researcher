# Nexora AI workspace

A Streamlit stocktaking and question-answering workspace for Nexora AI Technology. Stock counts go through the supplied n8n webhook into Google Sheets. A separate RAG assistant answers questions from Pinecone; it does not record or change stock.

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
N8N_WEBHOOK_URL=https://your-n8n-host/webhook/your-stock-webhook-id
N8N_SALES_WEBHOOK_URL=https://your-n8n-host/webhook/your-sales-webhook-id
REDIS_HOST=localhost
REDIS_PORT=6379
```

`PINECONE_INDEX` and `PINECONE_NAMESPACE` default to `munya` and `n8nrag`; environment values can override them. Nexora sends each question to Bifrost's embeddings endpoint, then queries the existing Pinecone vectors API. The default embedding model is `openai/text-embedding-3-small`, which returns 1536 dimensions. Set `NEXORA_EMBED_MODEL` to the exact model used by the n8n workflow that populated the index; matching the dimension alone does not guarantee compatible vectors. The chat model setting `NEXORA_MODEL` is optional; if omitted, the app uses the existing `model` variable, then `openai/gpt-4o-mini`.

Set both webhook variables to the Production URL shown by each n8n Webhook node. The app deliberately does not guess an n8n hostname: a bad or unreachable hostname causes the `getaddrinfo failed` error. Activate each workflow before submitting. For manual test runs, use the corresponding `/webhook-test/` URL only while that workflow is listening for a test event. If you have not created a sales workflow yet, Sales stays available as an entry form and its submit action remains disabled until `N8N_SALES_WEBHOOK_URL` is set.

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

## Stocktaking flow

- Add a recorded-by name and count date.
- Add or remove product lines, then enter each product, counted quantity, and total cost.
- Nexora validates the count and posts the workflow's expected payload: `transaction_id`, `recorded_by`, `timestamp`, `items`, and `item_count`.
- n8n expands the item lines and appends Product, Quantity, Total Cost, and Date to the configured Google Sheet.

## Sales flow

- Add a cashier and sale date.
- Add or remove product lines with quantity and unit selling price.
- Nexora validates each line and posts `transaction_id`, `cashier`, `timestamp`, `items`, `item_count`, and `total` to `N8N_SALES_WEBHOOK_URL`.
- Both sales and stocktake submissions share the 10 requests / 900 seconds per-session Redis sliding window.

Stocktake submissions and RAG questions share the 10 requests / 900 seconds per-session Redis sliding window. Short-term RAG conversation memory expires after 900 seconds. Redis semantic caching is disabled; query embeddings are generated through Bifrost only to retrieve matching Pinecone vectors.

The background canvas reacts to pointer movement and resizes with the viewport. No credentials are sent to the browser.
