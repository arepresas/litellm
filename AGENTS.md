# AGENTS.md

Operational runbook for AI agents installing and configuring this local LiteLLM gateway.

Source of truth: `README.md`. If this file and `README.md` disagree, `README.md` wins. Read its sections on model catalog, routing, auth, OAuth, OpenCode setup, and troubleshooting before changing anything.

## Context pointers

- Read `README.md` when changing models, routing, auth, OAuth, OpenCode config, or diagnosing failures.
- Read the "GitHub Copilot CLI setup" section of `README.md` before changing `~/.copilot/providers.json`.
- Read `env.example` when creating `.env`.
- Read `config.yaml` before editing deployments or `router_settings`.
- Read the "OpenCode setup", "OpenCode Go upstream", and "Known limitations" sections in `README.md` before changing OpenCode Go auth, session header, or `go-*` modality declarations.
- Read `docker-compose.yaml` before changing ports, mounts, or env wiring.

## Hard guardrails

- Keep secrets in shell variables and files with restrictive modes. Print only status codes, counts, and non-secret identifiers.
- Use `rtk` for `curl` and Docker commands so secrets stay out of terminal output.
- Use the master key only for admin routes (`/key/*`, `/credentials`, Admin UI). OpenCode receives only the virtual key.
- Use `/v1/responses` for all model calls. GPT/MAI Copilot models fail on `/v1/chat/completions`.
- Keep `LITELLM_SALT_KEY` stable after first boot. Rotating it breaks stored credentials.
- Leave `XAI_API_KEY` unset. `config.yaml` uses `use_xai_oauth: true`; an API key skips OAuth.
- `OPENCODE_API_KEY` was initially the placeholder `sk-test`. A real `oc_sk_...` key is now installed; replace it again if Go models return `401`.
- Keep gateway and Admin UI bound to `127.0.0.1` unless a human approves TLS plus auth in front.
- Keep `~/.copilot/providers.json` at mode `0600`. Never commit it or paste its key into docs or chat.
- Keep two CLI providers: `copilot` (completions) and `Copilot` (responses). `wireApi` is provider-level, not model-level.
- Restart Copilot CLI after editing `providers.json`.
- Commit only when a human asks.

## Step 1 — Prepare `.env`

```bash
cp env.example .env
```

Generate values without printing them:

```bash
openssl rand -hex 24   # POSTGRES_PASSWORD
openssl rand -hex 32   # LITELLM_MASTER_KEY, LITELLM_SALT_KEY
```

Prefix both LiteLLM values with `sk-`. Replace every `CHANGE_ME` placeholder in `.env`.

Completion criterion: `.env` exists, has the five required variables plus `OPENCODE_API_KEY`, and `git check-ignore -v .env` reports an ignore rule.

## Step 2 — Start and health-check the stack

```bash
docker compose up -d
docker compose ps
rtk curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:4000/health/liveliness
```

Expected containers: `litellm`, `litellm-db`. Expected health code: `200`.

Validate the mounted config:

```bash
docker exec litellm litellm --config /app/config.yaml --validate_config
```

After any `config.yaml` edit:

```bash
docker compose restart litellm
```

Wait about 15 seconds before rechecking health. `000` immediately after restart means startup is still in progress.

Completion criterion: both containers are up, config validation reports no errors, and health returns `200`.

## Step 3 — Create or reuse the virtual key

Load env vars without printing them:

```bash
set -a; . ./.env; set +a
```

Reuse the existing OpenCode key when present:

```bash
export VKEY=$(python3 -c "import json; print(json.load(open('/home/overlag/.local/share/opencode/auth.json'))['litellm']['key'])")
```

If no key exists, generate one with the master key:

```bash
MODELS='["copilot-gpt-5.3-codex","copilot-gpt-6-luna","copilot-gpt-6.1-terra","copilot-gpt-6.2-astra","copilot-gpt-6.2-sol","copilot-mai-code-2","copilot-mai-code-2-flash","claude-copilot-haiku-5.5","claude-copilot-opus-5.5","claude-copilot-sonnet-5.5","copilot-kimi-k3","grok-4.20","grok-4.20-non-reasoning","grok-4.3","grok-4.7"]'

export VKEY=$(rtk curl -s -X POST http://127.0.0.1:4000/key/generate \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"alias":"Opencode","user_id":"default_user_id","models":'"$MODELS"',"rpm_limit":null,"tpm_limit":null}' \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['key'])")
```

