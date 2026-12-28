# jina — Protocol Contract

Status: **implemented** — `providers/jina.py`, embeddings and reranker.
Last verified: 2026-12-28 — against Jina's product pages and its own model
publications (sources below); the interactive API reference (`api.jina.ai/redoc`) was not
re-fetched this run and remains JS-only/unfetchable headlessly (last confirmed 2026-10-12).
Not yet verified against live traffic.

Audit 2026-12-28 (drift lane, documentation only): jina.ai/embeddings and jina.ai/reranker
no longer document response bodies, `truncate`, `return_documents`, or a document-count
statement; those assertions below are retained from earlier reads and marked as such.

## Upstream sources
- https://jina.ai/embeddings/ (request shape, task vocabulary, models)
- https://jina.ai/reranker/ (rerank request shape, models, no-hard-limit statement)
- https://jina.ai/en-US/news/jina-embeddings-v5-text-distilling-4b-quality-into-sub-1b-multilingual-embeddings/
  (v5 text dimensions and context limits)
- https://jina.ai/en-US/news/jina-embeddings-v5-omni-multimodal-embeddings-for-text-image-audio-and-video/
  (v5 omni text compatibility, dimensions, and context limits)
- https://huggingface.co/jinaai/jina-reranker-v3 and Jina's reranker announcement posts
  (rerank response shape: `results[]` with `index`/`relevance_score`,
  `usage.total_tokens`)

## Wire contract

### Endpoints
- `POST https://api.jina.ai/v1/embeddings`
- `POST https://api.jina.ai/v1/rerank`
- **No listing endpoint** — `list_models()` is honestly empty; `health()` is a labeled
  reachability probe (any HTTP answer counts).

### Auth
- `Authorization: Bearer <api_key>`. Conventionally `env://JINA_API_KEY`.

### Version pins
- The API version is in the path (`/v1`). No header or query parameter carries a version.
  Jina publishes model generations (v3, v4, m0) as *model ids* rather than API versions,
  so a new generation is a catalog change, not a wire change.

### Embeddings request fields (verified 2026-08-12)
- `model` (required), `input` (array of strings; no per-request ceiling documented —
  "batches inputs internally"), `task` — Jina's intent vocabulary, covering all four
  normalized intents: query→`retrieval.query`, document→`retrieval.passage`,
  classification→`classification`, and **clustering→`separation`** (Jina's
  clustering-flavored task; a deliberate mapping recorded here, not an upstream
  equivalence claim), plus `text-matching` (unmapped), `dimensions` (Matryoshka
  truncation), `truncate` (over-limit inputs otherwise fail), `late_chunking`,
  `embedding_type`/format options, `normalized`.
- The adapter sends `model`, `input`, `task` (when an intent was given), and
  `dimensions`; everything else is reachable via `provider_options`.

### Embeddings response (corroborated 2026-08-12, not yet live-verified)
- OpenAI-shaped: `data[]` with `embedding`/`index` (adapter orders by the reported
  index and rejects out-of-range/duplicates), `usage.total_tokens` →
  `Usage.total_tokens` only, never assumed into `input_tokens`.
- For multimodal calls, Jina also documents a `usage.image_tokens` breakdown. The
  adapter remains text-only, so it preserves the complete raw payload but does not
  normalize that modality-specific field.
- **Unverified:** default dimensions for the older v3/v4 models; the exact error-body
  shape.

### Rerank request fields (verified 2026-08-12)
- `model`, `query`, `documents` (list of strings; **"no hard limit on the number of
  documents per request"** — so no `max_documents` is declared and the sanity ceiling
  governs), `top_n` (native), `return_documents` (default false).

### Rerank response (verified 2026-08-12 from Jina's own publications)
- `results[]` with `index` (**positional within the submitted `documents`**, mapped
  back onto the caller-supplied index before core validation) and `relevance_score`;
  `model`; `usage.total_tokens`.
- **Cross-batch comparability: not documented** — refuse-by-default stands.

### Errors
- **Not yet verified.** Jina's error bodies are documented only in the interactive
  reference (`api.jina.ai/redoc`), which is JS-rendered and unfetchable headlessly, and no
  live lane has run. The adapter maps HTTP status alone through the shared status
  classification and reads no provider-specific error field — which is safe precisely
  because nothing here claims to know the body shape. Confirming it is the first task of
  the live lane, tracked on the watchlist below.

### Streaming
Embeddings and rerank responses are not streamed.

### Published static model capabilities (verified 2026-10-15)
- `jina-embeddings-v5-text-small`: 1,024 dimensions; 32,768-token text input. Matryoshka
  choices stated as a range, 32 to 1,024 (v5-text post, fetched 2026-12-28).
- `jina-embeddings-v5-omni-small`: 1,024 dimensions; Matryoshka choices
  **32/64/128/256/512/768/1,024** (v5-omni post, fetched 2026-12-28 — earlier snapshot
  omitted 768); 32,768-token text input.
- `jina-embeddings-v5-text-nano` and `jina-embeddings-v5-omni-nano`: 768 dimensions;
  Matryoshka choices 32/64/128/256/512/768; 8,192-token text input.
- Newer ids listed on jina.ai/embeddings (2026-12-28): `jina-embeddings-v5.1-omni-small`
  (32K, 1,024, Matryoshka 32–1,024) and `jina-embeddings-v5.1-omni-nano` (8K, 768,
  Matryoshka 32–768). Not yet in the catalog.
- `jina-reranker-v3.5`: native `top_n`; a 131,072-token shared window for the query
  and all documents, with automatic truncation. That is not a per-document ceiling, so
  `max_tokens_per_document` remains unset.

- jina.ai/reranker (2026-12-28) lists `jina-reranker-v3.5` (131K context, released
  2026-07-27, "drop-in replacement for v3") and `jina-reranker-m0` (10K). The v3 model card
  (huggingface.co/jinaai/jina-reranker-v3) says the model "processes up to 64 documents
  simultaneously within 131K token context" and now says to prefer v3.5 for new projects.

The omni models accept multimodal inputs upstream, but AnyInfer's embedding request is
text-only. They are listed here only for their verified text-compatible operation.

## Watchlist
- **Task vocabulary (2026-12-28, unresolved):** jina.ai/embeddings now lists `task` as
  `retrieval`, `text-matching`, `clustering`, `classification`, with no `separation` or
  `retrieval.query`/`retrieval.passage` spelling; the v5-omni post's curl example still
  uses `retrieval.query`. The page is a summary, so this is not proof the adapter's
  spellings were removed, but the `clustering→separation` mapping and the dotted retrieval
  names are unconfirmed upstream. Needs the live lane or the redoc schema.
- **Rerank document ceiling:** the "no hard limit on documents" statement this snapshot
  cites is not on jina.ai/reranker as of 2026-12-28, and the v3 model card mentions 64
  documents per listwise pass. `max_documents` stays undeclared pending confirmation.
- **Not yet live-verified** — first live lane confirms the embeddings response shape,
  error bodies, and usage fields.
- The clustering→`separation` mapping, should Jina document its tasks more precisely.
- `late_chunking`, multimodal inputs (v4/m0 and v5-omni), quantized
  `embedding_type` values — unmodelled; reachable via `provider_options`.
- A listing endpoint, if one appears.
