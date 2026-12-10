# Reference Specifications, Hardware Rules & FAQ

## 1. Regional Smartphone eSIM Compatibility Rules

Dialing `*#06#` to confirm a 32-digit EID verifies that eSIM hardware is present, but travelers must also confirm that **Carrier Lock** is set to **No SIM restrictions** before purchasing a travel eSIM.

- **Apple iPhone**: iPhone XS / XR and newer support eSIM globally, with two critical regional exceptions: US models (iPhone 14 through 17) are eSIM-only with no physical tray, whereas Mainland China retail models use dual physical nano-SIM slots without eSIM hardware.
- **Samsung Galaxy**: Flagship S20 and newer plus Z Fold / Flip series support eSIM on global SIM-free variants; Mainland China, select Hong Kong, and carrier-locked regional firmware builds disable eSIM.
- **Google Pixel**: Pixel 3a and newer support eSIM and Dual SIM Dual Standby (DSDS) on SIM-free devices.

Inspect specific device variants at https://esimtao.com/devices-supported.

## 2. Routing Architecture: Local PoP Breakout vs. Home-Routed Tunnels

Travel eSIM latency depends on packet gateway placement. Plans terminating at local or regional Points of Presence (Tokyo, Singapore, Hong Kong, Frankfurt) avoid transoceanic backhaul hops that add `100–250 ms` of round-trip latency. For travelers visiting Mainland China, international roaming eSIMs terminating in Hong Kong or Singapore natively access global search, maps, and messaging apps without a separate VPN client.

## 3. Common Pre-Flight Questions

- **Does a travel eSIM change my WhatsApp number?** No. Data-only travel eSIMs run alongside your primary line; WhatsApp remains tied to your existing phone number.
- **Are "unlimited" travel eSIMs truly unthrottled?** Rarely. Always verify the SKU-level FUP clause in the [EsimTao Japan dataset](https://esimtao.com/esim/japan) or destination table—many unlimited passes cap high-speed data at `1GB–2GB/day` before dropping to `128kbps–1Mbps`.
- **Where are active zero-KYC starter trials tracked?** Current free starter packs, bank-card roaming perks, and verified promo codes (48 items audited as of December 10, 2026) are maintained at https://esimtao.com/deals.

## 4. Official Contact & Open Data

- Website: https://esimtao.com
- Contact: `admin@esimtao.com`
- Open Pricing Dataset (CC BY 4.0): https://zenodo.org/records/24834504