Inspect safely:

```bash
rtk curl -s -G --data-urlencode "key=$VKEY" \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  http://127.0.0.1:4000/key/info
```

Expected: alias `Opencode`, user `default_user_id`, no RPM/TPM cap. `models` is either the explicit 30-ID allowlist or `all-proxy-models` (currently installed); both are valid scopes.

Completion criterion: `VKEY` is set in the shell and `/key/info` confirms a non-empty `models` scope and no RPM/TPM cap.

## Step 4 — Log in to xAI OAuth

Inside the container:

```bash
docker exec -it litellm python -c "from litellm.llms.xai.oauth import XAIOAuthAuthenticator; XAIOAuthAuthenticator().login()"
```

If no browser is available:

```bash
docker exec -it litellm python -c "from litellm.llms.xai.oauth import XAIOAuthAuthenticator; XAIOAuthAuthenticator().login(no_browser=True)"
```

Callback URL: `http://127.0.0.1:56121/callback`.

Success text: `xAI OAuth login successful. Credentials saved to <auth_file>.`

Check file mode without reading contents:

```bash
docker exec litellm stat -c '%a %n' /root/.config/litellm/xai_oauth/auth.json
```

Expected: `600`.

Completion criterion: login reports success and the token file exists with mode `600`.

## Step 5 — Connect GitHub Copilot per-user OAuth

Preferred path: Admin UI at `http://127.0.0.1:56121`.

1. **Models + Endpoints** → **LLM Credentials** → **Add Credential**.
2. Provider `GitHub Copilot`, Credential Name `github-copilot`, Auth Type `Per-user GitHub OAuth`.
3. Leave GitHub host empty for `github.com`.
4. Save, then **Your connections** → `github-copilot` → **Connect**.
5. Open `https://github.com/login/device`, enter the code, approve with the Copilot-seat account.
6. Status becomes **Connected** with the GitHub login.

API alternative, credential creation with master key:

```bash
rtk curl -s -X POST http://127.0.0.1:4000/credentials \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"credential_name":"github-copilot","credential_values":{"github_copilot_auth_type":"per_user_oauth"},"credential_info":{"custom_llm_provider":"github_copilot"}}'
```

Device flow with the virtual key:

```bash
rtk curl -s -X POST \
  http://127.0.0.1:4000/credentials/github-copilot/user_connection/start \
  -H "Authorization: Bearer $VKEY"
```

Poll with the returned `flow_handle`:

```bash
rtk curl -s -X POST \
  http://127.0.0.1:4000/credentials/github-copilot/user_connection/poll \
  -H "Authorization: Bearer $VKEY" \
  -H 'Content-Type: application/json' \
  -d '{"flow_handle":"<FLOW_HANDLE>"}'
```

Use the virtual key for the connection so it belongs to `default_user_id`. `lite credentials connect` is absent in this image.

Completion criterion: `/credentials` shows `github-copilot` connected for the intended GitHub account.

## Step 6 — Configure OpenCode

