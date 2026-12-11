# Local LiteLLM Gateway for OpenCode

Last verified: 2026-11-30. Stack: LiteLLM `main-stable` (1.110.2), Postgres 18, OpenCode 1.19.6, GitHub Copilot CLI 1.0.117.

This repository runs a local OpenAI-compatible gateway that gives OpenCode access to xAI Grok models through xAI OAuth, GitHub Copilot models through per-user GitHub OAuth, and OpenCode Go subscription models through `opencode_go/`. A virtual key, not the master key, is stored in OpenCode. Postgres holds virtual keys, Copilot user connections, and spend logs.

## Features

- One endpoint: `http://127.0.0.1:4000/v1/responses`.
- xAI OAuth for Grok models. No `XAI_API_KEY` needed.
- GitHub Copilot per-user OAuth. No shared Copilot token.
- Virtual key allowlist: 30 active models.
- No per-key RPM/TPM cap. Budget also uncapped.
- Retries, cooldown, and explicit fallbacks.
- Spend tracking in Postgres with no custom callbacks.
- OpenCode 1.19.6 legacy V1 provider config.
- OpenCode Go upstream: 15 active models exposed as `go-*`, with automatic chat/responses/messages translation.
- GitHub Copilot CLI 1.0.117 BYOK through two named providers.

## Architecture

```text
OpenCode 1.19.6
  |  /v1/responses         |  /v1/chat/completions or /v1/responses + BYOK key
  v                        v
LiteLLM gateway (127.0.0.1:4000)
  |-- config.yaml (read-only mount)
  |-- router_settings (retries, timeout, fallbacks)
  |-- xAI OAuth token (mounted ./xai_oauth/auth.json)
  |-- Copilot per-user credential (encrypted in Postgres)
  |-- OPENCODE_API_KEY (env, wired by Compose)
   v
xAI API  |  GitHub Copilot API  |  OpenCode Go

Postgres (litellm-db)
  |-- virtual keys / users
  |-- Copilot user connections
  |-- LiteLLM_SpendLogs

Admin UI: http://127.0.0.1:56121
```

Request flow:

1. OpenCode sends `POST /v1/responses` to the gateway with the virtual key.
2. LiteLLM validates the key against its model allowlist and rate limits.
3. The router picks the deployment. `use_xai_oauth: true` selects the xAI OAuth path. `litellm_credential_name: github-copilot` selects the Copilot per-user path. `opencode_go/` selects the OpenCode Go path; LiteLLM picks the upstream chat, responses, or messages format per model.
4. On failure, retries and fallbacks apply.
5. Spend is written to `LiteLLM_SpendLogs`.

## Repository layout

| Path | Purpose |
| --- | --- |
| `docker-compose.yaml` | Gateway + Postgres services, ports, volumes, env wiring. |
| `config.yaml` | Model list, OAuth flags, credential names, router settings. Mounted read-only. |
| `.env` | Secrets. Never commit. Loaded by Compose. |
| `xai_oauth/auth.json` | xAI OAuth token. Never commit. Mounted into the container. |
| `postgres_data/` | Postgres data directory. Never commit. |

`.gitignore` already excludes `.env`, `postgres_data/`, and `xai_oauth/`.

## Prerequisites

- Docker with Compose.
- OpenCode 1.19.6.
- An xAI account with Grok access.
- A GitHub account with an active GitHub Copilot seat.
- Optional but recommended: `rtk` as a wrapper for `curl` and Docker commands. It redacts secrets from terminal output. Plain `curl` also works if you keep secrets out of logs.

Environment variables in `.env`:

| Variable | Used for |
| --- | --- |
| `POSTGRES_USER` | Postgres user. |
| `POSTGRES_PASSWORD` | Postgres password. |
| `POSTGRES_DB` | Postgres database. |
| `LITELLM_MASTER_KEY` | Admin key for `/key/*`, `/credentials`, and the Admin UI. |
| `LITELLM_SALT_KEY` | Encryption salt for stored credentials. |
| `OPENCODE_API_KEY` | OpenCode Go subscription key (`oc_sk_...`). Passed to the container by Compose. |

