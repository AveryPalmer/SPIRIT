# SPIRIT DIY build guide (draft)

Upstream issue: [SPIRIT-org/SPIRIT#98](https://github.com/SPIRIT-org/SPIRIT/issues/98).
Wiki stub: [DIY build guide](https://github.com/SPIRIT-org/SPIRIT/wiki/DIY-build-guide) (“Coming soon”).

This is a **written draft from the files that actually exist**, not a claim that a beginner can finish a working phone this week. No physical board was assembled for this contribution. Wiki text used for module names is CC BY-SA 4.0.

If you have never reflowed 0.4 mm-pitch QFN or an LGA cellular module, **stop after the “What you can do now” section** and wait for a maintainer video, as the wiki promised.

## What exists vs what does not

| Piece | In this repo / wiki | Blocked |
|---|---|---|
| Carrier schematics + PCB | `EDA-kicad/cm5-carrier.kicad_pro` and sheets listed below | Power schematic IN PROGRESS ([#91](https://github.com/SPIRIT-org/SPIRIT/issues/91)); audio IN PROGRESS ([#19](https://github.com/SPIRIT-org/SPIRIT/issues/19)) |
| Parts / cost | `docs/PARTS.md`, `docs/COST.md` | Many passives have no wattage/voltage; do not order those lines |
| Chassis CAD | `mechanical/Spirit-Body.FCStd` (FreeCAD) | Full aluminium chassis / drawings IN PROGRESS ([#13](https://github.com/SPIRIT-org/SPIRIT/issues/13)) |
| OS image | Wiki: Yocto layer **meta-spirit**; Atlas discontinued | No flashable phone image in this hardware repo |
| LTE bring-up | EG25 symbols | Schematic has **two** LTE parts; firmware/drivers not in this repo |
| This guide as a video | Wiki plan | Not recorded |

KiCad sheets in `EDA-kicad/cm5-carrier.kicad_pro`: Root, USB C, Screen, GSM-GPS, Fingerprint, Audio, Power, Camera, Buttons, Vibration, Flashlight.

Open the **project file** `EDA-kicad/cm5-carrier.kicad_pro` in the current major KiCad (files are generator_version 9.0). Do not open orphan sheets in isolation if you plan to update the PCB.

## What you can do now (no soldering)

1. Read [CONTRIBUTING.md](../CONTRIBUTING.md) and the [SPIRIT wiki](https://github.com/SPIRIT-org/SPIRIT/wiki).
2. Clone or fork the hardware repo; install **KiCad 9**.
3. Open `EDA-kicad/cm5-carrier.kicad_pro`. Export a BOM (File → Export → BOM). Compare it to `docs/PARTS.md`.
4. Read `docs/ANNOTATION-TODO.md` before buying passives.
5. Optional: open `mechanical/Spirit-Body.FCStd` in FreeCAD and 3D-print a **fit check** only. Do not drill a finished aluminium body from this file until #13 lands.
6. Optional: follow [SPIRIT-org/meta-spirit](https://github.com/SPIRIT-org/meta-spirit) for OS bring-up on a **CM5 IO board**, which is a better first software target than an unfinished phone PCB.

## Skills and tools (when the PCB is orderable)

You will eventually need:

- KiCad 9, Git, a USB microscope or at least a 10× loupe
- Hot-air / stencil / reflow oven suitable for LGA (EG25) and 0.4 mm QFN (BQ25792)
- ESD strap, flux, 0.15 mm solder paste, 0805-capable tweezers (CONTRIBUTING.md prefers 0805 or larger)
- 4-wire lab PSU, current-limited, **before** connecting a LiPo
- CM5 official datasheet: https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf
- Quectel EG25-G hardware design guide (from Quectel; account may be required)

This is not a through-hole Arduino kit.

## Suggested build order (future, when files are frozen)

Do **not** follow this as a shopping recipe today. It is the order that matches the hardware, so a later video can reuse it.

### 1. Freeze and export

- Maintainer signs off power (#91) and audio (#19).
- Schematic and PCB synced (CONTRIBUTING.md item 8).
- Export Gerbers, IPC-2581 or ODB++, BOM, pick-and-place, 3D STEP from KiCad.
- Re-run ERC/DRC; see `docs/ERC-DRC-NOTES.md`.

### 2. PCB fabrication

- Board outline in the wiki: **82 mm × 155 mm**.
- Confirm layer count and impedance (USB 3, CSI, PCIe if used) with the PCB house. That stackup is not documented as a fab note in-repo yet.

### 3. SMT — power first, no battery

Populate, at minimum, USB-C input protection, BQ25792 (or the charger that #91 keeps), 5 V / 3.3 V rails, and test pads.

Bring-up:

1. No CM5, no battery, no display.
2. Current-limited 5 V on VBUS (start ~100 mA limit).
3. Check SYS / 3.3 V / 1.8 V against the **frozen** power schematic, not against memory.
4. Only then raise the current limit.

### 4. Compute Module

Fit the two 100-pin connectors (`10164227-1001A1RLF` as named on `Module1`). Seat a **wireless** CM5 if you want the wiki Wi-Fi/BT feature.

First boot can be the stock Raspberry Pi OS on eMMC via `rpiboot`, or a meta-spirit image, on the bench — not inside a closed chassis.

### 5. USB-C, buttons, storage

USB-C sheet: Hirose CX90MW9, ESD `PESD5V0C1USFYL`. Buttons SW2–SW5 are E-Switch TL3330AF260QG (PROG, VOL−, VOL+, POW) on GPIOs 17 / 4 / 3 / 2 as labelled.

### 6. Display and camera

- Screen: Hirose FH72-31S-0.3SHW (`DIS1`) + the 5.5" AMOLED the wiki names. Panel pinout must match that 31-pin 0.3 mm connector; **verify against the panel datasheet before buying a random 5.5" OLED**.
- Camera: 15-pin 1 mm FPC `F52Q-1A7H1-11015` (`U6`) + an Arducam CSI module. CAM-SWITCH is a global label into the power sheet.

### 7. Audio, mic, speakers, vibration, flashlight

Audio is IN PROGRESS. Speakers are CUI CMR-15062S-67. Mic is Knowles SPH0645LM4H-B (I2S). Vibration PUI HD-EMB1205 with flyback `1N4007W-T`. Flashlight is a Lumileds LED switched by BSS816NW; the schematic itself still asks whether a series LED resistor is required — **do not ignore that note**.

### 8. Cellular / GNSS

Populate **one** EG25-G (maintainer: EG25GGB-256-SGNS). Fit the Amphenol SIM holder. Antennas and regulatory testing are out of scope of a first DIY unit; transmitting without the right certification can be illegal in your country.

Privacy power-cut switches (wiki table: mic, GPS/GSM, camera, battery) live on the power sheet. This fork still shows piano `CHP-041B` rather than the Nidec CSS slides in #77. Wait for #91/#77 before wiring privacy switches.

### 9. Fingerprint

Connector `J4` only. Buy the sensor that matches that pinout; the wiki’s 8×8 mm module is not an MPN in KiCad.

### 10. Battery last

Wiki battery is 3.7 V, 3500 mAh, user-swappable. `BAT2` is named `battery_37V3500mAhLP685077JU`.

- Confirm charger regulation and thermistor `R1` **before** a live pack.
- Use a current-limited supply as a fake battery first.
- LiPo fire safety is on you. There is no protection-IC audit in this draft.

### 11. Chassis

Print or machine only after PCB dimensions and connector heights are frozen. Issue #13 is the chassis source of truth, not this paragraph.

### 12. OS

See the wiki Operating-system page and https://github.com/SPIRIT-org/meta-spirit. This hardware repo does not ship a phone UI.

## Safety

- Current-limit everything until rails are measured.
- Do not hot-plug the CM5.
- Do not operate LTE at full power against your head on an uncertified prototype.
- The `external-addons/taser` tree is **not** part of this build. Do not build weapon add-ons.

## When this guide can drop the “draft” label

- #91 power signed off and PCB regenerated
- #19 audio signed off
- #13 chassis drawings published
- One full ERC+DRC clean run in KiCad 9
- One documented bring-up log from a real board (photos, voltages, current)
- A flashable OS image with panel + touch + modem notes