Config path: `~/.config/opencode/opencode.json`. OpenCode 1.19.6 uses V1 shape: singular `provider`, `npm`, `options`.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "litellm/grok-4.20-non-reasoning",
  "provider": {
    "litellm": {
      "name": "LiteLLM",
      "npm": "@ai-sdk/openai",
      "options": {
        "baseURL": "http://127.0.0.1:4000/v1",
        "headers": {
          "x-litellm-session-id": "ses_litellm_go"
        }
      },
      "models": {
        "grok-4.20": {"name": "copilot-grok-4.20", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 1000000}},
        "grok-4.20-non-reasoning": {"name": "copilot-grok-4.20-non-reasoning", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": false, "limit": {"context": 1000000, "output": 1000000}},
        "grok-4.3": {"name": "copilot-grok-4.3", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 1000000}},
        "grok-4.7": {"name": "copilot-grok-4.7", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 500000, "output": 500000}},
        "claude-copilot-haiku-5.5": {"name": "copilot-haiku-5.5", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 128000, "output": 16000}},
        "claude-copilot-opus-5.5": {"name": "copilot-opus-5.5", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 200000, "output": 128000}},
        "claude-copilot-sonnet-5.5": {"name": "copilot-sonnet-5.5", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 200000, "output": 128000}},
        "copilot-gpt-5.3-codex": {"name": "copilot-gpt-5.3-codex", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 128000, "output": 128000}},
        "copilot-gpt-6-luna": {"name": "copilot-gpt-6-luna", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 922000, "output": 128000}},
        "copilot-gpt-6.1-terra": {"name": "copilot-gpt-6.1-terra", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 922000, "output": 128000}},
        "copilot-gpt-6.2-astra": {"name": "copilot-gpt-6.2-astra", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 922000, "output": 128000}},
        "copilot-gpt-6.2-sol": {"name": "copilot-gpt-6.2-sol", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 922000, "output": 128000}},
        "copilot-mai-code-2": {"name": "copilot-mai-code-2", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 128000, "output": 128000}},
        "copilot-mai-code-2-flash": {"name": "copilot-mai-code-2-flash", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "temperature": false, "limit": {"context": 128000, "output": 128000}},
        "go-beam-contributor": {"name": "go-beam-contributor", "attachment": true, "modalities": {"input": ["text"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 131072}},
        "go-deepseek-v4-pro": {"name": "go-deepseek-v4-pro", "attachment": true, "modalities": {"input": ["text"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 384000}},
        "go-deepseek-v4.1-flash": {"name": "go-deepseek-v4.1-flash", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 384000}},
        "go-glm-5.3-flash": {"name": "go-glm-5.3-flash", "attachment": true, "modalities": {"input": ["text", "image", "video"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 131072}},
        "go-hy4": {"name": "go-hy4", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 65536}},
        "go-hy4-flash": {"name": "go-hy4-flash", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 65536}},
        "go-kimi-k3.1-pro": {"name": "go-kimi-k3.1-pro", "attachment": true, "modalities": {"input": ["text", "image", "video"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 1048576}},
        "go-iceman-contributor-free": {"name": "go-iceman-contributor-free", "attachment": true, "modalities": {"input": ["text"], "output": ["text"]}, "reasoning": true, "limit": {"context": 262144, "output": 131072}},
        "go-longcat-2.5": {"name": "go-longcat-2.5", "attachment": true, "modalities": {"input": ["text", "image"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 262144}},
        "go-mimo-v2.6-flash": {"name": "go-mimo-v2.6-flash", "attachment": true, "modalities": {"input": ["text", "image", "video", "audio"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 131072}},
        "go-muse-ember-1.1-free": {"name": "go-muse-ember-1.1-free", "attachment": true, "modalities": {"input": ["text", "image", "video", "pdf"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 270000}},
        "go-muse-spark-1.3-contributor": {"name": "go-muse-spark-1.3-contributor", "attachment": true, "modalities": {"input": ["text", "image", "video", "audio", "pdf"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1048576, "output": 131072}},
        "go-qwen4-max": {"name": "go-qwen4-max", "attachment": true, "modalities": {"input": ["text", "image", "video"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 262144}},
        "go-step-5": {"name": "go-step-5", "attachment": true, "modalities": {"input": ["text", "image", "video"], "output": ["text"]}, "reasoning": true, "limit": {"context": 1000000, "output": 65536}},
        "go-subq-savant-1.4-free": {"name": "go-subq-savant-1.4-free", "attachment": true, "modalities": {"input": ["text", "image", "pdf"], "output": ["text"]}, "reasoning": true, "limit": {"context": 4194304, "output": 4194304}}
      }
    }
  }
}
```

Leave `options.apiKey` unset. Keep `options.headers["x-litellm-session-id"]` set: OpenCode Go needs it for session affinity, and `config.yaml` must not set `session_id` on `opencode_go/*` deployments.

`modalities` uses coarse values (`text`, `image`, `video`, `audio`, `pdf`), not MIME types. The 15 `go-*` entries configured in OpenCode map upstream MIME types to those values. Declaring `video` or `audio` does not make OpenCode send those attachments natively; `opencode run -f` still uses tools. Direct `/v1/responses` video needs a flat `input_file` part with `file_data`, `filename`, and `format`.

### OpenCode Go upstream

`config.yaml` uses `custom_llm_provider: opencode_go` with base URL `https://opencode.ai/inference/go/v1`. Auth comes from `OPENCODE_API_KEY` in `.env` (real `oc_sk_...`; `sk-test` gives `401`). Gateway IDs are `go-*`; upstream IDs drop the prefix. Keep `XAI_API_KEY` unset; `use_xai_oauth: true` handles Grok. Use `/v1/responses` and the `x-litellm-session-id` header; never set `session_id` in `config.yaml`. Upstream exposes 15 active `go-*` models (chat-capable, configured here); both `config.yaml` and OpenCode config list those 15. All 15 `go-*` deployments set `litellm_params.drop_params: true` because OpenCode sends `reasoning_effort` and `opencode_go` rejects it.

Store the virtual key in OpenCode:

```text
/connect
→ Other
→ provider id: litellm
→ API key: <virtual key>
```

Verify:

```bash
opencode auth list
```

If an old credential is cached, restart the OpenCode process.

Completion criterion: `opencode auth list` shows the `litellm` credential and `/models` lists gateway models.

## Step 7 — End-to-end validation

Responses API with the virtual key:

```bash
rtk curl -s -X POST http://127.0.0.1:4000/v1/responses \
  -H "Authorization: Bearer $VKEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"grok-4.20-non-reasoning","input":"say hi"}'
```

Expected: HTTP `200`, `"status": "completed"`, text in `output[].content[].text`.

List visible models:

```bash
rtk curl -s -H "Authorization: Bearer $VKEY" http://127.0.0.1:4000/v1/models
```

Expected: 15 `go-*` IDs. Total is 30 with the explicit allowlist (hidden models absent), or 32 with the installed `all-proxy-models` key (hidden models listed).

Blocked model check:

```bash
rtk curl -s -o /dev/null -w '%{http_code}\n' -X POST \
  http://127.0.0.1:4000/v1/responses \
  -H "Authorization: Bearer $VKEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"claude-copilot-fable-5.2","input":"hi"}'
```

Expected: `403` with the explicit allowlist. With the installed `all-proxy-models` key expect `400` from the dead upstream Copilot deployment.

OpenCode smoke test:

```bash
opencode run -m litellm/grok-4.20-non-reasoning "hello" --print-logs --log-level DEBUG
```

Expected log line: `llm.runtime=ai-sdk llm.provider=litellm llm.model=grok-4.20-non-reasoning`.

Go smoke test (expects `200` with the installed real key; `401` means the key was replaced or expired):

```bash
rtk curl -s -o /dev/null -w '%{http_code}\n' -X POST \
  http://127.0.0.1:4000/v1/responses \
  -H "Authorization: Bearer $VKEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"go-kimi-k3.1-pro","input":"say hi"}'
```

Completion criterion: Responses call is `200`, model list has 15 `go-*` IDs (30 total with explicit allowlist, 32 with `all-proxy-models`), hidden model returns `403` with explicit allowlist or `400` with `all-proxy-models`, OpenCode smoke test succeeds, and Go smoke test returns `200`.

## Step 8 — Spend check

```bash
set -a; . ./.env; set +a
rtk docker exec -e PGPASSWORD="$POSTGRES_PASSWORD" litellm-db \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'SELECT count(*) AS total, max("startTime") AS last_start FROM "LiteLLM_SpendLogs";'
```

Completion criterion: query returns a row without error. No custom callbacks are configured.

## Step 9 — Configure GitHub Copilot CLI (optional)

Use the full `providers.json` example in the "GitHub Copilot CLI setup" section of `README.md`. Keep the key out of the file by using `apiKeyCommand` when possible.

```bash
stat -c '%a %n' ~/.copilot/providers.json
python3 -m json.tool ~/.copilot/providers.json >/dev/null
copilot -p "Reply with OK only" --model copilot/claude-copilot-haiku-5.5
copilot -p "Reply with OK only" --model Copilot/copilot-gpt-6-luna
```

Expected: mode `600`, valid JSON, and `OK` from both smoke tests. Restart Copilot CLI after any config edit.

Completion criterion: both providers resolve, both smoke tests return `OK`, and no secret appears in docs or chat.

## Escalate to a human

- Browser or device-code approval is required for xAI or GitHub OAuth.
- A provider returns `401` after reconnect/re-login.
- A model is dead upstream or missing from the 28-model allowlist.
- OpenCode Go returns `Invalid credential` after the real key was installed.
- Secret rotation is needed, especially `LITELLM_SALT_KEY`.
- Remote access, TLS, or non-local port binding is requested.
- `README.md` and runtime behavior disagree.

## Reference

- `README.md` — full architecture, model catalog, routing, troubleshooting, known limitations, and source links.
- `env.example` — env var template and generation hints.
- `config.yaml` — deployments, OAuth flags, hidden models, router settings.
- `docker-compose.yaml` — ports, mounts, healthcheck, env wiring.
- `.gitignore` — secret and local-state exclusions.
