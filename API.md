# Clifton MCP — Developer Reference

Technical reference for connecting an MCP host to Clifton. Use this for Claude Code, Claude Desktop, Claude Web, Codex, Cursor, ChatGPT, or a custom MCP client.

> Looking for end-user setup ("paste this URL into Claude")? See [INSTALL.md](INSTALL.md).

---

## Endpoint

`https://ai.cliftonapi.com/v2/mcp`

This is the live MCP v2 endpoint. The former `/v1/mcp` endpoint is retired: `initialize` reports the server as `Clifton (upgrade required)` with instructions to switch to `/v2/mcp`, and every tool call returns `mcp_upgrade_required` with an `upgrade_url`. It runs no tools or models. To upgrade, change the connection URL to `/v2/mcp`, reconnect, and refresh tools; plugin users update `clifton-mcp` to 0.3.0 or later. See the [release notes](CHANGELOG.md#020---2026-11-19).

- **Transport:** Streamable HTTP (MCP `2025-06-18`; `2025-03-26` accepted for client back-compat).
- **Protocol:** JSON-RPC 2.0 single-request per POST. Batch arrays are **not** supported.
- **Region:** us-east-2.

Authenticated `tools/list` on the endpoint is authoritative for each caller.

---

## Authentication

Clifton accepts OAuth bearer tokens and API keys. Follow the per-host instructions in [INSTALL.md](INSTALL.md) for your app's setup.

### API key (Claude Code manual, Cursor, Codex)

Header: `X-API-Key: <your-api-key>`

API keys are organization-scoped; the org's existing chat-session entitlements apply. Issue keys from the [Clifton console](https://console.cliftonapi.com).

### OAuth 2.1 (Claude, ChatGPT, and Codex)

Standard OAuth 2.1 with PKCE. Clifton's authorization endpoints support Dynamic Client Registration, so MCP clients can register and exchange tokens without manual Client ID entry.

| Endpoint | URL |
|---|---|
| Protected-resource metadata | `https://ai.cliftonapi.com/.well-known/oauth-protected-resource/v2/mcp` (RFC 9728) |
| Authorization-server metadata | `https://ai.cliftonapi.com/.well-known/oauth-authorization-server` (RFC 8414) |
| Dynamic Client Registration | `POST https://ai.cliftonapi.com/oauth/register` (RFC 7591) |
| Authorize | `https://ai.cliftonapi.com/oauth/authorize` |
| Token | `https://ai.cliftonapi.com/oauth/token` |

Requested scopes are `openid`, `email`, and `profile`. Tokens are JWTs. Pass as `Authorization: Bearer <jwt>`. Audience is `client_id`; identity (`username`, `organization_id`) is resolved server-side from the user's profile.

PKCE-only (no client secrets). Refresh tokens are accepted at the token endpoint.

---

## Per-host setup

### Claude Code CLI

**Plugin (OAuth):**

```text
/plugin marketplace add cliftonai/clifton-mcp
/plugin install clifton-mcp@clifton-mcp
```

The plugin connects to `https://ai.cliftonapi.com/v2/mcp`. No API key is required; Claude Code registers through OAuth/DCR on first use.

**Or, manual with an API key:**

```bash
claude mcp add --transport http clifton https://ai.cliftonapi.com/v2/mcp \
  --header "X-API-Key: $CLIFTON_API_KEY"
```

### Claude Web / Claude Desktop (OAuth)

Add a **Custom Connector** with URL `https://ai.cliftonapi.com/v2/mcp`. Claude discovers the authorization server via the protected-resource metadata, registers itself via DCR, and runs the OAuth flow. The host opens Clifton sign-in when authorization is required.

> If you're using a Team workspace, Custom Connectors are managed under **Organization settings → Connectors**, not personal Customize. Only the org owner can add connectors for a Team.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "clifton": {
      "url": "https://ai.cliftonapi.com/v2/mcp",
      "headers": {
        "X-API-Key": "paste-your-key-here"
      }
    }
  }
}
```

### Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.clifton]
url = "https://ai.cliftonapi.com/v2/mcp"
http_headers = { "X-API-Key" = "paste-your-key-here" }
```

---

## Available tools

V2 serves two tools: `clifton_search` for structured records and `clifton_retrieve` for ranked source documents. A caller may see fewer because of access or rollout gates. The host app writes the answer from the returned results and cites the source links they include.

