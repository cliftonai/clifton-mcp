# <img src="assets/logo-square.png" alt="Clifton" width="32" height="32" align="middle"> Clifton MCP

[![Build](https://github.com/cliftonai/clifton-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/cliftonai/clifton-mcp/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.3.0-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/cliftonai/clifton-mcp/pulls)

Clifton supports two MCP tools for markets and finance data. `clifton_search` returns structured records. `clifton_retrieve` returns ranked source documents. Your AI app writes the answer from those results and cites the source links they include.

![Clifton answering a financial research question in Claude](assets/demo.gif)


**Endpoint:** `https://ai.cliftonapi.com/v2/mcp`

## Documentation

- [Search guide](docs/clifton_search.md) for structured records and financial metrics.
- [Public scope catalog](docs/clifton_search.md#public-scope-catalog) for available datasets and operations.
- [Retrieve guide](docs/clifton_retrieve.md) for SEC filing passages and entity cards.

As of 2026-12-21, every organization gets the following ten released fields. The fiscal period ends and price snapshots use the window **2025-12-15 through 2026-12-14**, inclusive.

- Fiscal figures in `company-fundamentals/values` are `total_assets`, `total_current_assets`, `total_current_liabilities`, `cash_and_cash_equivalents`, and `stockholders_equity`.
- Price-dated snapshots in `company-fundamentals/values` are `market_cap` and `pb_ratio`.
- Current classification names `sector_name`, `industry_group_name`, and `industry_name` are available only in stock scans. They return 422 when requested from fundamentals `catalog` or `values`.

Accounts with full fundamentals access can use the broader catalog of 335 reported measures, plus calculated ratios. The reported measures cover income statements (88), balance sheets (64), cash flow (69), segments (5), debt detail (28), shares, dividends and leases (20), cover page and identity (19), banks (9), insurers (6), REITs (5), and equity changes and comprehensive income (22). The release can change. Call [`catalog`](docs/search/company-fundamentals.md#catalog-v1) to see the financial fields and periods for your account.

A released period can be requested for that field. Filing availability varies by company. Check `values` for the company and period, and read `null_reason` on any null result to see why the figure is missing.

## Upgrading from v1

MCP v2 is live and `/v1/mcp` is retired. The old endpoint now only returns an upgrade notice; it runs no tools.

- **Manual connections:** change the URL from `/v1/mcp` to `/v2/mcp`, reconnect, and refresh the tool list.
- **Claude Code plugin:** update `clifton-mcp` to 0.3.0 or later, then restart Claude Code or reconnect with `/mcp`.
- Do not add a second Clifton connection. Agent tools are gone in v2; existing agents and reports remain in the [Clifton console](https://console.cliftonapi.com).

[Release notes](CHANGELOG.md#030---2026-12-17).

## How answers work

Your AI app calls `clifton_search` or `clifton_retrieve`, reads the returned results, and writes the answer itself. It cites the source links the results include. Clifton MCP does not write the answer. [Protocol details](API.md#direct-public-data).

Chat answers written by Clifton, Data Vault files, and recurring agents are not MCP tools. Use them in the [Clifton console](https://console.cliftonapi.com) or through the direct Clifton API.

## Connect

### Claude Desktop, Claude Web, ChatGPT Web

Add a custom connector in Claude Desktop or Web. Use ChatGPT Web's custom-plugin setup where your account permits it; ChatGPT Desktop has not been verified. Use this server URL:

```text
https://ai.cliftonapi.com/v2/mcp
```

Sign in with your Clifton account. ChatGPT Web requires an eligible account and workspace permission. These are supported setups, but they have not been separately acceptance-tested on v2; Claude Code over OAuth has been tested end to end.

**Step-by-step setup for each host →** [INSTALL.md](INSTALL.md)

### Claude Code Plugin

```
/plugin marketplace add cliftonai/clifton-mcp
/plugin install clifton-mcp@clifton-mcp
```

On first use, Claude Code connects to Clifton over OAuth. No Client ID is required. Then ask:

> What were Apple’s total assets for its latest reported fiscal quarter within the released window?

The plugin adds a [`clifton-research` skill](plugins/clifton-mcp/skills/clifton-research/SKILL.md) that tells Claude to use `clifton_search` and `clifton_retrieve` and to cite the source links in the results.

### Cursor, Codex, Manual Claude Code

Use an API key from [console.cliftonapi.com](https://console.cliftonapi.com) and pass it as:

```text
X-API-Key: <your-api-key>
```

Config snippets live in [`examples/`](examples/).

## Tools

- [**`clifton_search`**](docs/clifton_search.md) returns structured records and figures.
- [**`clifton_retrieve`**](docs/clifton_retrieve.md) returns ranked filing passages and entity cards.

Skip `clifton_ask`, `clifton_get_response`, and the former Data Vault tools if your app still lists them. Reconnect Clifton to refresh the tool list. [Troubleshooting](TROUBLESHOOTING.md#a-retired-clifton-tool-still-appears).

MCP v2 does not expose agent tools. Manage recurring agents and reports in the [Clifton console](https://console.cliftonapi.com). [Agent-tool availability](AGENT-TOOLS.md).

Full tool reference, auth, and errors: [API.md](API.md).

For both tools, discover the contract at runtime: call with
`{"request_json":"{}"}` for public scopes, then with a returned scope in the
JSON string for request schemas, and build the query from that response.
The [public scope catalog](docs/clifton_search.md#public-scope-catalog) helps you choose an operation. Live discovery is authoritative for your account.
The selected tool's `request_json` instructions explain its request envelope.
These tools require an eligible organization account. Delivery is bounded at
45 seconds and 1 MiB for the complete encoded response. Use native pagination
where supported or a narrower request, and never automatically repeat an
unknown outcome. [Direct data reference](API.md#direct-public-data).

## Get an account

Sign up at [console.cliftonapi.com](https://console.cliftonapi.com) for an API key and trial. Learn more at [cliftonai.com](https://cliftonai.com).

## Docs

- [INSTALL.md](INSTALL.md) — per-host setup
- [API.md](API.md) — endpoint, auth, tools, errors
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — common connection/OAuth/tool issues
- [SUPPORT.md](SUPPORT.md) — how to get help
- [SECURITY.md](SECURITY.md) — vulnerability reporting
- [CHANGELOG.md](CHANGELOG.md) — changes to the tool surface

## Legal

[Privacy Policy](https://cliftonai.com/#/privacy) · [Terms of Service](https://cliftonai.com/#/terms)
