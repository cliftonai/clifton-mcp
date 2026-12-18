# Troubleshooting

Checks for common MCP setup failures. For protocol-level errors, see the **Troubleshooting** table in [API.md](API.md).

## Quick answers

### "Couldn't register with the sign-in service"

The OAuth sign-in handshake between the host and Clifton didn't complete. Confirm that the connector URL is `https://ai.cliftonapi.com/v2/mcp`. Authenticate again — this is sometimes transient. If it persists, it's more likely a Clifton-side issue than your setup: contact [support](SUPPORT.md) with the host you're using and the reference id shown in the error (e.g. `ofid_…`).

### OAuth sign-in does not complete

Confirm the server URL is `https://ai.cliftonapi.com/v2/mcp`, then reauthenticate the existing connection. Complete sign-in in the browser and return to your app.

For Claude Code, use `/mcp` to authenticate. For Codex CLI, run `codex mcp login clifton`. If the error persists, contact [support](SUPPORT.md) with your app name and the error text. Do not send credentials or the full sign-in URL.

### Tool call returns `401 Unauthorized`

The API key is invalid, or the OAuth session expired. Create a new key in the [Clifton console](https://console.cliftonapi.com), or re-authenticate through the host's MCP connection flow.

### The connection says an upgrade is required

The connection still points at the retired `/v1/mcp` endpoint, which now only returns `mcp_upgrade_required` and runs no tools. Change its URL to `https://ai.cliftonapi.com/v2/mcp`, then reconnect and refresh its tools. Plugin users should update `clifton-mcp` to 0.3.0 or later and restart or reconnect it. Do not add duplicate Clifton connections.

### Your host shows fewer or older Clifton tools than expected, or rejects a tool argument

Your host may have cached an older tool list. Account access can also limit the tools you see. Reconnect Clifton to refresh the tool list.

- **Claude Code:** run `/mcp`, reconnect Clifton — or restart Claude Code. (Plugin install: `/plugin uninstall clifton-mcp@clifton-mcp` then re-install also forces a clean fetch.)
- **Claude Web / Desktop:** open **Connectors**, toggle Clifton **off and on** (or remove and re-add it). Restarting the app alone is **not** enough — the tool list is tied to the connector, not the app session.
- **Cursor:** restart Cursor, or toggle the Clifton server off/on in **Settings → MCP**.
- **Codex:** restart Codex.

A plain reconnect re-fetches the current tool list on the next session. If the stale option still appears after reconnecting, remove and re-add the server.

### A retired Clifton tool still appears

Use only `clifton_search` and `clifton_retrieve`. Older server versions and cached tool lists can still show `clifton_ask`, `clifton_get_response`, or retired Vault and agent tools. Skip those entries and reconnect Clifton using the steps above. Claude Code plugin users should update `clifton-mcp` to 0.3.0 or later, then reconnect.

Use the [Clifton console](https://console.cliftonapi.com) or direct Clifton API for chat, Data Vault, and recurring agents.

### A data result appears clipped

The 1 MiB response limit governs what Clifton sends. Your host may show its model a smaller preview, even when its client log contains the complete result. Increasing a client output setting does not guarantee complete model input.

If the host reports a complete result-file path, read that file and verify the whole JSON. Otherwise, use the API-discovered page/limit controls to request a smaller result, or use the REST API for larger data. Do not treat a preview as the full data. [Direct data reference](API.md#direct-public-data).

### Something else

Email `support@cliftonai.com` with `[MCP]` in the subject. Include the host, the question, and the `request_id` from the response if one was shown.
