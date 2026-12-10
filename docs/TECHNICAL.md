# Technical details

How the AI Gateway Models extension works under the hood. For installation and
everyday usage, see the [README](../README.md).

## Overview

| | |
| --- | --- |
| **Sign-in** | Databricks account OAuth (authorization code + PKCE) straight from VS Code. The refresh token goes into VS Code's `SecretStorage`; access tokens are minted on demand and never written to disk. |
| **Workspace** | Lists the workspaces your login can see, keeps the ones whose name matches `aiGateway.workspaceFilter` (default `costcenter`), and asks which to use when there is more than one. |
| **Models** | Discovered live from the workspace gateway. Nothing is hard-coded, so a newly enabled model shows up without an extension update. Models that support the 1M context window also get a second **(1M context)** entry. Only Anthropic Claude models are surfaced; anything else the gateway reports is dropped. |
| **VS Code chat** | Registers an `ai-gateway` model provider, so the Claude models appear in the chat model picker and are available to any extension through `vscode.lm`. |
| **Claude Code** | Points `ANTHROPIC_BASE_URL` at the gateway and installs an `apiKeyHelper` that keeps the hourly token fresh. |
| **Authentication provider** | The credential is registered as the `ai-gateway` authentication provider. Other extensions can request it through `vscode.authentication.getSession('ai-gateway', …)`; VS Code prompts for consent per extension before handing it over. |
| **Agents window** | The manifest declares `capabilities.agentsWindow.supported`, so the extension runs in the VS Code Agents window. That window has no status bar, so the status item is not shown there; the commands still work. |

## Architecture

```
VS Code chat ──▶ LanguageModelChatProvider ──▶ https://<workspace>/ai-gateway/anthropic/v1/messages
                         │
Claude Code  ──▶ apiKeyHelper ──▶ 127.0.0.1 token service ──▶ AuthManager ──▶ Databricks OAuth
```

The gateway speaks the **native Anthropic Messages wire format**, so requests go
through the official `@anthropic-ai/sdk` with `baseURL` pointed at the gateway and
the Databricks OAuth token as the bearer credential. There is no translation
through an OpenAI-compatible shim and no local proxy in the request path.

One account-level token covers everything: the same token lists the account's
workspaces *and* authenticates against each workspace's gateway. That is why
sign-in is a single browser round trip rather than one per workspace.

## Tokens

- The refresh token lives in VS Code `SecretStorage` (OS keychain).
- Access tokens are held in memory, renewed ~2 minutes before expiry, and shared
  across concurrent chat requests so a fan-out does not trigger parallel refreshes.
- A `401` mid-request triggers exactly one retry with a freshly minted token.
- Claude Code runs outside the extension host and so cannot read `SecretStorage`.
  It gets tokens from a loopback service bound to `127.0.0.1`, gated on a
  per-session shared secret. The token is never written to disk.

## What it writes

