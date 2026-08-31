# Schematic annotation patches (upstream #64)

These patches add Datasheet URLs, MPN, and Manufacturer fields on small sheets. They do **not** change nets, pin maps, footprints, or electrical values.

The `.kicad_sch` files themselves are not rewritten in this PR: buttons is ~25 KB and flashlight is ~70 KB (embedded PNG). The GitHub write path used here cannot send those blobs reliably. Apply from the repository root against current `main`:

```
git apply docs/patches/buttons.kicad_sch.patch
git apply docs/patches/camera.kicad_sch.patch
git apply docs/patches/flashlight.kicad_sch.patch
```

Then open the sheets in KiCad so the schematic and any cached library copies stay in sync. Do not apply to a dirty tree.

## What each patch uses (nothing invented)

| Sheet | Ref | MPN | Datasheet |
|---|---|---|---|
| buttons | SW2–SW5 | `TL3330AF260QG` (already the symbol name) | [E-Switch TL3330 series](https://www.e-switch.com/product/tl3330-series-smt-right-angle-tactile-switch/) |
| camera | U6 | `F52Q-1A7H1-11015` (already the connector Value) | [Amphenol product page](https://www.amphenol-cs.com/product/f52q1a7h111015.html) |
| flashlight | Q1 | `BSS816NWH6327XTSA1` (already the symbol lib_id) | [Infineon BSS816NW datasheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-bss816nw-ds-en.pdf) |
| flashlight | R2 | `ERJP06J102V` (already encoded in Value `1K-05W-0805-RES_ERJP06J102V`) | skipped (resistors per #64) |
| flashlight | U5 | **not filled** | existing Lumileds URL kept; exact LED MPN unknown |