Do not put `LITELLM_MASTER_KEY` in OpenCode. OpenCode uses a separate virtual key.

## Start and validate

```bash
docker compose up -d
docker compose ps
```

Expected containers: `litellm` and `litellm-db`.

Health check:

```bash
rtk curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:4000/health/liveliness
```

Expected output:

```text
200
```

Validate the mounted config without starting another server:

```bash
docker exec litellm litellm --config /app/config.yaml --validate_config
```

After editing `config.yaml`, restart the gateway:

```bash
docker compose restart litellm
```

Startup takes about 15 seconds. If health returns `000` immediately after restart, wait and check `docker logs litellm`.

## Model catalog

### Active models

| Group | Model IDs | Auth path |
| --- | --- | --- |
| xAI | `grok-4.20`, `grok-4.20-non-reasoning`, `grok-4.3`, `grok-4.7` | `use_xai_oauth: true` |
| Copilot Claude | `claude-copilot-haiku-5.5`, `claude-copilot-opus-5.5`, `claude-copilot-sonnet-5.5` | `litellm_credential_name: github-copilot` |
| Copilot GPT/Codex | `copilot-gpt-5.3-codex`, `copilot-gpt-6-luna`, `copilot-gpt-6.1-terra`, `copilot-gpt-6.2-astra`, `copilot-gpt-6.2-sol` | `litellm_credential_name: github-copilot` |
| Copilot other | `copilot-kimi-k3`, `copilot-mai-code-2`, `copilot-mai-code-2-flash` | `litellm_credential_name: github-copilot` |
| OpenCode Go | `go-beam-contributor`, `go-deepseek-v4-pro`, `go-deepseek-v4.1-flash`, `go-glm-5.3-flash`, `go-hy4`, `go-hy4-flash`, `go-iceman-contributor-free`, `go-kimi-k3.1-pro`, `go-longcat-2.5`, `go-mimo-v2.6-flash`, `go-muse-ember-1.1-free`, `go-muse-spark-1.3-contributor`, `go-qwen4-max`, `go-step-5`, `go-subq-savant-1.4-free` | `api_key: os.environ/OPENCODE_API_KEY` |

Total: 30 active models (15 original + 15 OpenCode Go).

### Hidden models

| Model ID | Reason |
| --- | --- |
| `claude-copilot-fable-5.2` | Dead upstream model. Kept in config for traceability. |
| `copilot-grok-4.7` | Dead upstream model. Kept in config for traceability. |

Both have `model_info.discoverable: false`. Visibility depends on the virtual key's `models` scope:

| Key scope | `/v1/models` | Call to hidden model |
| --- | --- | --- |
| Explicit 30-ID allowlist (Step 3) | 30 IDs; hidden models absent | `403` |
| `all-proxy-models` (currently installed key) | 30 IDs; hidden models listed | `400` from dead upstream, not blocked by key |

`discoverable: false` does not hide a model from a key scoped to `all-proxy-models`. The 30-ID/`403` expectations below apply only after recreating the key with the explicit allowlist.

## Routing and reliability

`config.yaml` sets:

```yaml
router_settings:
  num_retries: 2
  timeout: 300
  allowed_fails: 3
  cooldown_time: 30
  fallbacks:
    - copilot-gpt-6.2-sol:
        - claude-copilot-opus-5.5
        - grok-4.7
    - copilot-mai-code-2-flash:
        - grok-4.20-non-reasoning
    - copilot-gpt-5.3-codex:
        - copilot-gpt-6-luna
```

Meaning:

- `num_retries: 2`: retry a failed deployment twice before fallback.
- `timeout: 300`: per-request timeout in seconds.
- `allowed_fails: 3`: failures before a deployment is considered unhealthy.
- `cooldown_time: 30`: seconds before an unhealthy deployment is retried.
- Fallbacks use real model names. No aliases were added.

