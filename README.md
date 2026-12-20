# LED Video Wall Engineering Reference (`P0.93` – `P10.0`)

Quick engineering reference tables and formulas for AV integrators, church production teams, stage rental crews, and DOOH billboard planners sizing commercial LED video walls.

> Interactive web calculator (cabinet matrices, native resolution, circuit amps, 5-year common-cathode TCO, and USD BOM export, no signup): **[VixWall LED Wall Calculator](https://vixwall.com/calculator)**

---

## 1. Pixel Pitch & Viewing Distance Rules (1x / 2x / 3x)

| Pixel Pitch | 1x Rule (Minimum) | 2x Rule (Comfortable Video) | 3x Rule (Text / Lyrics / Camera) | Typical Application |
| :--- | :--- | :--- | :--- | :--- |
| **P0.93** | 1.0 m (3.3 ft) | 1.9 m (6.1 ft) | 2.8 m (9.2 ft) | Control rooms, broadcast studios |
| **P1.25** | 1.25 m (4.1 ft) | 2.5 m (8.2 ft) | 3.75 m (12.3 ft) | Executive boardrooms (108" FHD / 216" 4K) |
| **P1.56** | 1.56 m (5.1 ft) | 3.1 m (10.2 ft) | 4.7 m (15.4 ft) | Conference rooms (136" FHD), broadcast church |
| **P1.87** | 1.87 m (6.1 ft) | 3.7 m (12.3 ft) | 5.6 m (18.4 ft) | Church sanctuaries (16x9 ft), retail walls |
| **P2.5** | 2.5 m (8.2 ft) | 5.0 m (16.4 ft) | 7.5 m (24.6 ft) | Auditoriums, shopping mall atriums |
| **P3.91** | 3.9 m (12.8 ft) | 7.8 m (25.7 ft) | 11.7 m (38.5 ft) | Indoor/outdoor IP65 stage & festival rental |
| **P6.67** | 6.7 m (21.9 ft) | 13.3 m (43.8 ft) | 20.0 m (65.6 ft) | Urban roadside DOOH, stadium perimeter |
| **P8.0 / P10.0** | 8–10 m (26–33 ft) | 16–20 m (52–66 ft) | 24–30 m (79–98 ft) | Highway billboards, long-run stadium boards |

### Native Resolution Formula
```text
Horizontal Pixels = Wall Width (mm) / Pixel Pitch (mm)
Vertical Pixels   = Wall Height (mm) / Pixel Pitch (mm)
```

---

## 2. NovaStar 1G Ethernet Port & Processor Capacity

At **8-bit 60 Hz**, each 1G RJ45 Ethernet output drives up to **650,000 pixels** (budget roughly half per port for 10-bit HDR, and double total ports if running full hot-backup redundancy).

| Processor | Max Pixel Capacity | 1G Ethernet Outputs | Common Inputs |
| :--- | :--- | :--- | :--- |
| **NovaStar VX400** | 2,600,000 px | 4 | 2× HDMI, 1× 3G-SDI |
| **NovaStar VX600** | 3,900,000 px | 6 | 2× HDMI, 1× 3G-SDI |
| **NovaStar VX1000** | 6,500,000 px | 10 | 2× HDMI, 1× DP, 1× 3G-SDI |

Software & spec sheet directory: **[VixWall Downloads & NovaStar Reference](https://vixwall.com/downloads)**

---

## 3. Preliminary Electrical Load Formula

Always size breakers and feeders using **full-white nameplate peak power** (not typical-content average), and have a licensed local electrician sign off final circuits.

```text
Single-Phase Peak Amps = Peak Watts / (Voltage × Power Factor)
Three-Phase Peak Amps  = Peak Watts / (1.732 × Line Voltage × Power Factor)
# Typical planning Power Factor (PF) = 0.90
```

For outdoor DOOH billboards, compare common-cathode (~170–195 W/m² avg) vs common-anode (~260–300 W/m² avg): **[Common Cathode vs Common Anode 5-Year TCO Guide](https://vixwall.com/guides/common-cathode-vs-common-anode)**

---

## 4. International Freight Incoterms Quick Summary

| Incoterm | Freight Paid By | Import Customs & Duties | Typical Fit |
| :--- | :--- | :--- | :--- |
| **EXW** | Buyer from factory gate | Buyer | Consolidating multiple Shenzhen suppliers |
| **FOB Shenzhen** | Factory to port; buyer ocean/air | Buyer | AV integrators with own freight forwarder |
| **DDP** | Quoted door-to-door | Handled in DDP quote | Churches, venues, first-time direct buyers |

Full crating & transit guide: **[LED Wall Shipping & Incoterms Guide](https://vixwall.com/guides/led-screen-shipping-incoterms-guide)**

---

## License

CC0 1.0 Universal — free to copy, adapt, and cite in AV engineering submittals.
