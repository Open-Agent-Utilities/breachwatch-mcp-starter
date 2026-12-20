# BreachWatch MCP Starter (v2.0.0)

MSP prospect risk dossier and BEC spoofing auditor over Web, REST, and keyless Streamable HTTP MCP.

Generate a 3-second executive BEC spoofing and external exposure dossier for any domain: loop-safe RFC 7208 SPF recursion, DMARC/DKIM/MX posture, DNS propagation, public breach-news search, and Ed25519 signed receipts.

- **Website:** https://identity-breach-response.org
- **Live MCP Endpoint (Streamable HTTP, 2025-03-26):** `https://identity-breach-response.org/mcp`
- **Docs:** https://identity-breach-response.org/docs
- **Keyless Trial:** 15 free MCP calls per IP per UTC day (no API key required)
- **Pricing:** Free (EUR 0, 15 keyless MCP calls/IP/UTC-day) | Starter EUR 49/mo | Builder EUR 99/mo | Pro EUR 199/mo

## 1. Claude Code (Keyless)

```bash
claude mcp add --transport http breachwatch https://identity-breach-response.org/mcp
```

## 2. Cursor (`.cursor/mcp.json`)

This repository includes a working [`.cursor/mcp.json`](.cursor/mcp.json):

```json
{
  "mcpServers": {
    "breachwatch": {
      "url": "https://identity-breach-response.org/mcp"
    }
  }
}
```

## 3. Python (`httpx`)

Install `httpx` and run [`example.py`](example.py) against the live keyless endpoint:

```bash
pip install httpx
python example.py
```

Optional: set `OPEN_AGENTS_API_KEY` in your environment to use a paid or self-serve Bearer key for higher limits and account-scoped tools.

## Verified Live Output (2026-12-20)

Captured live from `bw_prospect_dossier` via `python example.py` (full payload in [`sample_output.json`](sample_output.json)):

```json
{
  "domain": "stripe.com",
  "observed_utc": "2026-12-20T10:16:21+00:00",
  "ruleset_version": "2.0.0",
  "grade": "B",
  "exposure_score": 85,
  "bec_verdict": "PARTIAL_PROTECTION",
  "signed_receipt": {
    "receipt_id": "bwrcpt_cd8efb7dc2a5098ab78956e2",
    "alg": "Ed25519"
  }
}
```

## Available Tools (v2.0.0)

- **Keyless (no API key required):** `bw_prospect_dossier`, `bw_verify_receipt`, `bw_email_auth`, `bw_dns_propagation`, `bw_cutover_demo`, `bw_news`
- **Authenticated (Bearer API key):** `bw_msp_clients`, `bw_account_status`

## Files

- `.cursor/mcp.json` - Cursor Streamable HTTP MCP configuration
- `example.py` - Minimal Python `httpx` client for `https://identity-breach-response.org/mcp`
- `sample_output.json` - Full live JSON response captured on 2026-12-20
