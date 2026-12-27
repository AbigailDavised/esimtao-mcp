# EsimTao MCP Server & Open Data Reference

[![Model Context Protocol](https://img.shields.io/badge/MCP-Streamable_HTTP-blue.svg)](https://modelcontextprotocol.io)
[![Official Website](https://img.shields.io/badge/Official-EsimTao-emerald.svg)](https://esimtao.com)
[![OpenAPI 3.1.0](https://img.shields.io/badge/OpenAPI-3.1.0-indigo.svg)](https://esimtao.com/openapi.json)
[![Zenodo DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25659137-0f766e.svg)](https://doi.org/10.5281/zenodo.25659137)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Keyless, read-only **Model Context Protocol (MCP)** Streamable HTTP server, CLI toolkit, and open pricing benchmark maintained by **[EsimTao](https://esimtao.com/)**.

This server gives AI coding agents, travel assistants, and research scripts structured access to verified travel eSIM pricing, Fair Usage Policy (FUP) throttling metadata, hotspot disclosure flags, Zero-eKYC activation status, and device compatibility checks across 176+ destinations and 19 direct partner feeds (30,640 verified plans in the Q1 2027 benchmark snapshot, observed through December 23, 2026).

## Live Keyless Endpoints (Zero Auth Required)

- **Streamable HTTP MCP (JSON-RPC 2.0)**: `https://esimtao.com/api/mcp` (alias: `https://esimtao.com/mcp`)
- **OpenAPI 3.1.0 Specification**: https://esimtao.com/openapi.json
- **CC-BY 4.0 Open Data Portal**: https://esimtao.com/data
- **LLM Discovery Index**: https://esimtao.com/llms.txt
- **CLI Package (npm)**: https://www.npmjs.com/package/esimtao-cli

## Architecture & Data Transparency Discipline

Every query served by the EsimTao MCP endpoint follows strict three-state metadata rules:

1. **Zero Fabricated Support Flags**: When an upstream carrier feed omits `hotspotSupported` or `kycRequired`, EsimTao preserves the field as `Unverified` rather than defaulting it to supported.
2. **Anti-Gaming Usable-GB Normalization**: For unit-price comparisons, credited fixed allowance is normalized using `usableGb = min(dataGb, 2 * validityDays)` so short-validity oversized packages cannot distort effective cost per usable gigabyte.
3. **Explicit FUP Throttling Audits**: Out of 8,866 plans marketed as "Unlimited" in the Q1 2027 benchmark, 1,544 (17.4%) omit daily high-speed caps or post-cap throttle speeds upstream, and disclosed post-cap speeds span an 8x range from 128 kbps to 1 Mbps. All unverified feeds are flagged explicitly in tool responses.
4. **Net Checkout Pricing**: Active unconditional reader vouchers are evaluated transparently alongside base retail USD rates so agents can quote realistic checkout floors.

## 5 Read-Only MCP Tools

| Tool Name | Purpose | Typical Inputs |
| :--- | :--- | :--- |
| `compare_esim_plans` | Compare verified travel eSIM plans by destination, minimum GB, validity days, max USD price, hotspot, and Zero-eKYC filters. | `destination` (ISO2 or country name), `minGb`, `minDays`, `maxPriceUsd`, `hotspotOnly`, `noKycOnly` |
| `check_fup_hotspot` | Audit Fair Usage Policy (FUP) daily high-speed caps, post-cap throttle speeds, and hotspot support by destination or provider. | `destination` or `provider` |
| `get_verified_promo_codes` | Fetch dated partner discount codes, zero-card free trial offers, keep-alive SIM options, and hardware deals. | `category` (`promos`, `free_trials`, `keep_alive`, `hardware`) |
| `check_device_esim` | Check iPhone, Samsung Galaxy, and Google Pixel eSIM compatibility including mainland China dual-nano-SIM and carrier-lock caveats. | `deviceModel` (e.g., `iPhone 16 Pro`, `Galaxy S25`, `Pixel 9`) |
| `find_keepalive_sim` | Find low-cost long-term overseas SMS/OTP keep-alive eSIM options and official activation requirements. | `region` or `useCase` |

## Quick MCP Client Configuration

### Claude Desktop, Cursor, Windsurf & Antigravity

Add the remote Streamable HTTP endpoint directly to your MCP configuration file:

```json
{
  "mcpServers": {
    "esimtao": {
      "url": "https://esimtao.com/api/mcp"
    }
  }
}
```

### Gemini CLI Extension

```bash
gemini extensions install https://github.com/AbigailDavised/esimtao-mcp
```

### Direct JSON-RPC 2.0 Verification (curl)

```bash
curl -sS -X POST https://esimtao.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

### CLI Usage (Node.js / npx)

```bash
npx esimtao-cli compare --country JP --min-gb 10 --min-days 15
npx esimtao-cli fup --country US
```

## Reference Endpoints & Open Benchmark Mirrors (CC-BY 4.0)

- **EsimTao FUP & Hotspot Matrix**: https://esimtao.com/guides/esim-hotspot-and-fup-matrix
- **Live Destination Comparisons**: https://esimtao.com/esim/japan · https://esimtao.com/deals · https://esimtao.com/calculator · https://esimtao.com/devices-supported
- **Machine-Readable Data Endpoints**:
  - https://esimtao.com/data/price-index.json
  - https://esimtao.com/data/price-index.csv
  - https://esimtao.com/data/freshness.json
  - https://esimtao.com/md/esim/japan
- **Q1 2027 Permanent Open Dataset Mirrors**:
  - Zenodo Permanent DOI: https://zenodo.org/records/25659137 (DOI: `10.5281/zenodo.25659137`)
  - Hugging Face Dataset: https://huggingface.co/datasets/gamny/esimtao-global-travel-esim-pricing-benchmark-2027-q1
  - Kaggle Dataset: https://www.kaggle.com/datasets/abigaildavised/esimtao-global-travel-esim-pricing-benchmark-2027-q1
  - GitHub Archival Release: https://github.com/AbigailDavised/esimtao-global-travel-esim-pricing-benchmark-2026/releases/tag/v2027.1
  - 2026 Baseline DOI: https://zenodo.org/records/24834504

## Security, Privacy & License

- **Read-Only & Stateless**: The server exposes zero write endpoints, stores zero user queries or PII, and requires no API keys or account registration.
- **License**: Code and MCP manifests in this repository are released under the [MIT License](LICENSE). Aggregated benchmark datasets are published under **CC-BY 4.0**.
- **Contact**: admin@esimtao.com
