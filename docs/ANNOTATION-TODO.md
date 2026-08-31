# Annotation tracker (do not invent values)

Follows [CONTRIBUTING.md](../CONTRIBUTING.md) and upstream:

- [#93 Add missing values to passive components](https://github.com/SPIRIT-org/SPIRIT/issues/93)
- [#64 Add datasheet links and MPNs to KiCad symbols](https://github.com/SPIRIT-org/SPIRIT/issues/64)

**Rule used here:** if a wattage, voltage, inductance current rating, or MPN is not already in the schematic, symbol name, or a manufacturer datasheet of an MPN that is already written down, it is a TODO. Guessing a number that can brick a board is worse than leaving it blank.

Gold-standard style already used on several passives:

`1K-05W-0805-RES_ERJP06J102V` → 1 kΩ, 0.5 W, 0805, Panasonic ERJP06J102V.

Issue #93 also asked for a BOM column for the full value while keeping the visible Value short. The project BOM preset now has MPN and Manufacturer columns; a `FullValue` field can be added per-symbol later without changing the drawn Value.

## Done on `finish-dev` (applied to `.kicad_sch`, not only patches)

Buttons, camera, and flashlight Datasheet/MPN/Manufacturer fields are already present on the schematic sheets on this branch (not waiting on `git apply`).

| Sheet | Applied on the sheet | What was not guessed |
|---|---|---|
| `buttons.kicad_sch` | Datasheet URL, MPN `TL3330AF260QG`, manufacturer E-Switch on SW2–SW5 | — |
| `camera.kicad_sch` | Datasheet URL, MPN `F52Q-1A7H1-11015`, manufacturer Amphenol on U6 | — |
| `flashlight.kicad_sch` | Q1 value/MPN/datasheet from symbol name `BSS816NWH6327XTSA1`; R2 explicit MPN `ERJP06J102V` already encoded in Value; U5 manufacturer Lumileds | **U5 exact LED MPN still unknown** |

## Done this round (identified parts only)

Datasheet/MPN/Manufacturer filled only where the part was already identified in the schematic, symbol name, Value, or lib_id. Power (`#91` IN PROGRESS) and audio (`#19` IN PROGRESS) were not edited. Dual LTE symbols U1 and U9 were left in place.

This round’s schematic field edits are `git apply` patches in [docs/patches/](patches/) (the write path cannot send 25–70 KB+ `.kicad_sch` blobs). Apply from the repo root:

```
git apply docs/patches/vibration.kicad_sch.patch
git apply docs/patches/GSM-GPS.kicad_sch.patch
git apply docs/patches/USB-C.kicad_sch.patch
git apply docs/patches/screen.kicad_sch.patch
git apply docs/patches/fingerprint.kicad_sch.patch
git apply docs/patches/cm5-carrier.kicad_sch.patch
```

| Sheet | What the patch adds | What was not guessed |
|---|---|---|
| `vibration.kicad_sch` | Q2: lib_id is `gpio-driver-transistor-BSS816NWH6327XTSA1` (same as flashlight Q1), so Value `BSS816NW`, MPN `BSS816NWH6327XTSA1`, Infineon datasheet copied. D2: MP is `1N4007W`, Rectron datasheet URL + MPN `1N4007W-T` from `Manufacturer_Part_Number`. | — |
| `GSM-GPS.kicad_sch` | U1 Quectel EG25-G spec PDF (MPN already in Value). U9 Quectel EC25 series product page (MPN already in Value). J3 official Amphenol product page (Value is `SIM-G85D1160022HHR`, not Quectel). | Dual LTE U1 (`EG25GGC-128-SGNS`) and U9 (`EC25VFA-512-STD`) both remain. |
| `USB-C.kicad_sch` | J2 Hirose CX90MW9-24P1 datasheet (MPN-like Value). | TVS-PUSB2 Value is `~` — skipped. |
| `screen.kicad_sch` | DIS1 Hirose FH72-31S-0.3SHW datasheet (MP already present). | — |
| `fingerprint.kicad_sch` | J4: TE P/N `1-2328702-0` moved into MPN; Datasheet is the TE product page. | — |
| `cm5-carrier.kicad_sch` | Module1 datasheet `https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf`. | No CM5 SKU (Value is only `ComputeModule5-CM5`). R1 lib_id is `SPIRIT-components:thermistor`, not `thermistor-ERT-JZEG103FA` (that symbol exists as a separate unused library file). C1–C4 voltage not filled. |
| flashlight U5 | — | Exact Lumileds MPN still unknown |

## Passives that already have a usable full value

These already identify a part well enough for DigiKey/LCSC (wattage + size + MPN in the Value string). No electrical guess was added.

| Refs | Value as drawn |
|---|---|
| flashlight R2 | `1K-05W-0805-RES_ERJP06J102V` |
| fingerprint R15 | `270K-05W-0805-RES_ERJP06J102V` — **check:** Value says 270 kΩ but the footprint name is the 1 kΩ ERJP06J102V. That is a library-reuse issue, not a value we “fixed”. |
| audio R18 | `100K-0805-resistor-ERA6AEB104V` (Panasonic ERA6A; wattage is defined by that MPN’s datasheet, not re-typed here) |
| power R35 | `0603-resistor-680ohm-ERJ3EKF6800V` |
| audio C28 | `01-uf-CC0603KRX7R7BB104` |
| audio C29 | `200-pf-CC0603KRX7R7BB104` |

## TODO — power sheet (do not edit here; #91 IN PROGRESS)

Values as currently drawn. Missing wattage (resistors) or voltage (capacitors) unless noted.

### Resistors with only a number (no wattage)

| Refs | Value | Footprint assigned? |
|---|---|---|
| R4 | 127k | yes (0805 ERJP06 footprint) |
| R4_1 | 6.04k | yes |
| R5_1 | 100k | yes |
| R6 | 5.24k | yes |
| R7 | 30.31k | yes |
| R8 | 10k | yes |
| R9 | 100 | yes — this is the BQ example in #93 |
| R13, R14 | 2 | yes |
| R16, R20 | 10k | **no** |
| R17 | 470k | no |
| R18 | 200k | no |
| R19 | 210k | no |
| R21 | 732k | no |
| R22, R28 | 100k | no |
| R27 | 222k | no |
| R30 | 1R | no |
| R31 | 2.2k | no |
| R32 | 412k | no |
| R33 | 102k | no |
| R34 | 9.31k | no |

### Resistors with Value `R` (no resistance either)

R10, R11, R12, R23, R24, R25, R26, R29 — several already sit on the 1 kΩ 0.5 W 0805 footprint, which must **not** be read as “these are 1 kΩ”.

### Capacitors with capacitance but no voltage

Typical 10 V / 16 V 0805 ceramics would *probably* work on a 5 V phone rail, which is exactly the guess #93 said not to rely on. Leave voltage blank until the power maintainer sets it.

Drawn values seen: 0.1 µF, 1 µF, 2.2 µF, 4.7 µF, 10 µF, 22 µF, 47 µF, 10 nF, 22 nF, 47 nF, 22 pF. Many have **no footprint**.

### Inductors with inductance but no current rating

L1 22 µH, L2/L3/L4 2.2 µH, L5 1.0 µH, L6 1.2 µH — footprints missing.

### Other power placeholders

| Ref | Value | Problem |
|---|---|---|
| Q3–Q10, Q3_BAT1, Q4_BAT1 | NMOS | Generic FET, not an MPN. #34 previously reported missing footprints; some now have a footprint, still no MPN. |
| D5, D7 | D | Placeholder diode. |
| LED1 | LED | Indicator, no MPN. |
| R1202N723A-TR-FE1 | ~ | Symbol name looks like a Ricoh/Nisshinbo boost MPN; Value is empty. |
| SW6 | CHP-041B | Piano DIP still present; see #77 notes in ERC-DRC-NOTES.md. |
| BAT2 | battery_37V3500mAhLP685077JU | Capacity/voltage present; datasheet URL missing. |
| U11 | BQ25792RQMR | MPN in Value, manufacturer present, datasheet URL empty. |
| U2 | TPS650250RHBR | MPN in Value, datasheet empty. Footprint name says `IC_ADS125H01IRHBT` — possible footprint/symbol mismatch. |

## TODO — remaining gaps

| Sheet | Ref | Missing |
|---|---|---|
| flashlight | U5 | Exact Lumileds MPN (datasheet URL is a generic Lumileds asset) |
| audio | U7 | Datasheet URL empty (MPN in Value). Sheet is IN PROGRESS (#19) — leave to that work. |
| audio | MK1 | Datasheet is a DigiKey media URL; MP is SPH0645LM4H-B |
| GSM-GPS | U1 vs U9 | Two LTE modules still on one sheet (`EG25GGC-128-SGNS` and `EC25VFA-512-STD`). Documented only; not deleted. |
| USB-C | TVS-PUSB2 | Value `~` |
| cm5-carrier | C1–C4 | `0.33 µF coupling cap` — no voltage; **do not fill without the USB maintainer** |
| cm5-carrier | R1 | Value `thermistor` only; lib_id is `SPIRIT-components:thermistor`. Library also has unused `thermistor-ERT-JZEG103FA.kicad_sym` — not this symbol, MPN not copied. |

## Suggested next atomic PRs (not this one)

1. Flashlight U5: pick a stocking Lumileds 1 W flash LED, add symbol/footprint/step if the current footprint does not match.
2. Apply `docs/patches/{vibration,GSM-GPS,USB-C,screen,fingerprint,cm5-carrier}.kicad_sch.patch` in KiCad and commit the resulting `.kicad_sch` files.
3. One power-rail worth of passives **after** #91, copying the `1K-05W-0805-RES_ERJ…` pattern, Panasonic then Yageo, 0805 preferred per CONTRIBUTING.md.
