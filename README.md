# Paperclip + Manifest

**The missing setup guide for running [Paperclip](https://github.com/paperclipai/paperclip) AI agents through [Manifest](https://app.manifest.build) — auto-routing across providers, fallback chains, and one config that replaces three Z.AI tier-switcher scripts.**

If you've been manually picking models per agent (Tier 1 = flagship, Tier 2 = mid, Tier 3 = flash), or you're trying to set up Manifest in front of OpenCode and hitting walls, this is the fix.

I rolled this out across a 45-agent Paperclip instance after chasing three upstream Manifest bugs that all got fixed in late April 2026. Posting the working config so the next person doesn't repeat the journey.

---

## TL;DR — what you actually have to do

1. Add a Manifest provider block to `/paperclip/.config/opencode/opencode.json`
2. Set every agent's `model` to `manifest/openai/gpt-4o-mini` (model name doesn't matter — Manifest auto-routes)
3. Inject `MANIFEST_API_KEY` into each agent's `adapter_config.env`
4. Patch Paperclip's `models.ts` to skip discovery validation for `manifest/` prefix (or wait for [#4718](https://github.com/paperclipai/paperclip/pull/4718) to merge)

That's it. Manifest takes over routing — cheap models for simple tasks, premium for complex, fallback chain when one provider caps out.

## The working config

### `/paperclip/.config/opencode/opencode.json` (inside the Paperclip server container)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "manifest": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Manifest",
      "options": {
        "baseURL": "https://app.manifest.build/v1",
        "apiKey": "{env:MANIFEST_API_KEY}"
      },
      "models": {
        "openai/gpt-4o-mini": {
          "name": "GPT-4o mini (auto-routed)",
          "options": {}
        }
      }
    }
  }
}
```

### Agent-level `adapter_config`

```json
{
  "model": "manifest/openai/gpt-4o-mini",
  "env": {
    "MANIFEST_API_KEY": {
      "type": "plain",
      "value": "<your-mnfst_-key>"
    }
  }
}
```

### Bulk-flip every agent (SQL)

```sql
UPDATE agents
SET adapter_config = jsonb_set(
  jsonb_set(
    adapter_config::jsonb,
    '{model}',
    '"manifest/openai/gpt-4o-mini"',
    false
  ),
  '{env,MANIFEST_API_KEY}',
  '{"type":"plain","value":"<your-mnfst_-key>"}'::jsonb,
  true
)::json
WHERE adapter_type = 'opencode_local';
```

## Why each piece matters

### `@ai-sdk/openai-compatible`, not the default `openai` provider

OpenCode's built-in `openai` provider defaults to the OpenAI Responses API (`POST /v1/responses`). Manifest **does** support `/v1/responses` as of late April 2026 (it didn't earlier in the month) — but using `@ai-sdk/openai-compatible` is still the safer choice because:

- It pins you to `/v1/chat/completions`, which is the universal compatibility surface
- It means your config works against any OpenAI-compatible gateway without rework (Manifest, Portkey, LiteLLM, OpenRouter's chat endpoint, etc.)
- Sets you up for Manifest fallbacks across multiple providers without endpoint negotiation

### Model name = `manifest/openai/gpt-4o-mini` — but the actual model gets auto-picked

Manifest doesn't actually run the model you ask for. It classifies your request (simple/complex), picks the cheapest capable model from your provider pool (OpenAI, Anthropic, Z.AI, etc.), and routes there. The `openai/gpt-4o-mini` you pass is just a hint.

If you have multiple providers configured in Manifest's dashboard, you can pin behavior with prompt classifications. If you only have Z.AI, every request routes to Z.AI's tier system regardless of model name asked.

### `MANIFEST_API_KEY` env var, not `OPENAI_API_KEY`

The opencode.json `apiKey: "{env:MANIFEST_API_KEY}"` template tells OpenCode where to read the bearer token. If you reuse `OPENAI_API_KEY`, you'll cross-pollute with any actual OpenAI calls in the same agent. Use a dedicated env var.

### Paperclip discovery skip patch

Paperclip's `ensureOpenCodeModelConfiguredAndAvailable` runs `opencode models` to validate the configured model exists. Discovery doesn't have `MANIFEST_API_KEY` in its env, so Manifest's models don't show up, and Paperclip rejects every agent's startup.

**Fix until [PR #4718](https://github.com/paperclipai/paperclip/pull/4718) merges:**

In `/opt/paperclip/packages/adapters/opencode-local/src/server/models.ts`, find `ensureOpenCodeModelConfiguredAndAvailable` and add the early-return for gateway prefixes:

```typescript
if (
  model.startsWith("openrouter/") ||
  model.startsWith("zai-coding-plan/") ||
  model.startsWith("zai/") ||
  model.startsWith("manifest/")
) {
  return [{ id: model, label: model }];
}
```

Patch is lost on container rebuild — re-apply after every Paperclip update until the upstream PR lands.

## Verify before pointing real agents at it

Quick smoke test (no Paperclip needed):

```bash
curl -sS -X POST https://app.manifest.build/v1/chat/completions \
  -H "Authorization: Bearer mnfst_..." \
  -H "Content-Type: application/json" \
  -d '{
    "model":"openai/gpt-4o-mini",
    "max_tokens":32,
    "messages":[{"role":"user","content":"reply with just the word hello"}]
  }'
