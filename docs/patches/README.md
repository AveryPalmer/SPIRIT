# Schematic annotation patches (upstream #64)

These patches add Datasheet URLs, MPN, and Manufacturer fields. They do **not** change nets, pin maps, footprints, or electrical values.

## Already applied on `finish-dev` sheets

`buttons.kicad_sch`, `camera.kicad_sch`, and `flashlight.kicad_sch` already contain the Datasheet/MPN/Manufacturer fields on this branch. The matching patches in this directory are historical and should not be re-applied to a tree that already has those fields.

| Sheet | Ref | MPN | Datasheet |
|---|---|---|---|
| buttons | SW2–SW5 | `TL3330AF260QG` (already the symbol name) | [E-Switch TL3330 series](https://www.e-switch.com/product/tl3330-series-smt-right-angle-tactile-switch/) |
| camera | U6 | `F52Q-1A7H1-11015` (already the connector Value) | [Amphenol product page](https://www.amphenol-cs.com/product/f52q1a7h111015.html) |
| flashlight | Q1 | `BSS816NWH6327XTSA1` (already the symbol lib_id) | [Infineon BSS816NW datasheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-bss816nw-ds-en.pdf) |
| flashlight | R2 | `ERJP06J102V` (already encoded in Value `1K-05W-0805-RES_ERJP06J102V`) | skipped (resistors per #64) |
| flashlight | U5 | **not filled** | existing Lumileds URL kept; exact LED MPN unknown |

## Large sheets (apply if the `.kicad_sch` was not rewritten)

KiCad files above ~70 KB may be stored as patches instead of rewritten blobs. Apply from the repository root against current `finish-dev`:

```
git apply docs/patches/GSM-GPS.kicad_sch.patch
git apply docs/patches/USB-C.kicad_sch.patch
git apply docs/patches/fingerprint.kicad_sch.patch
git apply docs/patches/cm5-carrier.kicad_sch.patch
```

`vibration.kicad_sch` and `screen.kicad_sch` are small enough to rewrite on the branch; use the matching patch only if those files were not updated.

| Sheet | Ref | MPN | Datasheet |
|---|---|---|---|
| vibration | Q2 | `BSS816NWH6327XTSA1` (lib_id matches flashlight Q1) | [Infineon BSS816NW](https://www.infineon.com/assets/row/public/documents/24/49/infineon-bss816nw-ds-en.pdf) |
| vibration | D2 | `1N4007W-T` (MP `1N4007W` already present) | [Rectron 1N4001W–1N4007W](https://www.rectron.com/public/product_datasheets/1n4001w-1n4007w.pdf) |
| GSM-GPS | U1 | `EG25GGC-128-SGNS` (already in Value) | [Quectel EG25-G spec](https://www.quectel.com/content/uploads/2024/03/Quectel_EG25-G_LTE_Standard_Specification_V1.6-1-1.pdf) |
| GSM-GPS | U9 | `EC25VFA-512-STD` (already in Value) | [Quectel EC25 series](https://www.quectel.com/product/lte-ec25-series/) |
| GSM-GPS | J3 | `G85D1160022HHR` (already in Value; Amphenol, not Quectel) | [Amphenol G85D1160022HHR](https://www.amphenol-cs.com/product/g85d1160022hhr.html) |
| USB-C | J2 | `CX90MW9-24P1` (from Value) | [Hirose CX90MW9-24P1](https://www.hirose.com/product/p/CL0480-1041-0-00) |
| USB-C | TVS-PUSB2 | skipped (Value `~`) | — |
| screen | DIS1 | `FH72-31S-0.3SHW` (already MP) | [Hirose FH72-31S-0.3SHW](https://www.hirose.com/product/p/CL0580-5102-0-00) |
| fingerprint | J4 | `1-2328702-0` (was in Datasheet field) | [TE 1-2328702-0](https://www.te.com/en/product-1-2328702-0.html) |
| cm5-carrier | Module1 | no SKU (not implied) | [CM5 datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf) |
| cm5-carrier | R1 / C1–C4 | not filled | R1 lib_id is generic `thermistor`; C1–C4 voltage not invented |
