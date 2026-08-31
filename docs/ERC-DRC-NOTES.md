# KiCad ERC / DRC notes (from files, not a live run)

Upstream: [SPIRIT-org/SPIRIT#34](https://github.com/SPIRIT-org/SPIRIT/issues/34).

KiCad is **not** installed in the environment that produced this note, so ERC/DRC were **not executed**. This is a file-level review of the warnings listed in #34 plus what the current schematic text still shows. A real KiCad 9 ERC/DRC on `EDA-kicad/cm5-carrier.kicad_pro` is still required.

Maintainer comment on #34 (2025-08-15): DRC/ERC will be taken into account later as issues are fixed. Many of the original errors were “cannot add … (no footprint assigned)” during Update PCB from schematic.

## Original #34 list vs current files

### Symbol pin vs footprint pad (Update PCB warnings)

| #34 message | What the files show now |
|---|---|
| DIS1 pad S1 / S2 (no pin in symbol) | `DIS1` is Hirose FH72-31S-0.3SHW. Shield/hold-down pads on the footprint often have no schematic pin. Typical fix: add `S1`/`S2` to the symbol or exclude those pads from net assignment. **Still likely.** |
| J4 pad 11 / 12 (no pin 11/12 in symbol) | Fingerprint `J4` value `FINGER`, footprint `SPIRIT-footprints:10PIN`. A 10-pin symbol vs a 12-pad footprint (mounting pads) would produce this. **Still likely.** |
| SW2–SW5 pads 3 and 4 (no pins 3/4) | Buttons schematic symbols expose pins **1 and 2 only**. The TL3330 footprint is a 4-solder-pad gull-wing with two pairs internally shorted. KiCad warns unless the symbol has four pins or the extra pads are no-net. Electrical function is still SPST. **Still likely; not a wiring bug by itself.** |
| U5 pad 3 (no pin 3) | Flash LED footprint `LUMILED-DIODFN449X305X210-3N` is 3-pad (thermal). Schematic LED symbol on the sheet has pins 1 and 2. **Still likely.** |
| U7 pads 34–38 | Audio codec `TLV320AIC3204IRHBR` is a 32-pin VQFN. Extra footprint pads are almost certainly thermal / ID. Audio sheet is IN PROGRESS (#19). |
| U8 pads 4, 15, 34–38 | No `U8` placed-symbol ref in the parsed sheets. May have been removed or renamed since Aug 2025. Re-run Update PCB to confirm. |

### “Cannot add … (no footprint assigned)” from #34

Parsed **placed** symbols that still have an empty Footprint property (power sheet unless noted). This matches the spirit of #34 and is why Update PCB still cannot fully sync.

Power, empty footprint (non-exhaustive; see `ANNOTATION-TODO.md` for values):

- Many C19–C52, L1–L6, R16–R34 (except those on the ERJP06 footprint)
- `R1202N723A-TR-FE1`

Placed symbols that **now have** a footprint (so the original #34 line may be stale): Q3–Q10 family, D5, R4, R11, U11 (`BQ25792RQMR:QFN40P400X400X100-29N` — #34 said that library was missing; the footprint name is still a non-`SPIRIT-footprints` lib, so the project may still fail unless that lib is on disk).

`fp-lib-table` currently only registers `SPIRIT-footprints`. Footprints such as `BQ25792RQMR:QFN40P400X400X100-29N`, `TPS650250RHBR:IC_ADS125H01IRHBT`, `ERJ3EKF6800V:RES_ERJ3EKF6800V`, `CM5IO:Raspberry-Pi-5-Compute-Module` will fail Update PCB unless extra libraries are present (`ComputeModule5-libs/`, local cache, or a missing table entry). **This is a current, file-visible DRC/library issue.**

### Other file-visible schematic problems (not in the #34 paste)

| Issue | Where | Why it matters |
|---|---|---|
| Duplicate LTE modules | GSM-GPS `U1` EG25GGC-128-SGNS and `U9` EC25VFA-512-STD | BOM/cost double count; maintainer wants EG25GGB-256-SGNS only |
| Duplicate `Module1` units | Root CM5 symbol has two units (two 100-pin connectors) — OK if they are units of one symbol; parser saw two placed blocks with the same ref | Confirm annotation |
| `U2` footprint name `IC_ADS125H01IRHBT` on a TPS650250 | power | Likely wrong footprint assignment |
| Fingerprint R15 value 270 kΩ on a 1 kΩ ERJP06J102V footprint/symbol | fingerprint | Library reuse; BOM will order the wrong resistor if grouped by footprint |
| Flashlight notes on-sheet | “should this LED have a series limiting resistor?” / “this equation gives almost 0 Ohms” | Unresolved design question, not an ERC code |
| Global labels | Project-wide | Issue #85 (hierarchical labels) is open; dangling globals will ERC-warn. Not fixed here. |
| `bom_settings` had no MPN column | `cm5-carrier.kicad_pro` | Addressed in this change |

## What was not done

- No KiCad ERC/DRC click-through
- No PCB copper/clearance review of `cm5-carrier.kicad_pcb` (1.6 MB; needs the GUI or `kicad-cli pcb drc`)
- No footprint edits (would desync schematic/PCB if done blindly)
- No power-sheet edits (#91 IN PROGRESS)

## How a reviewer should close #34 later

```text
kicad-cli sch erc EDA-kicad/cm5-carrier.kicad_sch
kicad-cli pcb drc EDA-kicad/cm5-carrier.kicad_pcb
```

Then Update PCB from schematic and fix leftovers in **atomic PRs** (one sheet at a time), footprints first, then pin-count mismatches.

## #77 piano switch (not implemented in this PR)

Issue text: replace the piano (cam, bat, mic, gps/gsm) with **three** Nidec CSS-1211MC, **no battery switch**, correct symbol/footprint/step, check current.

Current `power.kicad_sch` still contains `SW6` **CHP-041B** and **zero** `CSS-1210` / `CSS-1211` strings. A 2025-10-01 maintainer comment said the CSS swap was drawn; it is not on this fork’s `main`. CSS-1211MC / CSS-1210MC are 100 mA @ 12 V switching (Nidec CSS datasheet) — enough for GPIO/enable, **not** enough to hard-switch EG25 VBAT. The maintainer already noted EG25 must be disabled via its regulator, camera via MOSFET. That circuit work belongs on the IN PROGRESS power sheet, not here.