Known tradeoff: fallback from one Responses API provider to another can drop encrypted reasoning fields. This is accepted to keep coding sessions alive.

## Authentication model

### Master key

- Source: `LITELLM_MASTER_KEY` in `.env`.
- Scope: admin routes, key management, credential management, Admin UI.
- Never store it in OpenCode.

### Virtual key

- Alias: `Opencode`.
- Stored in OpenCode at `~/.local/share/opencode/auth.json` under the `litellm` provider.
- Length: 25 characters. Master key length: 51 characters. Do not confuse them.
- Current limits: `models` = 30 active IDs, no RPM/TPM cap, no expiry, no budget cap.
- Current LiteLLM user: `default_user_id`.

Inspect it safely with the master key:

```bash
set -a; . ./.env; set +a
rtk curl -s -G --data-urlencode "key=$VKEY" \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  http://127.0.0.1:4000/key/info
```

Set `VKEY` from the OpenCode auth store without printing it:

```bash
export VKEY=$(python3 -c "import json; print(json.load(open('/home/overlag/.local/share/opencode/auth.json'))['litellm']['key'])")
```

Update the allowlist or limits with `/key/update`. Use the 30 active model IDs from the catalog. Keep the same `user_id` so Copilot per-user connections still apply:

```bash
rtk curl -s -X POST \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"key":"'"$VKEY"'","models":["grok-4.20","grok-4.20-non-reasoning","grok-4.3","grok-4.7","claude-copilot-haiku-5.5","claude-copilot-opus-5.5","claude-copilot-sonnet-5.5","copilot-gpt-5.3-codex","copilot-gpt-6-luna","copilot-gpt-6.1-terra","copilot-gpt-6.2-astra","copilot-gpt-6.2-sol","copilot-kimi-k3","copilot-mai-code-2","copilot-mai-code-2-flash","go-beam-contributor","go-deepseek-v4-pro","go-deepseek-v4.1-flash","go-glm-5.3-flash","go-hy4","go-hy4-flash","go-iceman-contributor-free","go-kimi-k3.1-pro","go-longcat-2.5","go-mimo-v2.6-flash","go-muse-ember-1.1-free","go-muse-spark-1.3-contributor","go-qwen4-max","go-step-5","go-subq-savant-1.4-free"],"rpm_limit":null,"tpm_limit":null}' 
  http://127.0.0.1:4000/key/update
```

## xAI OAuth login

The gateway uses `use_xai_oauth: true` on every `xai/...` deployment. No `XAI_API_KEY` is needed.

Token location inside the container:

```text
/root/.config/litellm/xai_oauth/auth.json
```

On the host this is `./xai_oauth/auth.json`, mounted by Compose. Directory mode is `0700`; file mode is `0600`.

This image does not expose `litellm xai-oauth login`. Use the authenticator directly inside the container:

```bash
docker exec -it litellm python -c "from litellm.llms.xai.oauth import XAIOAuthAuthenticator; XAIOAuthAuthenticator().login()"
```

A browser opens to the xAI OIDC flow. The callback URL is:

```text
http://127.0.0.1:56121/callback
```

Port `56121` is already published by Compose. If the browser cannot open, print the URL instead:

```bash
docker exec -it litellm python -c "from litellm.llms.xai.oauth import XAIOAuthAuthenticator; XAIOAuthAuthenticator().login(no_browser=True)"
```

Force a fresh login:

```bash
docker exec -it litellm python -c "from litellm.llms.xai.oauth import XAIOAuthAuthenticator; XAIOAuthAuthenticator().login(force=True)"
```

Success looks like:

```text
xAI OAuth login successful. Credentials saved to <auth_file>.
Access token expires at <expires_at>.
```

Notes:

