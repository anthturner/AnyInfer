# deepseek — Protocol Contract

Status: **implemented** — `providers/deepseek.py`, an `openai-compat` subclass.
Last verified: 2026-12-28 — against the live DeepSeek API documentation (sources below).
The snapshot's model ids, ignored-parameter claims and effort mapping have moved; see the
2026-12-28 notes inline. Unchanged claims were re-read and still match.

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
- `POST https://api.deepseek.com/chat/completions` — generation (the `/v1` alias is not
  mentioned on the current docs — unverified 2026-12-28; the beta base URL
  `https://api.deepseek.com/beta` hosts chat prefix completion and FIM)
- `GET https://api.deepseek.com/models` — discovery
- `POST https://api.deepseek.com/anthropic/v1/messages` — an Anthropic-compatible
  Messages endpoint. AnyInfer reaches it by pointing the **anthropic** adapter's
  `base_url` there; no separate adapter exists or is needed.

### Auth
- `Authorization: Bearer <api_key>` on the OpenAI-compatible surface.
- `x-api-key: <api_key>` on the Anthropic-compatible surface (fully supported);
  `Authorization: Bearer` is also accepted there (guides/anthropic_api, 2026-12-28).
  `anthropic-version` is ignored. `claude-opus*` model names map to `deepseek-v4-pro`,
  `claude-haiku*`/`claude-sonnet*` to `deepseek-flash`.

### Version pins
- None.

### Request fields sent
- openai-compat dialect, plus the non-standard `thinking` object and `reasoning_effort`
  when a reasoning effort is requested.
- Normalized effort maps to DeepSeek's accepted values: `minimal`/`low` → `low`,
  `medium`/`high` → `high`. (`medium` and `xhigh` are rewritten to `high` upstream, so
  they are mapped here rather than sent and silently rewritten.) `max` is reachable
  through `provider_options`.
- Thinking is **on by default**; a normalized effort always sends
  `thinking={"type": "enabled"}`. Disabling it is a deliberate act:
  `provider_options={"deepseek": {"thinking": {"type": "disabled"}}}`.

### Silently-ignored parameters
- `temperature` is discarded while thinking is enabled — the default. **`top_p` is now
  model- and mode-dependent (2026-12-28):** `deepseek-flash` thinking applies it clamped
  to 0.95–1.0 (below 0.95 becomes 0.95); `deepseek-flash` non-thinking fixes it at 1.0;
  `deepseek-v4-pro` thinking fixes it (0.95 with tool calling, else 1.0); v4-pro
  non-thinking honors it. Declaring `top_p` wholly ignored is no longer accurate.
- `frequency_penalty` and `presence_penalty` are documented as deprecated no-ops;
  AnyInfer does not model them, so no drop event is needed.

### Prompt caching (placement)
- Mechanism: **implicit**. Context caching happens on the provider's side against a stable
  prefix; nothing is sent to request it. Declared as `cache_mechanism="implicit"`.
- Hits and misses are billed separately and reported separately (see Response fields), which
  is why this adapter's split cache accounting exists. Verified 2026-12-28
  (api/create-chat-completion): hit + miss tokens still equal `prompt_tokens`.

### Response fields read
- openai-compat shapes, plus **`reasoning_content`** beside `content`
  (`delta.reasoning_content` when streaming) → `ReasoningDelta`, excluded from the
  answer text.
- Usage adds `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`
  (`prompt_tokens` = hit + miss). Hits are read as `cache_read_tokens`; caching is
  automatic with no opt-in and no cache-control parameters.
- `completion_tokens_details.reasoning_tokens` → `reasoning_tokens`; reasoning consumes
  completion tokens and bills at the output rate.

### Streaming
- SSE as openai-compat, with `reasoning_content` deltas arriving before `content`.

### Errors
- openai-compat shapes. One extra finish reason, `insufficient_system_resource`;
  unrecognized values already normalize to `other`.

## Model ids
- **Drifted (2026-12-28):** current ids are `deepseek-flash` (DeepSeek-V4.1-Flash-1214,
  vision-capable) and `deepseek-v4-pro` (V4-Pro-0813, no vision), both 1M context, up to
  384K output (docs home, quick_start/pricing, api/list-models). `deepseek-v4-flash` and
  `deepseek-v4-flash-vision-exp` are "retired" but still accepted, routed to
  V4.1-Flash-1214 and billed at Flash price, with no end date published. The previous
  claim that `GET /models` returns exactly `deepseek-v4-flash` and `deepseek-v4-pro` is
  stale. Model entries also carry optional `context_window`, `max_output_tokens`,
  `input_modalities`, `output_modalities`, `effort.{supported_levels,default_level}` and
  `api_capabilities`.
- The legacy `deepseek-chat` / `deepseek-reasoner` aliases were **discontinued
  2026-07-24** (updates page: scheduled at the 2026-04-24 V4 release).
- Effort (api/create-chat-completion, guides/thinking_mode, 2026-12-28):
  `reasoning_effort` accepts `none`/`low`/`high`/`max` (`none` disables thinking; default
  `high`); `minimal`→`low`, `medium`/`xhigh`→`high`, `ultra`→`max`. This matches the
  mapping above, and `max` no longer needs `provider_options`. An explicit `thinking`
  object takes precedence over `reasoning_effort`.
- Pricing (quick_start/pricing): peak/off-peak tiers (off-peak half of peak; peak
  01:00–04:00 and 06:00–10:00 UTC weekdays, excluding Chinese public holidays) since
  2026-08-16; flash cache-miss $0.15/$0.30, v4-pro $0.66/$1.32 per 1M input off-peak/peak.
  Tracked by the pricing track, not changed here.
- New finish reason `aborted`; `content_filter` also listed. Unknown values already
  normalize to `other`. The API also lists server tools `deepseek_web_search` and
  `deepseek_read_url`, and Responses API support on both models.

## Watchlist
- `reasoning_effort` value support per model (`deepseek-v4-pro` was temporarily
  high/max only, with full support expected shortly after this snapshot).
- Cache-hit vs cache-miss pricing: the bundled pricing table records the standard
  (miss) rate only, so cost is a ceiling on cache-heavy workloads.
- The Responses-style `output_config={effort: ...}` surface, currently unused here.
- Model-id churn — the aliases discontinued in July 2026 are a precedent.