| Path | Contents |
| --- | --- |
| `~/.claude/settings.json` | Adds `apiKeyHelper` and `env` keys: `ANTHROPIC_BASE_URL`, `CLAUDE_CODE_API_KEY_HELPER_TTL_MS`, `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, and an `ANTHROPIC_DEFAULT_*_MODEL` pin for each model family the gateway reports. Everything else is preserved, and the file is backed up to `settings.json.ai-gateway.bak` first. A file that is present but unparseable aborts the write instead of being replaced. |
| Extension global storage | The `apiKeyHelper` script, created user-only (`0700`). |

`Sign Out` removes those keys again and leaves the rest of the file untouched.

### Model pins

Claude Code's own `opus`/`sonnet`/`haiku`/`fable` aliases move to newer model
names on Claude Code's release schedule, independent of what a given gateway has
rolled out. Without a pin, Claude Code sends whatever name the alias currently
resolves to, which a gateway that hasn't caught up rejects with a 403 such as
`'claude-sonnet-5-5' is no longer available`. Pinning each `ANTHROPIC_DEFAULT_*_MODEL`
to the strongest version the gateway's `/v1/models` actually reports keeps Claude
Code on an id the gateway accepts. The pins are refreshed every time the
extension writes the Claude Code settings, so a newly rolled-out model is picked
up automatically; `AI Gateway: Configure Claude Code` re-applies them
on demand.

## Token limits

`/v1/models` reports `max_input_tokens` and `max_tokens` as `0` for every model,
and the gateway has no `count_tokens` endpoint, so the real limits are measured
by asking for something impossible and reading the refusal:

```
max_tokens: 9000000 > 128000, which is the maximum allowed number of output tokens
prompt is too long: 1200000 tokens > 1000000 maximum
```

Both probes are rejected during validation, so no inference runs and no tokens
are billed. The limits genuinely vary — on the workspace this was developed
against, Opus 5.x and Sonnet 4.6+ serve a 1,000,000-token window with a 128,000
output cap, while Opus 4.5 and Haiku 4.5 serve 200,000 and 64,000 — which is why
they are measured rather than declared.

The output cap costs ~100 bytes to read, but the context probe has to upload
~1.1 MB to overshoot a 1M window. Models are therefore grouped by their output
cap and one context probe is shared per group, which on the workspace this was
developed against turns 11 large uploads into 2 — 3.4 MB rather than 12.6 MB,
with identical results.

Results are remembered in the extension's global state, keyed by workspace and
model id. A first sign-in measures; later ones spend nothing, and a model
Databricks adds later is measured on its own. Use **Re-measure token limits** in
the status menu to discard them and measure again.

A model whose refusal cannot be parsed falls back to the `aiGateway.maxInputTokens`
and `aiGateway.maxOutputTokens` settings and is retried after a day rather than
on every launch.

## Thinking effort

The same probing reads how each model expects thinking to be controlled, which
the gateway also refuses to advertise. Two incompatible shapes are served, and
sending the wrong one is rejected:

| Thinking API | Models (on the workspace this was developed against) |
| --- | --- |
| `thinking: {type: "adaptive"}` + `output_config.effort` | Opus 4.7, 4.8, 5, 5.5; Sonnet 5, 5.5 |
| `thinking: {type: "enabled"}` + `budget_tokens` | Opus 4.5, 4.6; Sonnet 4.5, 4.6; Haiku 4.5 |

For the adaptive models, the accepted effort levels are read from the gateway
(`low`, `medium`, `high`, `xhigh`, `max`) and offered as a **Thinking Effort**
dropdown on the model in the chat model picker. Effort measurably changes how
much the model thinks — on a trivial arithmetic prompt, `low` spent 32 thinking
tokens and `max` spent 116.

The dropdown relies on `configurationSchema`, which is still a proposed VS Code
API. A host that does not support it ignores the property, and requests are then
sent without an explicit effort so the gateway applies its own default.

Budget-style models are sent no thinking parameters at all: they already think
by default, and `budget_tokens` would only cap what they do anyway.

## Copilot harness and Local harness deprecation

VS Code 1.146 deprecated the Local agent harness; it is removed in February
2027 ([release notes](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness),
[migration guide](https://code.visualstudio.com/docs/agents/run/move-to-copilot)).
The Copilot harness runs in the Agent Host process. VS Code treats every model
from a non-Copilot extension as BYOK and reaches it through a renderer bridge
and a loopback proxy, but that bridge is only wired to a local Agent Host.
Since 1.150, built-in BYOK providers with public HTTPS endpoints can reach
remote Agent Hosts directly behind the experimental
`chat.agentHost.byokModels.directEndpoints.enabled` setting
([release notes](https://code.visualstudio.com/updates/v1_150), microsoft/vscode#349506);
extension providers like this one still cannot.

| Window | Copilot harness | Local harness (until Feb 2027) |
| --- | --- | --- |
| Local | Works, streamed since 1.147; cancel does not reach the provider | Works |
| Remote (SSH, WSL, Dev Container, tunnel) | Not available, **Add Models** is disabled | Works |

The intended long-term path is model provider plugins owned by the Agent Host,
not `vscode.lm.registerLanguageModelChatProvider`. That fits this extension
poorly: sign-in is client-side Databricks OAuth, the gateway may only be
reachable from the client, and the provider adapts requests rather than
forwarding them.

Tracked upstream (status as of 2026-12-10):

| Ticket | Status | Topic |
| --- | --- | --- |
| [microsoft/vscode#348630](https://github.com/microsoft/vscode/issues/348630) | Open | Extension-contributed models missing from the remote Copilot harness; blocks Local harness removal. Matches this extension's case; still reproduced on 1.150. |
| [microsoft/vscode#351681](https://github.com/microsoft/vscode/pull/351681) | Open PR | Keeps the remote Copilot warning when extension-provided models are unavailable, instead of hiding it once any direct BYOK endpoint is served. |
| [microsoft/vscode#340335](https://github.com/microsoft/vscode/issues/340335) | Open | BYOK in the Copilot harness; proposes model provider plugins in the Agent Host. |
| [microsoft/vscode#340342](https://github.com/microsoft/vscode/issues/340342) | Open | Meta issue for BYOK across all Agent Host harnesses. |
| [microsoft/vscode#340086](https://github.com/microsoft/vscode/issues/340086) | Open | BYOK support matrix per harness and remote type; lists Copilot harness as unsupported in every remote. |
| [microsoft/vscode#332085](https://github.com/microsoft/vscode/issues/332085) | Open (Backlog) | BYOK in remote Copilot sessions; maintainers aim to land it before Local harness removal. #349506 covers its built-in provider case. |
| [microsoft/vscode#349506](https://github.com/microsoft/vscode/pull/349506) | Merged, 1.150 | Agent Hosts call built-in BYOK provider endpoints directly, including remote hosts (experimental `chat.agentHost.byokModels.directEndpoints.enabled`; public HTTPS endpoints only). Third-party `vscode.lm` providers like this one stay on the bridge. |
| [microsoft/vscode#346352](https://github.com/microsoft/vscode/pull/346352) | Closed, superseded by #349506 | Community PR adding a BYOK bridge for remote Agent Hosts. |
| [microsoft/vscode#341851](https://github.com/microsoft/vscode/pull/341851) | Merged, 1.147 | Streams BYOK responses in Agent Host sessions instead of buffering them. |
| [microsoft/vscode#340983](https://github.com/microsoft/vscode/issues/340983) | Open | BYOK responses buffered and cancel not reaching the provider; streaming fixed by #341851, cancel still open. |
| [microsoft/vscode#341799](https://github.com/microsoft/vscode/pull/341799) | Open PR | Propagates cancellation to BYOK providers in Agent Host sessions. |
| [microsoft/vscode#351289](https://github.com/microsoft/vscode/issues/351289) | Open | The BYOK proxy turns extension provider errors into 502, so the runtime retries non-retryable errors such as context overflow 5 times. |
| [microsoft/vscode#348116](https://github.com/microsoft/vscode/pull/348116) | Open PR | With `HTTP(S)_PROXY` set, the runtime sends BYOK loopback requests to the corporate proxy and they fail. |
| [microsoft/vscode#351405](https://github.com/microsoft/vscode/issues/351405) | Open | Same failure with a PAC-only system proxy: every BYOK turn fails with `400 Bad Request`. |
| [microsoft/vscode#343420](https://github.com/microsoft/vscode/pull/343420) | Merged, 1.144 | Disabled **Add Models** in the remote Copilot harness. |
| [microsoft/vscode#346693](https://github.com/microsoft/vscode/issues/346693) | Open | A model from a UI-host provider can't be resolved in a remote window. |
| [microsoft/vscode#344497](https://github.com/microsoft/vscode/pull/344497) | Open PR | Fixes language model requests when provider and consumer run in different extension hosts, such as a UI provider in a Remote-SSH window. |
| [microsoft/vscode#347616](https://github.com/microsoft/vscode/issues/347616) | Open | Request to keep the Local harness as an optional extension. |

Until remote support lands, Claude Code is the remote-window path that does not
depend on the Local harness.

## Relationship to the setup scripts

This extension is a **self-contained alternative** to the platform setup scripts
for the VS Code case. It implements Databricks OAuth directly instead of driving
`databricks auth login` and `ug configure`.

Two consequences worth knowing:

- It does **not** apply Unity Gateway's machine-wide managed Claude settings
  (`/etc/claude-code/managed-settings.json`) or its live validation step. If your
  environment depends on those, run the platform script as well.
- It writes only the user-level Claude settings file, so it never needs sudo.

The scripts remain the path for Claude Desktop, Zed, and the other agents `ug`
supports.

## Development

Build and install from source:

```bash
npm install
npm run package
code --install-extension aigw-models.vsix
```

Day-to-day:

```bash
npm install
npm run typecheck     # tsc --noEmit
npm run test          # typecheck + unit tests
npm run watch         # rebuild on change, then F5 in VS Code
```

`npm run test:live` exercises the real gateway — streaming, tool-call
reassembly, a `tool_result` round trip, and 401 handling. It takes the token on
stdin so the credential never lands in the process list or on disk:

```bash
ug auth-token --host "$WORKSPACE" --profile "$PROFILE" \
  | node test/live-gateway.mjs "$WORKSPACE"
```
