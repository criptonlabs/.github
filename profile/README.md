<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/criptonlabs/.github/main/profile/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/criptonlabs/.github/main/profile/assets/banner-light.svg">
  <img alt="Criptonlabs: XRP Ledger and Solana data that tells you how old it is. GET api.criptonlabs.com/v1/xrpl/ledger/latest with its freshness receipt." src="https://raw.githubusercontent.com/criptonlabs/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="https://api.criptonlabs.com/docs"><img alt="API docs" src="https://img.shields.io/badge/API_docs-0B1220?style=flat-square"></a>
  <a href="https://api.criptonlabs.com/openapi.json"><img alt="OpenAPI 3.1" src="https://img.shields.io/badge/OpenAPI-3.1-2DD4BF?style=flat-square&labelColor=0B1220"></a>
  <a href="https://api.criptonlabs.com/docs/guides/mcp-quickstart.md"><img alt="MCP: Streamable HTTP" src="https://img.shields.io/badge/MCP-Streamable_HTTP-2DD4BF?style=flat-square&labelColor=0B1220"></a>
  <a href="https://api.criptonlabs.com/.well-known/agent-card.json"><img alt="A2A 1.0" src="https://img.shields.io/badge/A2A-1.0-2DD4BF?style=flat-square&labelColor=0B1220"></a>
  <a href="https://api.criptonlabs.com/llms.txt"><img alt="llms.txt" src="https://img.shields.io/badge/llms.txt-available-2DD4BF?style=flat-square&labelColor=0B1220"></a>
  <a href="https://api.criptonlabs.com/status"><img alt="Status" src="https://img.shields.io/badge/status-live_dashboard-2DD4BF?style=flat-square&labelColor=0B1220"></a>
</p>

**Criptonlabs builds read APIs for the XRP Ledger and Solana**, for developers and for the AI agents they ship. Every response is predictable JSON that states how fresh its data is, so your code and your agents never have to guess.

## Criptonlabs Agent APIs

One API at **`https://api.criptonlabs.com`**, three ways in. REST, stateless MCP and A2A return the same JSON.

<table>
  <tr>
    <th align="left" width="50%">XRP Ledger</th>
    <th align="left" width="50%">Solana</th>
  </tr>
  <tr valign="top">
    <td>
      Fees, ledgers, order books, slippage and AMM pools<br>
      Market metrics: pressure, peg, FX basis, arbitrage, liquidity stress<br>
      Accounts, trust lines, offers, escrows and payment paths<br>
      Pre-payment checks and settled payment verification<br>
      Issued assets, MPT issuances and canonical stablecoins
    </td>
    <td>
      Latest finalized slot and network health<br>
      Token verdicts: is this mint safe to hold or receive<br>
      Transfer and fee readiness before you send<br>
      Wallet token hygiene and address kind<br>
      Canonical stablecoins and payment verification
    </td>
  </tr>
</table>

## Every answer states its freshness

Each response carries a `meta` object. Read it before you act on the data.

```jsonc
// GET https://api.criptonlabs.com/v1/xrpl/ledger/latest
{
  "ledger_index": 100234566,
  "close_time": "2026-10-06T12:00:01.000Z",
  "ledger_hash": "A1B2C3D4E5F60718293A4B5C6D7E8F90A1B2C3D4E5F60718293A4B5C6D7E8F90",
  "close_age_seconds": 2,
  "meta": {
    "ledger_index": 100234566,
    "as_of": "2026-10-06T12:00:03.000Z", // when the data was read
    "age_seconds": 0,                    // how old it is now
    "cache": "miss",                     // hit, miss or stale
    "stale": false                       // true only when an old value answered
  }
}
```

When every upstream node fails, the API answers with the last good value and `stale: true`. Past its maximum age, it answers `503` instead of old data.

## Try it

```bash
curl https://api.criptonlabs.com/v1/xrpl/ledger/latest
```

> [!TIP]
> The free tier needs no API key and no account. Start calling it now.

## Connect your agent

```bash
claude mcp add --transport http agent-apis https://api.criptonlabs.com/mcp
```

Every REST endpoint is also an MCP tool. Use `/mcp/xrpl` or `/mcp/solana` to load a single network.

<details>
<summary><b>Cursor</b> (<code>.cursor/mcp.json</code>)</summary>

