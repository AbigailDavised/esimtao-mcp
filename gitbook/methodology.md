# Methodology & Deterministic Normalization Architecture

## 1. Four-Stage Catalog Deduplication Pipeline

Prepaid travel eSIM feeds frequently mix parent container SKUs, out-of-stock plans, top-up recharge items, and duplicate currency entries. EsimTao runs a deterministic four-stage pipeline before any plan enters the public index:

1. **Shell & Invalid SKU Exclusion**: Drops parent wrapper rows, unavailable SKUs, recharge-only items, and test entries.
2. **Carrier & FUP String Parsing**: Extracts local access carriers (such as NTT Docomo, KDDI au, SoftBank, Rakuten, Vodafone, Orange, AT&T, and T-Mobile) and normalizes Fair Usage Policy clauses (such as `1GB/day full speed then 128kbps` or `2GB/day then 1Mbps`).
3. **Tuple Deduplication**: Groups records by `(provider, destination, data_allowance, validity_days, voice_tier, fup_rule)` and retains the lowest effective retail USD price.
4. **Anti-Shrink Integrity Ratchet**: Rejects partial or rate-limited runtime refreshes if any provider count drops below 85% of the verified local snapshot baseline.

## 2. ETPI v1.0 Five-Dimension Evaluation Rubric

Across 21 travel eSIM brands, EsimTao publishes weighted scores under five fixed criteria:

| Dimension | Weight | Scope Audited |
| :--- | :---: | :--- |
| **Net Value** | 25% | Normalized per-GB retail rate and validity efficiency |
| **Data & Terms Transparency** | 25% | Explicit disclosure of daily FUP limits, post-cap speeds, and expiry windows |
| **Community Signal** | 20% | Public traveler feedback on activation reliability and billing clarity |
| **Network & Hotspot** | 15% | Tier-1 carrier access, 5G support, and personal hotspot tethering |
| **Support SLA** | 15% | Documented customer support availability and refund terms |

Full brand breakdowns and side-by-side comparisons are available on [EsimTao](https://esimtao.com/compare).

## 3. Application Data Burn-Rate Model

The parametric estimator at https://esimtao.com/calculator uses observed network payload ranges rather than flat daily averages:

- **Maps & Navigation (Google / Apple Maps)**: `15–25 MB/hour` (downloading offline regional maps reduces consumption by up to 80%).
- **Messaging & VoIP Audio (WhatsApp / WeChat / FaceTime Audio)**: `30–45 MB/hour` under adaptive Opus bitrates.
- **Web Browsing & Transit Booking**: `40–65 MB/hour`.
- **Music Streaming (256kbps AAC)**: `110–130 MB/hour`.
- **Short-Form Social Video (TikTok / Instagram Reels)**: `180–320 MB/hour`.
- **HD Video Calls (720p Dual-Stream)**: `240–360 MB/hour`.
