---
name: clifton-research
description: Use Clifton for markets and finance questions that need structured financial records or ranked source documents about public companies, securities, or financial figures. Calls clifton_search and clifton_retrieve on the bundled clifton MCP server, then answers from the returned results and cites their source links. Also use for Clifton chat, Data Vault file, agent, or report requests to direct the user to the console.
---

# Clifton data search and retrieval

For a markets or finance question about a public company, security, or financial figure, get the data from the bundled `clifton` MCP server before answering. Use `clifton_search` for structured records and `clifton_retrieve` for ranked source documents. Then write the answer yourself from the returned results and cite the source links they include.

The tools' parameters, response shapes, and error codes live in [API.md](https://github.com/cliftonai/clifton-mcp/blob/main/API.md). Refer there instead of duplicating the server contract.

## When to engage

Use Clifton when the question involves:

- **Structured financial records** about a public company, security, or market. Use `clifton_search`.
- **Source documents** that support a financial question. Use `clifton_retrieve`.
- **Comparisons and calculations** across companies or periods. Fetch the records, then do the comparison or calculation yourself.

The scopes each tool returns at discovery define what data is available. Do not assume a scope exists before you discover it. If no returned scope fits the question, tell the user that Clifton has no matching data.

## When NOT to engage

- The question is not about markets or finance, such as general knowledge or coding. Use the host's own tools.
- It needs the internal financials of a private company with no public disclosures.
- The user explicitly said not to use Clifton, or asked for a specific other source.

## Direct data

Both tools take one `request_json` string. Call first with `{"request_json":"{}"}` to discover scopes, then with a returned scope to discover its schemas, then send the query built from that schema. Never automatically repeat a call whose outcome is unknown.

A discovery result (`discovery:true`) is schema information, not query data. Query data requires a 2xx `http_status` and no discovery flag.

## Writing the answer

1. Answer only from the records and documents Clifton returned.
2. Cite the source links included in the results next to the figures they support.
3. If a figure has no source link in the result, say so. Do not invent a citation.
4. If Clifton returned nothing, say that Clifton returned nothing. Do not answer financial figures from memory.
5. If a call's outcome is unknown, report that to the user. Do not repeat the call automatically.

## Removed tools

`clifton_ask`, `clifton_list_vault_files`, `clifton_get_vault_file`, and `clifton_upload_vault_file` are no longer MCP tools. Do not call them, even if a cached tool list still shows them. `clifton_get_response` may still appear in the tool list. It has nothing to read. Do not call it.

For file analysis, Data Vault files, or a full research answer written by Clifton, direct the user to the [Clifton console](https://console.cliftonapi.com).

## Recurring agents

MCP v2 has no agent tools. Use the [Clifton console](https://console.cliftonapi.com) for recurring agents and reports; existing agents and reports remain there. Do not invoke agent-management or agent-report tools from a cached older connection.

## Connection

The `clifton` MCP server connects over OAuth on first use. No API key is required for the plugin path. If a tool call reports that the server is not connected, tell the user to run `/mcp` and complete Clifton sign-in. If a tool reports `mcp_upgrade_required`, the connection still points at the retired v1 endpoint: tell the user to update the `clifton-mcp` plugin to 0.3.0 or later and restart or reconnect.
