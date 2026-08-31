# SPIRIT prototype 1 cost estimate

Sourced for [SPIRIT-org/SPIRIT#48](https://github.com/SPIRIT-org/SPIRIT/issues/48). The upstream wiki page [Cost](https://github.com/SPIRIT-org/SPIRIT/wiki/Cost) is still a stub (“Coming soon”). This file lives in the fork because the SPIRIT wiki is not writable from this contribution.

**Currency:** USD, as requested by the maintainer on that issue.
**Pricing date:** 2026-08-31 (public web prices). Distributor list prices move; treat every number as a snapshot.
**Build type:** one DIY / first-article prototype, qty 1, no shipping, tax, tariffs, stencils, or NRE.

Wiki-derived module descriptions are used only where KiCad has no MPN. SPIRIT wiki text is CC BY-SA 4.0.

## Configuration estimated

| Choice | Value | Why |
|---|---|---|
| Compute | Raspberry Pi CM5 **4 GB RAM, 64 GB eMMC, wireless** (`CM5104064`) | Wiki default RAM/eMMC; wiki also requires 2.4/5 GHz Wi-Fi and Bluetooth 5, which is the wireless SKU. Non-wireless `CM5004064` is $135 list. |
| Cellular | **One** Quectel **EG25GGB-256-SGNS** | Maintainer: 256 is the correct EG25 variant ([comment](https://github.com/SPIRIT-org/SPIRIT/issues/48#issuecomment-3311287679)). Schematic still also contains `EG25GGC-128-SGNS` and `EC25VFA-512-STD` — those are **not** added into the total. |
| Camera | Arducam **16 MP autofocus** (cheaper wiki option) | Carrier only has the FPC. 64 MP Hawkeye is listed as an optional delta. |
| Battery | 3.7 V **3500 mAh** LiPo, `LP685077JU` family as named on `BAT2` | Wiki + schematic value. |
| Display | 5.5" 1920x1080 AMOLED as on the wiki | **No panel MPN in KiCad** — cost is a wide estimate. |
| Chassis | 3D-printed first article | Aluminium/steel are wiki “coming soon”; issue #13 is IN PROGRESS. |

Power, audio, and chassis work is still marked IN PROGRESS upstream. A later BOM export will change this table.

## Summary (qty 1)

| Group | Sourced subtotal | Estimate / TBD | Combined working range |
|---|---:|---:|---|
| Compute (CM5 wireless 4/64) | $140 | — | $140 |
| Cellular (one EG25-G) | $80.87 | antennas + SIM not in KiCad | $85 – $100 |
| Power / battery pack | ~$2 IC | battery + remaining power passives | $25 – $55 |
| Audio / haptics / mic / speakers | ~$8 named parts | — | $8 – $15 |
| I/O (USB-C, jack, SIM, FPCs, buttons) | ~$8 named parts | — | $8 – $20 |
| Off-board screen | — | no MPN | $40 – $90 |
| Off-board camera | — | 16 MP AF | $30 – $45 |
| Off-board fingerprint module | — | no MPN | $8 – $25 |
| Carrier PCB fab (prototype) | — | 82 mm × 155 mm, layer count not frozen | $60 – $180 |
| Assembly / stencil / misc passives | — | power sheet incomplete | $40 – $150 |
| Chassis (3D print) | — | FreeCAD body exists; Onshape IN PROGRESS | $15 – $50 |
| **Prototype 1 working total** | | | **about $460 – $870** |

A previous wiki-side draft of ~$258 priced 19 of 51 lines and included **both** EG25 and EC25. This estimate does not repeat that double-count, and it **does** include the CM5, a display, a camera, PCB fab, and a chassis — none of which were fully priced there.

**Do not treat the low end as a kit you can order today.** Incomplete power passives, missing panel/camera/fingerprint MPNs, and an unfinished chassis are the gap.

## Line items

### A. Compute — sourced

| Item | Qty | Unit | Ext | Source |
|---|---:|---:|---:|---|
| Raspberry Pi CM5 4 GB / 64 GB eMMC **wireless** CM5104064 | 1 | $140 | $140 | Raspberry Pi CM5 product brief (reseller price table, published July 2026) and matching PiShop.us / Seeed listings for the non-wireless twin at $135. Wireless SKU is +$5 on that table. |
| CM5 100-pin connectors (Amphenol `10164227-1001A1RLF` ×2, from `Module1` Field5) | 2 | ~$4 | ~$8 | Connector MPN is on the symbol; unit price is an **estimate**. |

Optional deltas (not in the total): 8 GB / 64 GB wireless CM5108064 list $205; 16 GB / 64 GB wireless CM5116064 list $335.

### B. Cellular — sourced (one module)

| Item | Qty | Unit | Ext | Source |
|---|---:|---:|---:|---|
| Quectel EG25GGB-256-SGNS | 1 | $80.87 | $80.87 | [DigiKey qty 1](https://www.digikey.com/en/products/detail/quectel/EG25GGB-256-SGNS/21272668) (2026-08-31). Qty 10 is $71.06. |
| SIM holder `J3` SIM-G85D1160022HHR | 1 | ~$2 | ~$2 | MPN in schematic; easton57 draft used $1.86. **Estimate.** |
| LTE/GNSS antennas | 1 set | — | $5 – $15 | Not a KiCad symbol. **Estimate.** |

Do **not** add `U9` EC25 or a second EG25-128.

### C. Power and battery

| Item | Qty | Unit | Ext | Source |
|---|---:|---:|---:|---|
| TI BQ25792RQMR (`U11`) | 1 | $1.96 | $1.96 | [LCSC C2862876](https://www.lcsc.com/product-detail/C2862876.html) qty 1. |
| TI TPS650250RHBR (`U2`) | 1 | TBD | TBD | MPN in schematic; not re-quoted here. |
| Battery `BAT2` 3.7 V 3500 mAh `LP685077JU` | 1 | — | $18 – $30 | Named on the schematic; no live distributor quote pulled. **Estimate.** |
| Battery connector `U10` FLTS22WR00 | 1 | — | ~$1 | MPN in value. **Estimate.** |
| Remaining power MOSFETs, inductor, passives | many | — | $8 – $25 | Values incomplete (see `ANNOTATION-TODO.md`). **Estimate only.** |

Power schematic is maintainer-owned **IN PROGRESS** ([#91](https://github.com/SPIRIT-org/SPIRIT/issues/91)). Do not freeze this group.

### D. Audio, haptics, flashlight

| Item | Qty | Unit | Ext | Source |
|---|---:|---:|---:|---|
| TI TLV320AIC3204IRHBR (`U7`) | 1 | ~$5 – $6 | ~$6 | MPN in schematic. TI store was out of stock when checked; third-party listings ~$6. **Estimate.** Audio sheet is upstream IN PROGRESS ([#19](https://github.com/SPIRIT-org/SPIRIT/issues/19)). |
| CUI CMR-15062S-67 speakers (`LS1`, `LS2`) | 2 | ~$1.30 | ~$2.60 | MPN in schematic; easton57 used $2.54 for the pair-line. |
| Knowles SPH0645LM4H-B (`MK1`) | 1 | ~$2.70 | ~$2.70 | MP field on the symbol. |
| PUI HD-EMB1205 vibration (`B1`) | 1 | ~$2.45 | ~$2.45 | Datasheet URL on symbol; easton57 $2.45. |
| Infineon BSS816NWH6327XTSA1 (`Q1` flashlight; `Q2` vibration uses the same footprint family) | 1–2 | ~$0.10 | ~$0.20 | MPN taken from the flashlight symbol name. |
| Lumileds flash LED (`U5`) | 1 | — | $2 – $5 | Datasheet URL present; **exact MPN not in schematic**. |
| 3.5 mm jack `J1` SJ2-35894B-SMT-TR | 1 | ~$1.30 | ~$1.30 | DigiKey PN on symbol `CP-SJ2-35894B-SMT-TR-ND`. |

### E. Buttons, USB-C, interconnect

| Item | Qty | Unit | Ext | Source |
|---|---:|---:|---:|---|
| E-Switch TL3330AF260QG (`SW2`–`SW5`) | 4 | ~$0.50 | ~$2 | MPN now on the buttons schematic. |
| Hirose USB-C `J2` CX90MW9-24P1 | 1 | ~$3 | ~$3 | Value `USBC-4-0-CX90MW9-24P1`. |
| Nexperia PESD5V0C1USFYL (`ZD2`) | 1 | ~$0.20 | ~$0.20 | Value / datasheet field. |
| Amphenol F52Q-1A7H1-11015 camera FPC (`U6`) | 1 | ~$0.80 | ~$0.80 | MPN now on the camera schematic. |
| Hirose FH72-31S-0.3SHW screen FPC (`DIS1`) | 1 | ~$1.70 | ~$1.70 | MP field on symbol. |
| Fingerprint connector `J4` (TE `1-2328702-0` in Datasheet field) | 1 | ~$0.20 | ~$0.20 | Needs a real datasheet URL (see annotation tracker). |
| USB coupling caps C1–C4 0.33 µF | 4 | — | <$1 | Voltage rating not in Value (issue #93). |

Privacy switches: this fork's power sheet still has `SW6` **CHP-041B**, not the Nidec CSS-1210MC/CSS-1211MC called for in [#77](https://github.com/SPIRIT-org/SPIRIT/issues/77). CSS parts are ~$1–2 each; not added until the IN PROGRESS power sheet is updated by maintainers.

### F. Off-board modules — estimates (no KiCad MPN)

| Item | Qty | Ext | Basis |
|---|---:|---:|---|
| 5.5" 1920x1080 AMOLED + flex | 1 | $40 – $90 | Wiki spec only. Replacement-panel street prices vary widely by vendor and driver board. **Estimate.** |
| Arducam 16 MP autofocus (Pi CSI) | 1 | $30 – $45 | Wiki “more affordable” option. **Estimate.** |
| Arducam 64 MP Hawkeye (optional) | 1 | $60 – $80 | Wiki option; **not** in the working total. |
| Fingerprint module (8×8 mm, UART/SPI as used with `J4`) | 1 | $8 – $25 | Wiki description only. **Estimate.** |

### G. PCB, assembly, chassis — estimates

| Item | Ext | Basis |
|---|---:|---|
| Carrier PCB, 82 mm × 155 mm (wiki), prototype qty 1–5 | $60 – $180 | Layer count / impedance stack not frozen. CM5 + USB 3 + CSI usually wants 4–8 layers. **Estimate.** |
| SMT stencil + prototype assembly + paste | $30 – $120 | Fine-pitch BQ25792, EG25 LGA, CM5 connectors. **Estimate.** |
| Unspecified 0603/0805 passives not fully valued | $10 – $30 | Do not order from the incomplete Value column. |
| 3D-printed chassis from `mechanical/Spirit-Body.FCStd` | $15 – $50 | Service-bureau print. Aluminium/steel **not estimated** (CAD IN PROGRESS, #13). |

## What this estimate is not

- Not a manufacturing quote.
- Not a DigiKey cart (many MPNs missing; power Values such as `R`, `2`, `100` are not orderable).
- Not a claim that a DIY builder can finish a phone for the low number.
- Not an update to the upstream wiki (no write access). Maintainers can copy this page when ready.

## Regeneration

1. Finish MPN / wattage / voltage fields (see `ANNOTATION-TODO.md`).
2. Export BOM from KiCad (MPN and Manufacturer columns are now in the project BOM preset).
3. Re-price with a distributor API or [Sam2159/PyCad-Automated-Script](https://github.com/Sam2159/PyCad-Automated-Script) as discussed on #48 — do not scrape behind logins from this repo.