Chat, Data Vault, and recurring agents are not MCP tools. Use them in the [Clifton console](https://console.cliftonapi.com) or through the direct Clifton API. `clifton_ask` and the three Data Vault tools were removed from MCP on 2026-12-17. See the [release notes](CHANGELOG.md#030---2026-12-17).

A leftover `clifton_get_response` entry may still appear in `tools/list` until a coming server release. It has nothing to read. Do not call it.

### Direct public data

| Tool | Public endpoint |
| --- | --- |
| `clifton_search` | `/v3/search` |
| `clifton_retrieve` | `/v3/retrieve` |

Use `clifton_search` for explicit raw structured data through public
`POST /v3/search`, and `clifton_retrieve` for ranked document retrieval through
public `POST /v3/retrieve`. The host app writes any analysis or answer from
the returned results. Both direct tools require eligible organization access;
availability also depends on environment rollout.

Both accept one required field, `request_json`, a string containing the exact
native public request JSON (at most 256 KiB UTF-8). Keep numeric literals in
that string unchanged. Authentication supplies identity and payer; these are
not request fields.

Discover the current native contract through the same selected tool:

1. Send `{"request_json":"{}"}` to discover public scopes.
2. Choose a returned scope and send
   `{"request_json":"{\"scope\":\"<returned scope>\"}"}` to discover its request schemas.
3. Build the native query from those schemas and send its JSON as `request_json`.

Apply the selected tool's request protocol:

- `clifton_search`: put the selected public scope and the entry's `version`
  at the root. Build `request` with its selector from the entry's `type`
  metadata and the remaining fields described by `entry.request`.
- `clifton_retrieve`: `entry.request` describes the complete root JSON body.

The endpoint determines the verb. Selector values and field definitions come
from API discovery; fill those fields with the values requested by the user.

There is no MCP copy of the scope, schema, operation or filter catalog.
Pagination uses only the native controls shown by the returned schema. MCP
does not create cursors, fetch another page automatically or assume every
operation supports pagination.

A public response exposes `http_status`, `content_type`, and `response_json`
in `structuredContent`, with optional `retry_after` and `discovery:true`.
`response_json` is the complete native JSON string. The first text block is
that same exact JSON; the second is JSON status metadata for hosts that expose
only content. It does not duplicate `response_json`.

A pure original empty or scope-only probe that returns public
`422 invalid_input` with nonempty scope/schema education is successful MCP
discovery: `isError:false`, `http_status:422`, `discovery:true`. That result is
schema education, not query data. Ordinary query data requires 2xx, no discovery
flag and a complete valid body. Actual query validation, access/rate refusals
and service failures remain errors, even if they contain help text.

The complete encoded JSON-RPC response or SSE message must fit within 1 MiB,
including framing, metadata and both body copies. Actual errors have an 8 KiB
aggregate text limit. Overflow replaces the whole result with an explicit
error; JSON is never silently truncated. A host may put a large successful
result in a file: retrieve the complete file or narrow the request using the
native schema's controls. The server limit is not a promise that every host
shows the result inline.

Delivery ends within 45 seconds of native entry, including authentication and
setup. An already dispatched operation remains retained through its original
completion/accounting. An unknown outcome must not be automatically retried.
These calls have no saved job/session/message handle and are not polled.
Public search has no metered debit; retrieve uses the
existing admission and debits its actual provider cost once.

---

## Execution and limits

- Delivery ends within 45 seconds, and the complete encoded response must fit within 1 MiB. See [Direct public data](#direct-public-data).
- Do not automatically retry a call whose outcome is unknown.
- JSON-RPC batch arrays are not supported.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `401 Unauthorized` immediately on any RPC | Missing or wrong `X-API-Key` / `Authorization` header. | Verify the key is current; for OAuth, complete the auth flow before issuing tool calls. |
| `mcp_upgrade_required` from the old endpoint | The connection uses the retired `/v1/mcp`. | Update it to `https://ai.cliftonapi.com/v2/mcp`, then reconnect and refresh tools. Plugin users update `clifton-mcp` to 0.3.0 or later. |
| The host shows or calls `clifton_ask` or a Vault tool | The host cached an older tool list. These tools were removed from MCP. | Reconnect and refresh tools. Plugin users update `clifton-mcp` to 0.3.0. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md). |
| Tool not found on `tools/call` (`METHOD_NOT_FOUND`) | Tool not in the currently-enabled set. | Confirm via `tools/list`; only currently-enabled tools respond. |
| OAuth completes but `tools/call` returns 401 | The access token's identity claim could not be resolved. | Re-run sign-in; if persistent, contact support with the trace details. |
| `Automatic client registration isn't supported` in Claude Web | Client tried DCR against the wrong endpoint. | Use `https://ai.cliftonapi.com/v2/mcp`; its DCR shim handles registration. |
| Connector "redirect_mismatch" during OAuth | The sign-in callback was rejected. | Reconnect Clifton. If it persists, contact support with your app name and the error text. |

For unresolved issues, include the `X-Request-Id` from the failing response and the host you were using.

---

## Further reading

- OAuth protected-resource metadata: `https://ai.cliftonapi.com/.well-known/oauth-protected-resource/v2/mcp`
- Customer setup walkthrough: [INSTALL.md](INSTALL.md)
- Common host issues: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
