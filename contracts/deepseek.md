# deepseek — Protocol Contract

Status: **implemented** — `providers/deepseek.py`, an `openai-compat` subclass.
Last verified: 2026-12-07 — against the live DeepSeek API documentation (sources below).
Model ids changed since the previous verification — see Model ids.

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
- `POST https://api.deepseek.com/chat/completions` — generation (the `/v1` alias recorded
  on 2026-08-07 is **not mentioned** on the 2026-12-07 docs pages — UNVERIFIABLE; unused
  with the default base URL)
- `GET https://api.deepseek.com/models` — discovery
- `POST https://api.deepseek.com/anthropic/v1/messages` — an Anthropic-compatible
  Messages endpoint. AnyInfer reaches it by pointing the **anthropic** adapter's
  `base_url` there; no separate adapter exists or is needed.

### Auth
- `Authorization: Bearer <api_key>` on the OpenAI-compatible surface.
- `x-api-key: <api_key>` on the Anthropic-compatible surface; `Authorization: Bearer` is
  also accepted there (guides/anthropic_api, 2026-12-07). `anthropic-version` is ignored.

### Version pins
- None.

### Request fields sent
- openai-compat dialect, plus the non-standard `thinking` object and `reasoning_effort`
  when a reasoning effort is requested.
- Normalized effort maps to DeepSeek's accepted values: `minimal`/`low` → `low`,
  `medium`/`high` → `high`. (`medium` and `xhigh` are rewritten to `high` upstream, so
  they are mapped here rather than sent and silently rewritten.) `max` is reachable
  through `provider_options`. Verified 2026-12-07: `reasoning_effort` accepts `none`,
  `low`, `high`, `max` (default `high`); the docs map minimal→low, medium/xhigh→high,
  ultra→max.
- Thinking is **on by default**; a normalized effort always sends
  `thinking={"type": "enabled"}`. Disabling it is a deliberate act:
  `provider_options={"deepseek": {"thinking": {"type": "disabled"}}}`.

### Silently-ignored parameters
- `temperature` and `top_p` are discarded while thinking is enabled — the default —
  so both are declared in `ignored_parameters` and surface as `ParameterDropped`.
- `top_p` is also model-dependent (2026-12-07): `deepseek-flash` thinking clamps values
  below 0.95 to 0.95 and non-thinking ignores it; `deepseek-v4-pro` ignores it while
  thinking and honors it otherwise. `tool_choice` `required`/named returns 400 in thinking
  mode. Not modelled beyond the declared `temperature`/`top_p` drop.
- `frequency_penalty` and `presence_penalty` are documented as deprecated no-ops;
  AnyInfer does not model them, so no drop event is needed.

### Prompt caching (placement)
- Mechanism: **implicit**. Context caching happens on the provider's side against a stable
  prefix; nothing is sent to request it. Declared as `cache_mechanism="implicit"`.
- Hits and misses are billed separately and reported separately (see Response fields), which
  is why this adapter's split cache accounting exists. Hit/miss
  partition of the prompt total re-verified 2026-12-07.

### Response fields read
- openai-compat shapes, plus **`reasoning_content`** beside `content`
  (`delta.reasoning_content` when streaming) → `ReasoningDelta`, excluded from the
  answer text.
- Usage adds `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`
  (`prompt_tokens` = hit + miss). Hits are read as `cache_read_tokens`; caching is
  automatic with no opt-in and no cache-control parameters. **Verified 2026-12-07:**
  `prompt_tokens` still equals hit + miss; `usage.prompt_tokens_details.cached_tokens`
  duplicates the hit count.
- `completion_tokens_details.reasoning_tokens` → `reasoning_tokens`; reasoning consumes
  completion tokens and bills at the output rate.

### Streaming
- SSE as openai-compat, with `reasoning_content` deltas arriving before `content`.

### Errors
- openai-compat shapes. Extra finish reasons: `insufficient_system_resource` and (new,
  2026-12-07) `aborted`; `content_filter` is also listed. Unrecognized values already
  normalize to `other`.

## Model ids
- **DRIFT (2026-12-07):** the docs now name **`deepseek-flash`** (DeepSeek-V4.1-Flash,
  upgraded to -1017 on 2026-10-17; multimodal input) and `deepseek-v4-pro`
  (DeepSeek-V4-Pro-0813). The 2026-09-10 changelog retires V4 Flash: `deepseek-v4-flash`
  and `deepseek-v4-flash-vision-exp` are "still accepted" but routed to V4.1 Flash, with
  no retirement date. The list-models sample response shows `deepseek-flash` and
  `deepseek-v4-pro`; no live call was made, so the exact live list is unconfirmed. Model
  entries also carry `context_window`, `max_output_tokens`, `input_modalities`,
  `effort.supported_levels` and `api_capabilities`.
- The legacy `deepseek-chat` / `deepseek-reasoner` aliases were **discontinued 2026-07-24**.

## Watchlist
- `reasoning_effort`: both models now document low/high/max (2026-08-13 changelog and
  list-models `effort.supported_levels`); the earlier pro limitation is resolved.
- Pricing (2026-12-07): peak/off-peak rates (off-peak half of peak) and cache-hit rates
  are published, and API prices were reduced 2026-09-10. The bundled pricing table
  records one standard miss rate — owned by the `pricing-refresh` track, not edited here.
- New tools/params (2026-11-13): `deepseek_web_search` / `deepseek_read_url` tools,
  `safety_check`, `title`, `user_id`; Responses API support. Unmodelled.
- The Responses-style `output_config={effort: ...}` surface, currently unused here.
- Model-id churn — the aliases discontinued in July 2026 are a precedent.
