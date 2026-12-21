# deepseek — Protocol Contract

Status: **implemented** — `providers/deepseek.py`, an `openai-compat` subclass.
Last verified: 2026-12-21 — against the live DeepSeek API documentation (sources below).
Model ids, `reasoning_effort`, and finish reasons moved since 2026-08-07; see the sections
below and the Watchlist. The adapter has not been changed to follow them.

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
  mentioned in the pages read 2026-12-21; treat it as unverified)
- `GET https://api.deepseek.com/models` — discovery
- `POST https://api.deepseek.com/anthropic/v1/messages` — an Anthropic-compatible
  Messages endpoint. AnyInfer reaches it by pointing the **anthropic** adapter's
  `base_url` there; no separate adapter exists or is needed.

### Auth
- `Authorization: Bearer <api_key>` on the OpenAI-compatible surface.
- `x-api-key: <api_key>` on the Anthropic-compatible surface (`Authorization: Bearer`
  also accepted there; `anthropic-version` is ignored — verified 2026-12-21).

### Version pins
- None.

### Request fields sent
- openai-compat dialect, plus the non-standard `thinking` object and `reasoning_effort`
  when a reasoning effort is requested.
- Normalized effort maps to DeepSeek's accepted values: `minimal`/`low` → `low`,
  `medium`/`high` → `high`. (`medium` and `xhigh` are rewritten to `high` upstream, so
  they are mapped here rather than sent and silently rewritten; `ultra` → `max`.) `max`
  is reachable through `provider_options`. As of 2026-12-21 upstream accepts
  `none`/`low`/`high`/`max` (`none` disables thinking; default `high`), and an explicit
  `thinking.type` takes precedence over `reasoning_effort`.
- Thinking is **on by default**; a normalized effort always sends
  `thinking={"type": "enabled"}`. Disabling it is a deliberate act:
  `provider_options={"deepseek": {"thinking": {"type": "disabled"}}}`.

### Silently-ignored parameters
- `temperature` is discarded while thinking is enabled — the default — and `top_p` is
  discarded or clamped depending on model and mode (as of 2026-12-21: `deepseek-flash`
  thinking clamps below 0.95 up to 0.95 and ignores it non-thinking; `deepseek-v4-pro`
  ignores it while thinking). Both are declared in `ignored_parameters` and surface as
  `ParameterDropped`.
- `frequency_penalty` and `presence_penalty` are documented as deprecated no-ops;
  AnyInfer does not model them, so no drop event is needed.

### Prompt caching (placement)
- Mechanism: **implicit**. Context caching happens on the provider's side against a stable
  prefix; nothing is sent to request it. Declared as `cache_mechanism="implicit"`.
- Hits and misses are billed separately and reported separately (see Response fields), which
  is why this adapter's split cache accounting exists. Verified 2026-12-21: the usage
  reference states `prompt_tokens` equals `prompt_cache_hit_tokens` plus
  `prompt_cache_miss_tokens`; `prompt_tokens_details.cached_tokens` repeats the hit value.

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
- openai-compat shapes. Extra finish reasons, `insufficient_system_resource` and (new,
  2026-12-21) `aborted`; unrecognized values already normalize to `other`.

## Model ids
- **Moved 2026-12-21:** the docs now name `deepseek-flash` (served as
  DeepSeek-V4.1-Flash-1214, 1M context, up to 384K output, vision-capable) and
  `deepseek-v4-pro` (DeepSeek-V4-Pro-0813, 1M, 384K, no vision). `deepseek-v4-flash` and
  `deepseek-v4-flash-vision-exp` are retired but "still accepted", routed to Flash at the
  Flash price (changelog 2026-09-10: "temporarily routed"). The `/models` example shows the
  two new ids plus `context_window`, `max_output_tokens`, modalities, and `effort` levels;
  the listing was not called, so the live id set is unverified.
- The legacy `deepseek-chat` / `deepseek-reasoner` aliases were **discontinued 2026-07-24**
  (changelog 2026-04-24).

## Watchlist
- **2026-12-21 findings needing adapter review (not applied here):**
  - Catalog/pricing still keyed to `deepseek-v4-flash`; upstream id is `deepseek-flash`
    and the old id is a temporary route.
  - With `tools` in the request, `reasoning_content` from **all** prior turns must be sent
    back or the API returns 400 (source: thinking_mode guide). Check the multi-turn tool
    path round-trips it.
  - `tool_choice` `required` or a named function returns 400 in thinking mode.
  - `stream_options.include_usage` requires `stream: true`, and usage arrives on the last
    content chunk rather than a separate empty-choices chunk — check stream usage parsing.
  - Pricing now has peak/off-peak rates (off-peak half of peak) — the bundled table's
    single rate is a concern for the pricing track, not changed here.
  - New request fields `safety_check`, `title`, `user_id`, `deepseek_web_search`/
    `deepseek_read_url` tools; messages accept a `latest_reminder` role — unmodelled.
- `reasoning_effort` value support per model (`deepseek-v4-pro` was temporarily
  high/max only, with full support expected shortly after this snapshot).
- Cache-hit vs cache-miss pricing: the bundled pricing table records the standard
  (miss) rate only, so cost is a ceiling on cache-heavy workloads.
- The Responses-style `output_config={effort: ...}` surface, currently unused here.
- Model-id churn — the aliases discontinued in July 2026 are a precedent.
