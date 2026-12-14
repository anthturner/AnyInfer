# deepseek — Protocol Contract

Status: **implemented** — `providers/deepseek.py`, an `openai-compat` subclass.
Last verified: 2026-12-14 — against the live DeepSeek API documentation (all seven sources
below, re-read 2026-12-14). Several drifts found; see the 2026-12-14 notes.

## Upstream sources
- https://api-docs.deepseek.com/
- https://api-docs.deepseek.com/quick_start/pricing
- https://api-docs.deepseek.com/api/create-chat-completion
- https://api-docs.deepseek.com/api/list-models/
- https://api-docs.deepseek.com/guides/anthropic_api
- https://api-docs.deepseek.com/guides/thinking_mode/
- https://api-docs.deepseek.com/updates/

## Wire contract

### Endpoints
- `POST https://api.deepseek.com/chat/completions` — generation (`/v1` is an alias)
- `GET https://api.deepseek.com/models` — discovery
- `POST https://api.deepseek.com/anthropic/v1/messages` — an Anthropic-compatible
  Messages endpoint. AnyInfer reaches it by pointing the **anthropic** adapter's
  `base_url` there; no separate adapter exists or is needed.

### Auth
- `Authorization: Bearer <api_key>` on the OpenAI-compatible surface.
- `x-api-key: <api_key>` on the Anthropic-compatible surface (2026-12-14: the guide also
  accepts `Authorization: Bearer`; `anthropic-version` is ignored).

### Version pins
- None.

### Request fields sent
- openai-compat dialect, plus the non-standard `thinking` object and `reasoning_effort`
  when a reasoning effort is requested.
- 2026-12-14: `reasoning_effort` accepts `none`/`low`/`high`/`max` (default `high`;
  `none` disables thinking); `thinking`, when omitted, follows `reasoning_effort`. Upstream
  now also maps `ultra`→`max`. The adapter does not send `none`.
- Normalized effort maps to DeepSeek's accepted values: `minimal`/`low` → `low`,
  `medium`/`high` → `high`. (`medium` and `xhigh` are rewritten to `high` upstream, so
  they are mapped here rather than sent and silently rewritten.) `max` is reachable
  through `provider_options`.
- Thinking is **on by default**; a normalized effort always sends
  `thinking={"type": "enabled"}`. Disabling it is a deliberate act:
  `provider_options={"deepseek": {"thinking": {"type": "disabled"}}}`.

### Silently-ignored parameters
- `temperature` is discarded while thinking is enabled — the default. `top_p` is
  model-dependent (2026-12-14): `deepseek-flash` thinking clamps values below 0.95 up to
  0.95 and ignores it when non-thinking; `deepseek-v4-pro` thinking fixes it (0.95 with
  tools, else 1.0) and uses it when non-thinking. Both are declared in `ignored_parameters` and surface as `ParameterDropped`.
- `frequency_penalty` and `presence_penalty` are documented as deprecated no-ops;
  AnyInfer does not model them, so no drop event is needed.

### Prompt caching (placement)
- Mechanism: **implicit**. Context caching happens on the provider's side against a stable
  prefix; nothing is sent to request it. Declared as `cache_mechanism="implicit"`.
- Hits and misses are billed separately and reported separately (see Response fields), which
  is why this adapter's split cache accounting exists. Verified 2026-12-14:
  the create-chat-completion page still states `prompt_tokens` = hit + miss.

### Response fields read
- openai-compat shapes, plus **`reasoning_content`** beside `content`
  (`delta.reasoning_content` when streaming) → `ReasoningDelta`, excluded from the
  answer text.
- 2026-12-14: usage also carries `prompt_tokens_details.cached_tokens`, and
  `completion_tokens_details.safety_tokens` when a safety check runs.
- Usage adds `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`
  (`prompt_tokens` = hit + miss). Hits are read as `cache_read_tokens`; caching is
  automatic with no opt-in and no cache-control parameters.
- `completion_tokens_details.reasoning_tokens` → `reasoning_tokens`; reasoning consumes
  completion tokens and bills at the output rate.

### Streaming
- SSE as openai-compat, with `reasoning_content` deltas arriving before `content`.

### Errors
- openai-compat shapes. Extra finish reasons: `insufficient_system_resource` and, listed
  2026-12-14, `aborted`;
  unrecognized values already normalize to `other`.

## Model ids
- **DRIFT 2026-12-14:** the docs now name `deepseek-flash` (DeepSeek-V4.1-Flash) and
  `deepseek-v4-pro`. `deepseek-v4-flash` is a *temporary alias* routed to `deepseek-flash`
  (changelog 2026-09-10); the model-list example shows `deepseek-flash` and
  `deepseek-v4-pro`. The snapshot previously recorded `deepseek-v4-flash`. The legacy
  `deepseek-chat` / `deepseek-reasoner` aliases were **discontinued 2026-07-24**.

## Watchlist
- 2026-12-14: peak/off-peak pricing (off-peak half of peak; peak 01:00–04:00 and
  06:00–10:00 UTC Mon–Fri) means the single-rate pricing table is a ceiling.
- 2026-12-14: `/v1` alias for chat completions is not mentioned on the docs home page; not
  re-confirmed.
- `reasoning_effort` value support per model (`deepseek-v4-pro` was temporarily
  high/max only, with full support expected shortly after this snapshot).
- Cache-hit vs cache-miss pricing: the bundled pricing table records the standard
  (miss) rate only, so cost is a ceiling on cache-heavy workloads.
- The Responses-style `output_config={effort: ...}` surface, currently unused here.
- Model-id churn — the aliases discontinued in July 2026 are a precedent.
