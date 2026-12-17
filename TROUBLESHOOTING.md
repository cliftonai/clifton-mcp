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

Your host cached an older copy of Clifton's tool list, or the tool is not enabled for your account. V2 has two tools: `clifton_search` and `clifton_retrieve`. A stale cache may still offer removed chat, Vault, or agent tools. **Reconnect Clifton to refresh the tool list:**

- **Claude Code:** run `/mcp`, reconnect Clifton — or restart Claude Code. (Plugin install: `/plugin uninstall clifton-mcp@clifton-mcp` then re-install also forces a clean fetch.)
- **Claude Web / Desktop:** open **Connectors**, toggle Clifton **off and on** (or remove and re-add it). Restarting the app alone is **not** enough — the tool list is tied to the connector, not the app session.
- **Cursor:** restart Cursor, or toggle the Clifton server off/on in **Settings → MCP**.
- **Codex:** restart Codex.

A plain reconnect re-fetches the current tool list on the next session. If the stale option still appears after reconnecting, remove and re-add the server.

### Your host still shows or calls `clifton_ask` or the Vault tools

`clifton_ask`, `clifton_list_vault_files`, `clifton_get_vault_file`, and `clifton_upload_vault_file` were removed from MCP on 2026-12-17. Your host is using a cached tool list. Reconnect Clifton with the steps above to refresh it. Claude Code plugin users also update `clifton-mcp` to 0.3.0, because earlier plugin versions tell Claude to call `clifton_ask`.

Chat, Data Vault, and recurring agents are still available in the [Clifton console](https://console.cliftonapi.com) and the direct Clifton API.

If `clifton_get_response` still appears in the tool list, do not use it. It has nothing to read and goes away in a coming server release.

### A data result appears clipped

The 1 MiB response limit governs what Clifton sends. Your host may show its model a smaller preview, even when its client log contains the complete result. Increasing a client output setting does not guarantee complete model input.

If the host reports a complete result-file path, read that file and verify the whole JSON. Otherwise, use the API-discovered page/limit controls to request a smaller result, or use the REST API for larger data. Do not treat a preview as the full data. [Direct data reference](API.md#direct-public-data).

### Something else

Email `support@cliftonai.com` with `[MCP]` in the subject. Include the host, the question, and the `request_id` from the response if one was shown.
