# SPIRIT prototype 1 parts list

Sourced from placed KiCad symbols in `EDA-kicad/*.kicad_sch` on branch `finish-dev` (fork of [AveryPalmer/SPIRIT](https://github.com/AveryPalmer/SPIRIT), snapshot of `main` at start of this work).

This is **not** a complete buy-list. Many passives on the power sheet have a resistance or capacitance only, with no wattage, voltage, or MPN. Those are listed as recorded — **electrical values were not invented**. Off-board modules that the wiki names (camera, AMOLED, fingerprint sensor) are listed separately because they do not appear as their own KiCad symbols.

Wiki context: [Parts list](https://github.com/SPIRIT-org/SPIRIT/wiki/Parts-list) still says “Coming soon”; [Hardware and electronics](https://github.com/SPIRIT-org/SPIRIT/wiki/Hardware-and-electronics) describes the intended modules. Docs and wiki text from the SPIRIT project are CC BY-SA 4.0.

## How to regenerate

In KiCad 9: open `EDA-kicad/cm5-carrier.kicad_pro` → Schematic Editor → File → Export → BOM. This project now includes MPN and Manufacturer columns in the BOM preset (see `cm5-carrier.kicad_pro`).

## Configuration assumed

| Item | Recorded in repo / wiki | Notes |
|---|---|---|
| Compute Module | `Module1` = ComputeModule5-CM5 | Wiki default is **4 GB RAM / 64 GB eMMC**. Phone needs Wi-Fi/BT per wiki, so the wireless SKU **CM5104064** is the costing configuration (see COST.md). The schematic does not encode the SKU. |
| Cellular | `U1` EG25GGC-128-SGNS **and** `U9` GSM-GPS-EC25VFA-512-STD both present | Maintainer stated the correct EG25 variant is **EG25GGB-256-SGNS** ([SPIRIT-org/SPIRIT#48](https://github.com/SPIRIT-org/SPIRIT/issues/48#issuecomment-3311287679)). Do not buy both U1 and U9. |
| Battery | `BAT2` battery_37V3500mAhLP685077JU | Matches wiki 3.7 V, 3500 mAh LiPo, swappable. |
| Camera | FPC `U6` only | Wiki: Arducam 16 MP AF or 64 MP Hawkeye. |
| Screen | FPC `DIS1` FH72-31S-0.3SHW | Wiki: 5.5" 1920x1080 AMOLED 60 Hz. Panel MPN not in KiCad. |
| Fingerprint | Connector `J4` only | Wiki: 8×8 mm rear scanner. Sensor MPN not in KiCad. |

## Placed symbols (as in schematics)

| Qty | References | Value (as drawn) | Footprint | MPN / MP field | Manufacturer | Datasheet field | Sheet |
|---:|---|---|---|---|---|---|---|
| 1 | J3 | SIM-G85D1160022HHR | SPIRIT-footprints:SIM-AMPHENOL_G85D1160022HHR | — | Amphenol | — | GSM-GPS |
| 1 | U1 | EG25GGC-128-SGNS | SPIRIT-footprints:XCVR_EG25GGC-128-SGNS | EG25GGC-128-SGNS | Quectel | — | GSM-GPS |
| 1 | U9 | GSM-GPS-EC25VFA-512-STD | SPIRIT-footprints:GSM-GPS-XCVR_EC25VFA-512-STD | EC25VFA-512-STD | Quectel | — | GSM-GPS |
| 1 | J2 | USBC-4-0-CX90MW9-24P1 | SPIRIT-footprints:USB-4-0-HIROSE_CX90MW9-24P1 | — | Hirose Electric Co Ltd | — | USB-C |
| 1 | TVS-PUSB2 | ~ | SPIRIT-footprints:TVS-array-IC_PUSB3AB6Z | — | — | — | USB-C |
| 1 | ZD2 | protection-PESD5V0C1USFYL | SPIRIT-footprints:USB-ESD-protection-diode-PESD5V0C1USFYL-SOD962-2_DSN0603-2_NEX | — | — | PESD5V0C1USFYL | USB-C |
| 1 | C28 | 01-uf-CC0603KRX7R7BB104 | CC0603KRX7R7BB104:CAPC1608X90 | — | — | — | audio |
| 1 | C29 | 200-pf-CC0603KRX7R7BB104 | SPIRIT-footprints:0603-capacitor | — | — | — | audio |
| 1 | J1 | SJ2-35894B-SMT-TR | SPIRIT-footprints:35mmJACK-CUI_SJ2-35894B-SMT-TR | SJ2-35894B-SMT-TR | CUI Devices | — | audio |
| 2 | LS1, LS2 | CMR-15062S-67 | SPIRIT-footprints:SPEAKER_CMR-15062S-67 | — | CUI Inc | — | audio |
| 1 | MK1 | microphone | SPIRIT-footprints:microphone_SPH0645LM4H-B | SPH0645LM4H-B | Knowles | [link](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/908/SPH0645LM4H-B.pdf) | audio |
| 1 | R18 | 100K-0805-resistor-ERA6AEB104V | SPIRIT-footprints:100K-0805-resistor-RES_ERA6AEB104V | — | Panasonic | — | audio |
| 1 | U7 | CODEC-TLV320AIC3204IRHBR | SPIRIT-footprints:CODEC-QFN50P500X500X100-33N | — | Texas Instruments | — | audio |
| 1 | SW2 | PROG | SPIRIT-footprints:buttonSW_TL3330_EWI | — | — | TL3330AF260QG | buttons |
| 1 | SW3 | VOL- | SPIRIT-footprints:buttonSW_TL3330_EWI | — | — | TL3330AF260QG | buttons |
| 1 | SW4 | VOL+ | SPIRIT-footprints:buttonSW_TL3330_EWI | — | — | TL3330AF260QG | buttons |
| 1 | SW5 | POW | SPIRIT-footprints:buttonSW_TL3330_EWI | — | — | TL3330AF260QG | buttons |
| 1 | U6 | FPC15pin-1mm-pitch-F52Q-1A7H1-11015 | SPIRIT-footprints:FPC15pin-1mm-pitch-CONN_F52Q-1A7H1-11015_AMP | — | — | — | camera |
| 4 | TP3, TP4, TP7, TP8 | test-pad-1 | SPIRIT-footprints:test-pad-1 | — | — | — | camera, screen |
| 4 | C1, C2, C3, C4 | 0.33 µF coupling cap | SPIRIT-footprints:USBC_capacitor_CAPC0603X33N | — | — | — | cm5-carrier |
| 1 | Module1 | ComputeModule5-CM5 | CM5IO:Raspberry-Pi-5-Compute-Module | — | — | — | cm5-carrier |
| 1 | R1 | thermistor | SPIRIT-footprints:thermistor-NTC0201Z_P63XP33_PAN | — | — | — | cm5-carrier |
| 1 | J4 | FINGER | SPIRIT-footprints:10PIN | — | — | 1-2328702-0 | fingerprint |
| 1 | R15 | 270K-05W-0805-RES_ERJP06J102V | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | Panasonic | — | fingerprint |
| 1 | U5 | Flash-LED-Lumiled | SPIRIT-footprints:LUMILED-DIODFN449X305X210-3N | — | — | [link](https://otmm.lumileds.com/adaptivemedia/a8d0a06da712a5d9b12e577ab53c49b2cdd1e434) | flashlight |
| 2 | Q1, Q2 | ~ | SPIRIT-footprints:gpio-driver-transistor-fix-SOT65P210X110-3N | — | — | — | flashlight, vibration |
| 2 | R2, R3 | 1K-05W-0805-RES_ERJP06J102V | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | Panasonic | — | flashlight, vibration |
| 1 | BAT2 | battery_37V3500mAhLP685077JU | SPIRIT-footprints:battery_37V3500mAhLP685077JU | — | — | — | power |
| 3 | C17, C28, C30 | 47nF | — | — | — | — | power |
| 2 | C18, C51 | 1μF | — | — | — | — | power |
| 1 | C19 | 22pF | — | — | — | — | power |
| 1 | C20 | 47 µF | — | — | — | — | power |
| 2 | C25, C26 | 2.2μF | SPIRIT-footprints:USBC_capacitor_CAPC0603X33N | — | — | — | power |
| 2 | C29, C32 | 4.7μF | — | — | — | — | power |
| 1 | C31 | 22nF | — | — | — | — | power |
| 1 | C33 | 0.1μF | — | — | — | — | power |
| 11 | C34, C35, C36, C37, C38, C39, C40, C41, C45, C46, C47 | 22μF | — | — | — | — | power |
| 3 | C42, C43, C44 | 10μF | — | — | — | — | power |
| 3 | C48, C49, C50 | 2.2μF | — | — | — | — | power |
| 5 | C5, C11, C21, C24, C27 | 0.1μF | SPIRIT-footprints:USBC_capacitor_CAPC0603X33N | — | — | — | power |
| 1 | C52 | 10 nF | — | — | — | — | power |
| 12 | C6, C7, C8, C9, C10, C12, C13, C14, C15, C16, C22, C23 | 10μF | SPIRIT-footprints:USBC_capacitor_CAPC0603X33N | — | — | — | power |
| 2 | D1, D7 | D | — | — | — | — | power |
| 2 | D5, D6 | D | SPIRIT-footprints:flyback-diode-SODFL3818X130N | — | — | — | power |
| 1 | L1 | 22μH | — | — | — | — | power |
| 3 | L2, L3, L4 | 2.2μH | — | — | — | — | power |
| 1 | L5 | 1.0μH | — | — | — | — | power |
| 1 | L6 | 1.2µH | — | — | — | — | power |
| 1 | LED1 | LED | SPIRIT-footprints:LED-INDICATOR | — | — | — | power |
| 2 | MP1, R1202N723A-TR-FE1 | ~ | — | — | — | — | power |
| 10 | Q3, Q4, Q5, Q6, Q7, Q8, Q9, Q10, Q3_BAT1, Q4_BAT1 | NMOS | SPIRIT-footprints:gpio-driver-transistor-fix-SOT65P210X110-3N | — | — | [link](https://ngspice.sourceforge.io/docs/ngspice-html-manual/manual.xhtml#cha_MOSFETs) | power |
| 3 | R10, R11, R12 | R | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 2 | R13, R14 | 2 | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 2 | R16, R20 | 10k | — | — | — | — | power |
| 1 | R17 | 470k | — | — | — | — | power |
| 1 | R18 | 200k | — | — | — | — | power |
| 1 | R19 | 210k | — | — | — | — | power |
| 1 | R21 | 732k | — | — | — | — | power |
| 2 | R22, R28 | 100k | — | — | — | — | power |
| 5 | R23, R24, R25, R26, R29 | R | — | — | — | — | power |
| 1 | R27 | 222k | — | — | — | — | power |
| 1 | R30 | 1R | — | — | — | — | power |
| 1 | R31 | 2.2k | — | — | — | — | power |
| 1 | R32 | 412k | — | — | — | — | power |
| 1 | R33 | 102k | — | — | — | — | power |
| 1 | R34 | 9.31k | — | — | — | — | power |
| 1 | R35 | 0603-resistor-680ohm-ERJ3EKF6800V | ERJ3EKF6800V:RES_ERJ3EKF6800V | — | Panasonic | — | power |
| 1 | R4 | 127k | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | R4_1 | 6.04k | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | R5_1 | 100k | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | R6 | 5.24k | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | R7 | 30.31k | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | R8 | 10k | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | R9 | 100 | SPIRIT-footprints:1K-05W-0805-RES_ERJP06J102V | — | — | — | power |
| 1 | SW6 | CHP-041B | SPIRIT-footprints:pianoCHP-041B_NDC | — | — | CHP-041B | power |
| 1 | U10 | BAT-CONNECTOR-FLTS22WR00 | SPIRIT-footprints:BAT-CONNECTOR-FLTS22WR00 | — | — | — | power |
| 1 | U11 | BQ25792RQMR | BQ25792RQMR:QFN40P400X400X100-29N | — | Texas Instruments | — | power |
| 1 | U2 | TPS650250RHBR | TPS650250RHBR:IC_ADS125H01IRHBT | — | — | — | power |
| 1 | DIS1 | FH72-31S-0.3SHW | SPIRIT-footprints:HRS_FH72-31S-0.3SHW | FH72-31S-0.3SHW | Hirose | — | screen |
| 1 | B1 | VIBR | SPIRIT-footprints:VIBRATION-PUI_HD-EMB1205-3-SC-R | — | PUI Audio | [link](https://puiaudio.com/file/specs-HD-EMB1205-3-SC-R.pdf) | vibration |
| 1 | D2 | 1N4007W-T | SPIRIT-footprints:flyback-diode-SODFL3818X130N | 1N4007W | EIC | — | vibration |

## Off-board / not a KiCad symbol

| Item | Source | Status |
|---|---|---|
| 5.5" 1920x1080 AMOLED panel + flex | Wiki Hardware page | MPN not in repo |
| Arducam camera module (16 MP AF or 64 MP Hawkeye) | Wiki Hardware page | MPN not in repo; carrier has 15-pin 1 mm FPC |
| Fingerprint sensor module | Wiki Hardware page | MPN not in repo; carrier has 10-pin connector `J4` (Datasheet field currently holds TE P/N `1-2328702-0`) |
| Chassis (aluminium / 3D-printed / steel) | Wiki; `mechanical/Spirit-Body.FCStd`; issue #13 IN PROGRESS | Not a BOM line in KiCad |
| CM5 IO connectors (2× 100-pin) | `Module1` Field5 = `2x 10164227-1001A1RLF` (Amphenol) | Encoded as a field on the CM5 symbol, not a separate refdes |
| LTE/GPS antennas, SIM card | Implied by EG25 | Not placed as purchasable symbols |
