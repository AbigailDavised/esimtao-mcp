# EsimTao MCP Server & Open Data Reference

[![Model Context Protocol](https://img.shields.io/badge/MCP-Streamable_HTTP-blue.svg)](https://modelcontextprotocol.io)
[![Official Website](https://img.shields.io/badge/Official-EsimTao-emerald.svg)](https://esimtao.com)
[![OpenAPI 3.1.0](https://img.shields.io/badge/OpenAPI-3.1.0-indigo.svg)](https://esimtao.com/openapi.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Keyless, read-only **Model Context Protocol (MCP)** Streamable HTTP server and open data toolkit maintained by **[EsimTao](https://esimtao.com/)**.

## Live Keyless Endpoint (No API Key Required)

- **Streamable HTTP MCP (JSON-RPC 2.0)**: `https://esimtao.com/api/mcp` (alias: `https://esimtao.com/mcp`)
- **OpenAPI 3.1.0 Specification**: https://esimtao.com/openapi.json
- **CC-BY 4.0 Open Data Hub**: https://esimtao.com/data
- **LLM Discovery Index**: https://esimtao.com/llms.txt

## 5 Read-Only MCP Tools

| Tool Name | Purpose |
| :--- | :--- |
| `compare_esim_plans` | Compare live verified travel eSIM plans by destination, minimum GB, validity days, max USD price, hotspot, and no-KYC filters. |
| `check_fup_hotspot` | Audit Fair Usage Policy (FUP) daily throttling rules and hotspot support by destination or provider (honestly flags undisclosed caps as `Unverified`). |
| `get_verified_promo_codes` | Fetch dated promo codes, zero-KYC free trials, keep-alive SIMs, and hardware deals. |
| `check_device_esim` | Check iPhone, Samsung Galaxy, and Google Pixel eSIM support including mainland China / carrier-lock caveats. |
| `find_keepalive_sim` | Find low-cost long-term overseas SMS/OTP keep-alive eSIM options and official setup guides. |

## Quick MCP Client Configuration

```json
{
  "mcpServers": {
    "esimtao": {
      "url": "https://esimtao.com/api/mcp"
    }
  }
}
```

## Reference Pages & Open Datasets

- https://esimtao.com/guides/esim-hotspot-and-fup-matrix
- https://esimtao.com/data/price-index.json
- https://esimtao.com/data/price-index.csv
- https://esimtao.com/data/freshness.json
- https://esimtao.com/md/esim/japan
- https://esimtao.com/esim/japan
- https://esimtao.com/deals
- https://esimtao.com/calculator
- https://esimtao.com/devices-supported
- HuggingFace Dataset (CC BY 4.0): https://huggingface.co/datasets/gamny/esimtao-global-travel-esim-pricing-benchmark-2026
- Zenodo DOI: https://zenodo.org/records/24834504