- Access tokens are refreshed automatically from the stored refresh token.
- A `401` after expiry does not trigger automatic replay. Re-run login if that happens.
- Optional env overrides: `XAI_OAUTH_TOKEN_DIR`, `XAI_OAUTH_AUTH_FILE`, `XAI_OAUTH_API_BASE`.
- OAuth uses PKCE with issuer `https://auth.x.ai` and scopes `openid profile email offline_access grok-cli:access api:access`.

## GitHub Copilot per-user OAuth login

Credential name used by this repo: `github-copilot`. Auth type: per-user GitHub OAuth. Provider: GitHub Copilot.

### Admin UI path

1. Open `http://127.0.0.1:56121`.
2. Go to **Models + Endpoints** → **LLM Credentials** → **Add Credential**.
3. Set:
   - Provider: `GitHub Copilot`
   - Credential Name: `github-copilot`
   - Auth Type: `Per-user GitHub OAuth`
   - GitHub host: leave empty for `github.com`
4. Save.
5. Go to **LLM Credentials** → **Your connections** → `github-copilot` → **Connect**.
6. Open `https://github.com/login/device`, enter the shown code, and approve with the account that has the Copilot seat.
7. Status becomes **Connected** with the GitHub login.

For GitHub Enterprise Cloud, use `SUBDOMAIN.ghe.com` as the host. GitHub Enterprise Server is not supported. Changing the host removes existing user connections.

### API alternative

Create the credential with the master key:

```bash
set -a; . ./.env; set +a
rtk curl -s -X POST http://127.0.0.1:4000/credentials \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"credential_name":"github-copilot","credential_values":{"github_copilot_auth_type":"per_user_oauth"},"credential_info":{"custom_llm_provider":"github_copilot"}}'
```

Start the device flow with the user's virtual key, not the master key:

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

Using the virtual key matters: the connection belongs to the LiteLLM user that key resolves to. Requests must come from that same user. This repo uses `default_user_id`.

`lite credentials connect <name>` appears in newer docs but is not present in this image. Use the UI or the endpoints above.

### Storage and endpoint requirement

- Each user's GitHub access token is encrypted in Postgres.
- No GitHub refresh token is stored.
- A short-lived Copilot token is cached in memory until 60 seconds before expiry.
- GPT and MAI Copilot models require `/v1/responses`. The chat-to-responses bridge loses `litellm_credential_name` and fails with:

```text
litellm.BadRequestError: github_copilot_auth_type per_user_oauth requires litellm_credential_name
```

Do not switch OpenCode to `/v1/chat/completions` for those models.

## OpenCode setup

Config file: `~/.config/opencode/opencode.json`.

Installed OpenCode 1.19.6 uses the legacy V1 shape: singular `provider`, `npm`, and `options`. The V2 `providers` + `settings` shape is ignored with this diagnostic:

```text
configuration compatibility diagnostic path=["providers"] kind=unsupported action="Omitted native setting that cannot be represented in V1"
```

Working shape:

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

`@ai-sdk/openai` is intentional because the gateway uses `/v1/responses`. Do not set `options.apiKey`; the credential comes from the auth store. The `go-*` entries in `provider.litellm.models` are the OpenCode Go models; select one with `litellm/go-kimi-k3.1-pro` or `/models`.

OpenCode `modalities` uses coarse values (`text`, `image`, `video`, `audio`, `pdf`), not MIME types. The 13 `go-*` entries configured in OpenCode map upstream MIME types to those values: 13 declare `text`, 10 `image`, 6 `video`, 2 `audio`, and 1 `pdf`. Declaring a modality does not make OpenCode send audio or video natively; attachments still go through tools. Direct `/v1/responses` calls can send video as a flat `input_file` part with `file_data`, `filename`, and `format`.

### OpenCode Go upstream

`config.yaml` exposes OpenCode Go through `custom_llm_provider: opencode_go` with base URL `https://opencode.ai/inference/go/v1`. Auth uses `OPENCODE_API_KEY` from `.env`; the installed value is a real `oc_sk_...` key. The old `sk-test` placeholder returns `401`. Keep `XAI_API_KEY` unset: `use_xai_oauth: true` handles Grok.