```

**Expected:** HTTP 200 with a `chat.completion` response. Note `"model":"gpt-5.4"` (or similar) — that's Manifest's auto-router showing what it picked, not what you asked for.

Then a real opencode test inside the Paperclip container:

```bash
MANIFEST_API_KEY=mnfst_... opencode run \
  --model manifest/openai/gpt-4o-mini \
  --format json \
  "Reply with just the word hello."
```

If you see `"text": "hello"` in the JSON output, your full path is working: opencode → Manifest → auto-routed provider → response.

## What you're trading for what

**Replaces:**

- Manual tier-switching scripts (`switch-provider.sh`, `switch-model.sh`)
- Per-agent model assignment by hand
- Single-provider lock-in (one cap = everything stalls)

**Trade-offs:**

- Cost is harder to reason about. Per-token billing for whatever Manifest picks vs flat-rate Z.AI Coding Plan. Watch your first 24h spend before flipping mission-critical agents.
- Provider-pin isn't a feature. If you need a specific model for a specific agent (e.g. high-quality copy from Claude), Manifest's classifier may not pick it. Configure your provider pool carefully.
- Auto-routing means your agent's behavior may shift between heartbeats as Manifest re-classifies. Mostly invisible, but worth knowing.

**Wins:**

- Fallback chain. If Z.AI hits its weekly cap, Manifest fails over to OpenAI/Anthropic. Single-provider outages no longer kill every agent.
- One config, all agents. No more "oh, this agent does copy so it needs glm-4.7 not glm-4.7-flash."
- Cost optimization comes for free. Cheap models on simple tasks, premium on complex.

## Three Manifest bugs that blocked this in April 2026 (now fixed)

If you tried this earlier and gave up, here's what got fixed:

1. **`/v1/responses` returned 404** — OpenCode's default `openai` provider hit the Responses API; Manifest didn't support it. Fixed late April 2026.
2. **Tool name `todowrite` got rejected with 400 `fallback_exhausted`** — Manifest's OpenAI→Anthropic translation layer had a case-sensitive blocklist. `TodoWrite` worked, `todowrite` didn't. Fixed.
3. **System prompts >12KB with tools returned 400** — Claude routing failed on opencode's full ~26KB system prompt. Fixed; verified working at 26KB+ on test runs.

If you hit any of these in your testing, double-check your Manifest dashboard — they should all be resolved on the live API. Repro curls are in the [original investigation notes](#) if you need to file new bugs.

## Production checklist

Before flipping prod agents:

- [ ] Manifest dashboard has at least 2 provider credentials wired (avoid single-provider failure)
- [ ] You've run the smoke curl above and got HTTP 200
- [ ] You've run an opencode test inside the container with the same env an agent will see
- [ ] You've snapshotted your `agents.adapter_config` (rollback path):
      ```sql
      COPY (SELECT id, adapter_config FROM agents WHERE adapter_type='opencode_local')
        TO '/tmp/agents-pre-manifest.csv' CSV HEADER;
      ```
- [ ] You've identified one non-critical test agent to flip first
- [ ] You've watched a full heartbeat run through Manifest before bulk-flipping

## Rolling back

```sql
-- restore the snapshot
CREATE TEMP TABLE _restore (id uuid, adapter_config text);
COPY _restore FROM '/tmp/agents-pre-manifest.csv' CSV HEADER;
UPDATE agents a SET adapter_config = r.adapter_config::json
FROM _restore r WHERE a.id = r.id;
```

## Related

- Paperclip core: https://github.com/paperclipai/paperclip
- Discovery skip PR: https://github.com/paperclipai/paperclip/pull/4718
- Z.AI Coding Plan setup (sibling guide): https://github.com/Tr1ckyMag1ca1/paperclip-zai-coding-plan
- Manifest: https://app.manifest.build

## License

MIT