```json
{
  "mcpServers": {
    "agent-apis": {
      "url": "https://api.criptonlabs.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b> (<code>.vscode/mcp.json</code>)</summary>

```json
{
  "servers": {
    "agent-apis": {
      "type": "http",
      "url": "https://api.criptonlabs.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Claude Code</b> (<code>.mcp.json</code>)</summary>

```json
{
  "mcpServers": {
    "agent-apis": {
      "type": "http",
      "url": "https://api.criptonlabs.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>A2A</b> (<code>POST /a2a</code>)</summary>

A2A 1.0 over JSON-RPC 2.0. Send a message with a skill and its arguments; the reply is the same JSON the REST endpoint returns. The agent card is at [`/.well-known/agent-card.json`](https://api.criptonlabs.com/.well-known/agent-card.json) and the guide at [`a2a.md`](https://api.criptonlabs.com/docs/guides/a2a.md).

</details>

## Build with the SDK and the starter

**[Starter](https://github.com/criptonlabs/agent-apis-starter)**: a free, open-source agent for XRP Ledger and Solana questions. It shows the plan and its cost before any request, answers from the API and prints a receipt. No key, no wallet, and nothing signed or paid by default.

```bash
# Press "Use this template" on GitHub, clone your copy, then:
pnpm install
pnpm quickstart            # live data, no key
pnpm agent "xrpl fee now"  # 47 question types, in English or Spanish
```

**[SDK](https://github.com/criptonlabs/agent-apis-sdk)**: typed TypeScript clients for the same API, one kit per network. Responses are validated, errors are typed, and payments stay off until you set a cap per call.

```bash
pnpm add @criptonlabs/agent-apis-xrpl
```

```ts
import { createXrplAgentKit } from "@criptonlabs/agent-apis-xrpl";

const kit = createXrplAgentKit(); // free tier, no key

const fee = await kit.data.fee();
console.log(fee.data, fee.data.meta);
```

| Package | Tools |
|---|---|
| [`@criptonlabs/agent-apis-xrpl`](https://www.npmjs.com/package/@criptonlabs/agent-apis-xrpl) | 34 |
| [`@criptonlabs/agent-apis-solana`](https://www.npmjs.com/package/@criptonlabs/agent-apis-solana) | 17 |

Adapters for Vercel AI SDK, Mastra and ElizaOS, an MCP server over stdio and a CLI. Read the [SDK docs](https://criptonlabs.com/sdk/docs).

The code of the SDK and the starter is Apache-2.0. The Criptonlabs name and logo and Orbi, the starter's mascot, are trademarks and are not covered by that licence.

## Free to read, pay per call for more

| | Free | Pro |
|---|---|---|
| Access | No API key or account | Pay per call with x402, or prepaid credits |
| Routes | `/v1/xrpl/*`, `/v1/solana/*`, `/mcp`, `/a2a` | Mirror under `/v1/pro/*` and `/mcp/pro` |
| Rate limit per IP | 60/min light routes, 15/min heavier, 240/min MCP | 240/min |
| Daily quota | 100 requests per IP per UTC day | Paid per call or from a prepaid balance |
| Payment | None | USDC or EURC on Solana, RLUSD on the XRP Ledger, VAT included |

Prices are per route and published at the [price index](https://api.criptonlabs.com/v1/pro/requirements). Limits are defaults. See the [rate limits](https://api.criptonlabs.com/docs/guides/rate-limits.md), [payments](https://api.criptonlabs.com/docs/guides/payments.md) and [prepaid credits](https://api.criptonlabs.com/docs/guides/prepaid.md) guides.

## Resources

| | |
|---|---|
| Website | [criptonlabs.com](https://criptonlabs.com) |
| API reference | [api.criptonlabs.com/docs](https://api.criptonlabs.com/docs) |
| SDK docs | [criptonlabs.com/sdk/docs](https://criptonlabs.com/sdk/docs) |
| SDK | [criptonlabs/agent-apis-sdk](https://github.com/criptonlabs/agent-apis-sdk) |
| Starter | [criptonlabs/agent-apis-starter](https://github.com/criptonlabs/agent-apis-starter) |
| OpenAPI 3.1 | [openapi.json](https://api.criptonlabs.com/openapi.json) |
| For language models | [llms.txt](https://api.criptonlabs.com/llms.txt) |
| Live status | [api.criptonlabs.com/status](https://api.criptonlabs.com/status) |
| Contact | [hello@criptonlabs.com](mailto:hello@criptonlabs.com) |