Gateway IDs use the `go-` prefix; upstream IDs drop it (`go-muse-spark-1.3-contributor` → `muse-spark-1.3-contributor`). The client must send `x-litellm-session-id: ses_litellm_go` in `provider.litellm.options.headers`. Do not set `session_id` in `config.yaml`; Anthropic and Google routes reject it. Use `/v1/responses` for all calls. Upstream exposes 13 active `go-*` models; both `config.yaml` and OpenCode config list those 13.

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

If OpenCode cached an old credential, restart the process. Then select a model with `/models` or run:

```bash
opencode run -m litellm/grok-4.20-non-reasoning "hello" --print-logs --log-level DEBUG
```

Expected log line:

```text
llm.runtime=ai-sdk llm.provider=litellm llm.model=grok-4.20-non-reasoning
```

## GitHub Copilot CLI setup

Copilot CLI 1.0.117 can use this gateway as a bring-your-own-key (BYOK) provider. Config lives in `~/.copilot/providers.json`. BYOK inference does not need GitHub sign-in and does not consume Copilot quota.

### Why two providers

`wireApi` is a provider-level setting, not a model-level one. The gateway exposes two wire formats:

| Wire format | Models | CLI provider |
| --- | --- | --- |
| `/v1/chat/completions` | 10 chat models | `copilot` |
| `/v1/responses` | 7 GPT/MAI Copilot models + 13 OpenCode Go models | `Copilot` |

Sending a Responses-only model to `/v1/chat/completions` fails with `litellm.BadRequestError: github_copilot_auth_type per_user_oauth requires litellm_credential_name`. The two provider names differ only by case; Copilot CLI accepts that and keeps both selection prefixes distinct.

### Config

Create `~/.copilot/providers.json` with mode `0600`. Replace `<LITELLM_KEY>` with a gateway key whose allowlist covers the models you want. Prefer a virtual key over the master key for daily use.

```json
{
  "providers": [
    {
      "name": "copilot",
      "type": "openai",
      "baseUrl": "http://127.0.0.1:4000/v1",
      "wireApi": "completions",
      "apiKey": "<LITELLM_KEY>"
    },
    {
      "name": "Copilot",
      "type": "openai",
      "baseUrl": "http://127.0.0.1:4000/v1",
      "wireApi": "responses",
      "apiKey": "<LITELLM_KEY>",
      "headers": { "x-litellm-session-id": "ses_litellm_go" }
    }
  ],
  "models": [
    {
      "id": "grok-4.20",
      "provider": "copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 1000000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "grok-4.20-non-reasoning",
      "provider": "copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 1000000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "grok-4.3",
      "provider": "copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 1000000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "grok-4.7",
      "provider": "copilot",
      "maxPromptTokens": 500000,
      "maxOutputTokens": 500000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "claude-copilot-fable-5.2",
      "provider": "copilot",
      "modelId": "claude-fable-5.2",
      "maxPromptTokens": 200000,
      "maxOutputTokens": 64000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "claude-copilot-haiku-5.5",
      "provider": "copilot",
      "modelId": "claude-haiku-5.5",
      "maxPromptTokens": 128000,
      "maxOutputTokens": 16000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "claude-copilot-opus-5.5",
      "provider": "copilot",
      "modelId": "claude-opus-5.5",
      "maxPromptTokens": 200000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "claude-copilot-sonnet-5.5",
      "provider": "copilot",
      "modelId": "claude-sonnet-5.5",
      "maxPromptTokens": 200000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-grok-4.7",
      "provider": "copilot",
      "maxPromptTokens": 500000,
      "maxOutputTokens": 500000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-kimi-k3",
      "provider": "copilot",
      "maxPromptTokens": 917504,
      "maxOutputTokens": 131072,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-gpt-5.3-codex",
      "provider": "Copilot",
      "maxPromptTokens": 128000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-gpt-6-luna",
      "provider": "Copilot",
      "maxPromptTokens": 922000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-gpt-6.1-terra",
      "provider": "Copilot",
      "maxPromptTokens": 922000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-gpt-6.2-astra",
      "provider": "Copilot",
      "maxPromptTokens": 922000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-gpt-6.2-sol",
      "provider": "Copilot",
      "maxPromptTokens": 922000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-mai-code-2",
      "provider": "Copilot",
      "maxPromptTokens": 128000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "copilot-mai-code-2-flash",
      "provider": "Copilot",
      "maxPromptTokens": 128000,
      "maxOutputTokens": 128000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-beam-contributor",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 131072,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-deepseek-v4-pro",
      "provider": "Copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 384000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-deepseek-v4.1-flash",
      "provider": "Copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 384000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-glm-5.3-flash",
      "provider": "Copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 131072,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-hy4",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 65536,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-hy4-flash",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 65536,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-kimi-k3.1-pro",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 1048576,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-iceman-contributor-free",
      "provider": "Copilot",
      "maxPromptTokens": 262144,
      "maxOutputTokens": 131072,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-longcat-2.5",
      "provider": "Copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 262144,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-mimo-v2.6-flash",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 131072,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-muse-spark-1.3-contributor",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 131072,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-qwen4-max",
      "provider": "Copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 262144,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-muse-ember-1.1-free",
      "provider": "Copilot",
      "maxPromptTokens": 1048576,
      "maxOutputTokens": 270000,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-step-5",
      "provider": "Copilot",
      "maxPromptTokens": 1000000,
      "maxOutputTokens": 65536,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    },
    {
      "id": "go-subq-savant-1.4-free",
      "provider": "Copilot",
      "maxPromptTokens": 4194304,
      "maxOutputTokens": 4194304,
      "capabilities": { "supports": { "toolCalls": true, "streaming": true } }
    }
  ]
}
```

Token limits come from `/v1/models`. Claude entries set `modelId` to canonical IDs (`claude-fable-5.2`, `claude-haiku-5.5`, `claude-opus-5.5`, `claude-sonnet-5.5`) so CLI token counting uses model-specific multipliers instead of the 1.0 fallback.

After editing the file, restart Copilot CLI. Select a model with `/model` or pass it directly:

```bash
copilot --model copilot/grok-4.3
copilot --model Copilot/copilot-gpt-6-luna
```

Smoke test both wire formats:

```bash
copilot -p "Reply with OK only" --model copilot/claude-copilot-haiku-5.5
copilot -p "Reply with OK only" --model Copilot/copilot-gpt-6-luna
copilot -p "Reply with OK only" --model Copilot/go-glm-5.3-flash
```

Expected: `OK` with no configuration error. Go models need the `x-litellm-session-id` header on the `Copilot` provider; without it the gateway returns `400 Request is missing x-opencode-session`.

### Key rotation and visibility

`apiKey` is stored as plain text. Keep the file at `0600`, never commit it, and never paste its value into chat or docs. Replace the key in **both** provider entries when rotating. To avoid storing the secret, use `apiKeyCommand` instead, for example `cat ~/.config/litellm/key`.

A master key sees all 32 deployments, including the two hidden ones. A virtual key with the explicit 30-ID allowlist sees 30; the installed `all-proxy-models` key sees all 32. Adding hidden IDs to `providers.json` does not override the gateway key's allowlist.

### Limitations

- BYOK models bypass GitHub auth and Copilot quota. Cloud agent, code review, remote sessions, and cloud sandboxes still use GitHub-hosted models.
- `claude-copilot-fable-5.2` and `copilot-grok-4.7` are dead upstream; keep them only for traceability.
- Grok models can return `402 personal-team-blocked:spending-limit` when xAI credits are exhausted. That is upstream, not a config error.
- Models must support tool calling and streaming; Copilot CLI errors otherwise.

## Usage examples

Responses API with the virtual key:

```bash
set -a; . ./.env; set +a
export VKEY=$(python3 -c "import json; print(json.load(open('/home/overlag/.local/share/opencode/auth.json'))['litellm']['key'])")
rtk curl -s -X POST http://127.0.0.1:4000/v1/responses \
  -H "Authorization: Bearer $VKEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"grok-4.20-non-reasoning","input":"say hi"}'
```

Expected: HTTP `200`, `"status": "completed"`, and text in `output[].content[].text`.

Blocked model check:

```bash
rtk curl -s -o /dev/null -w '%{http_code}\n' -X POST \
  http://127.0.0.1:4000/v1/responses \
  -H "Authorization: Bearer $VKEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"claude-copilot-fable-5.2","input":"hi"}'
```

Expected: `403` with the explicit 30-ID allowlist. With the installed `all-proxy-models` key the call passes the key check and returns `400` from the dead upstream Copilot deployment.

List models visible to the virtual key:

```bash
rtk curl -s -H "Authorization: Bearer $VKEY" http://127.0.0.1:4000/v1/models
```

Expected: 30 model IDs with the explicit 30-ID allowlist; neither hidden model appears. With the installed `all-proxy-models` key expect 32 IDs, including both hidden models.

## Spend tracking

Spend is written by LiteLLM to `LiteLLM_SpendLogs`. No custom success or failure callbacks are configured.

Query the table:

```bash
set -a; . ./.env; set +a
rtk docker exec -e PGPASSWORD="$POSTGRES_PASSWORD" litellm-db \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'SELECT count(*) AS total, max("startTime") AS last_start FROM "LiteLLM_SpendLogs";'
```

Per-key spend is also available through `/key/info`.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Health returns `000` after restart | Gateway still starting | Wait ~15s, then `docker logs litellm`. |
| `The requested model '...' is not available for this API key` | Model outside key allowlist | Update `/key/update` with the correct 15 IDs. |
| `Rate limit exceeded ... Limit type: tokens. Current limit: 200000, Remaining: 200000` | Single request estimate (`input` + `max_tokens`) exceeds the key TPM cap, not cumulative usage | Clear `tpm_limit` via `/key/update`, or start a new/compacted session. |
| `github_copilot_auth_type per_user_oauth requires litellm_credential_name` | Chat bridge used for GPT/MAI Copilot | Use `/v1/responses`. Keep `litellm_credential_name` on the deployment. |
| Copilot returns `401` | User connection expired or rejected | Reconnect in Admin UI → **Your connections**. |
| xAI returns `AuthenticationError` | OAuth token missing or expired | Re-run `XAIOAuthAuthenticator().login()` in the container. |
| OpenCode logs V2 `unsupported` diagnostic | V2 config used on 1.19.6 | Use singular `provider` + `npm` + `options`. |
| `No model is available for session` | No credential or model selected | Run `/connect`, then `/models`. |
| Duplicate skill warnings | Same skill installed in multiple dirs | Harmless. Ignore. |
| `Request is missing x-opencode-session` | No stable session ID reached the Go upstream | Keep `x-litellm-session-id: ses_litellm_go` in `~/.config/opencode/opencode.json`. Do not set `session_id` in `config.yaml`; Anthropic and Google routes reject it. |
| `Invalid credential` from OpenCode Go | `OPENCODE_API_KEY` is still the `sk-test` placeholder or is expired | Replace it in `.env` with the real `oc_sk_...` key, then `docker compose up -d --force-recreate litellm`. |
| Copilot CLI ignores `providers.json` edits | CLI caches config at startup | Restart Copilot CLI; validate JSON. |
| `No token count multiplier is known for Anthropic model` | Missing canonical `modelId` | Set `modelId` to the `claude-*` canonical ID. |
| Copilot CLI returns `402 personal-team-blocked:spending-limit` | xAI credits exhausted | Recharge or upgrade Grok. Not a gateway config issue. |
| Copilot CLI hidden model fails | Dead upstream deployment | Remove `claude-copilot-fable-5.2` / `copilot-grok-4.7` from the CLI config. |

## Known limitations

- GPT/MAI Copilot models do not work through `/v1/chat/completions`.
- Dead models remain in `config.yaml` but are hidden and blocked by the key.
- Cross-provider Responses fallback can drop encrypted reasoning.
- No model aliases. Use real model IDs.
- No RPM/TPM cap by default. A `tpm_limit=200000` cap rejected single requests whose estimated input + max_tokens exceeded 200000, even with an empty window. Clear or raise the cap if needed; upstream model context limits still apply.
- Guardrails skipped: require an external API key.
- Caching skipped: low hit rate with `previous_response_id`.
- Auto Router skipped: add-on not installed.
- MCP Gateway skipped: OpenCode already has its own MCP servers.
- Admin UI and gateway bind to `127.0.0.1` only.
- OpenCode Go deployments get session affinity from the `x-litellm-session-id: ses_litellm_go` header set in `~/.config/opencode/opencode.json`. No `session_id` in `config.yaml`: Anthropic and Google routes reject it. Routing and prompt caching are shared across sessions.
- `OPENCODE_API_KEY` was initially the placeholder `sk-test`. A real `oc_sk_...` key is now installed; replace it again if Go models return `401`.
- All 13 `go-*` deployments set `litellm_params.drop_params: true`. OpenCode sends `reasoning_effort` for reasoning models; `opencode_go` rejects it, so LiteLLM drops the unsupported parameter instead of returning `400`.
- Dead or unavailable Go models were removed after upstream sweeps returned `400`/`403`/`410` or the subscription disabled them. `config.yaml` now lists only the 13 models currently active upstream.
- OpenCode `modalities` are coarse enums, not MIME types. Upstream MIME types are mapped to `text`, `image`, `video`, `audio`, and `pdf`. Output is declared as `text` for every configured `go-*` entry; upstream `decision` and `embedding` outputs have no OpenCode equivalent and are not configured.
- Declaring `video` or `audio` in `opencode.json` does not make OpenCode 1.19.6 send those attachments natively. `opencode run -f` still routes them through tools. Direct `/v1/responses` calls can send video as a flat `input_file` part with `file_data`, `filename`, and `format`.
- Copilot CLI needs two providers because `wireApi` is provider-level, not model-level.
- Copilot CLI cloud features still use GitHub-hosted models; BYOK only covers local agent turns.

## Security notes

- Never print `.env`, `auth.json`, master key, virtual key, or OAuth tokens.
- Use `rtk curl` or shell variables so secrets stay out of command output.
- Master key is admin-only. OpenCode gets only the virtual key.
- `.env`, `postgres_data/`, and `xai_oauth/` are gitignored.
- xAI token file is `0600` inside a `0700` directory.
- Keep ports local unless you add TLS and authentication in front.

## References

- LiteLLM virtual keys: https://docs.litellm.ai/docs/proxy/virtual_keys
- LiteLLM load balancing and reliability: https://docs.litellm.ai/docs/proxy/load_balancing
- LiteLLM xAI provider: https://docs.litellm.ai/docs/providers/xai
- LiteLLM GitHub Copilot provider: https://docs.litellm.ai/docs/providers/github_copilot
- LiteLLM Responses API gate: https://github.com/BerriAI/litellm/pull/29747
- LiteLLM Copilot CLI connect: https://github.com/BerriAI/litellm/pull/50863
- OpenCode providers: https://opencode.ai/docs/providers/
- OpenCode CLI providers: https://opencode.ai/docs/cli/providers/
- OpenCode V1 migration notes: https://opencode.ai/docs/migrate-v1/
- LiteLLM OpenCode Go provider: https://docs.litellm.ai/docs/providers/opencode_go
- OpenCode Console Go: https://opencode.ai/docs/console/go/
- GitHub Copilot CLI BYOK: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-byok-models
- GitHub Copilot CLI config directory: https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference
