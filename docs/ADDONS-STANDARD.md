# SPIRIT add-ons standard (draft)

Upstream issue: [SPIRIT-org/SPIRIT#88](https://github.com/SPIRIT-org/SPIRIT/issues/88) (documentation/wiki, good first issue).
Related: [#49 Addons/external modules](https://github.com/SPIRIT-org/SPIRIT/issues/49) is labelled **IN PROGRESS** and is not overridden here.

This document is a **proposal for discussion**, not a frozen connector. Mechanical attach is owned by the chassis team ([#13](https://github.com/SPIRIT-org/SPIRIT/issues/13)). Nothing here authorizes adding a new connector to the carrier PCB without a separate, small schematic PR.

Existing placeholder trees live under `external-addons/` (FM-radio, SDR-recorder, barcode-scanner, external-battery, infrared-LED, mad-maker-i2c-expander, mosquito-bite-healer, plasma-lighter, taser). Most are empty or a one-line readme. This standard is how a *future* addon should look so those folders can be filled without each author inventing a pinout.

Weapon-style addons (including the `taser` folder) are out of scope for this standard and should not be designed against it.

## Goals

Taken from #88:

- Power lane (5 V and/or 3.3 V) of **at least 1–2 W**
- GND
- A simple data lane: **I2C required**, UART optional
- **SYS** (system power, see the power schematic) for external-battery addons only
- Protection on every exposed pin (overcurrent, overvoltage, reverse polarity)
- A rear attach that is secure and tool-light
- Inspiration: Pine64-style pogo + magnet, Berg, or a small USB-C (Framework-like). USB-C as the *only* addon bus is deferred (community comment: too complex for v1).

## Electrical proposal (v0 — not in the PCB yet)

Eight contacts, phone male / addon female (as #88 suggested), 2.54 mm or pogo:

| Pin | Name | Phone side | Addon side | Protection (phone) |
|---:|---|---|---|---|
| 1 | GND | Carrier GND | Return | — |
| 2 | VADD_5V | 5 V from a **dedicated** current-limited switch, not raw USB VBUS | Addon 5 V in | PTC or eFuse ≥ 2 W (400 mA @ 5 V) plus reverse FET |
| 3 | VADD_3V3 | 3.3 V, similarly limited (~300 mA) | Optional 3.3 V | Same |
| 4 | SYS_OPT | **NC by default.** Only the external-battery addon may request a stuffed SYS pin | External pack | Back-to-back FET + ideal-diode; never a raw dump onto SYS |
| 5 | SDA | CM5 I2C, 3.3 V, 4.7 kΩ pull-up on the phone | I2C | Series 100 Ω + ESD (e.g. same family as `PESD5V0C1USFYL`) |
| 6 | SCL | same | I2C | same |
| 7 | TX_OPT / ID | GPIO / UART TX, or short to GND via ID resistor | Optional UART or ID | Series 100 Ω + ESD |
| 8 | RX_OPT / INT | GPIO / UART RX / addon IRQ | Optional | same |

Notes:

- 1–2 W is **2 W max**, not a promise of 2 W while the battery is empty. USB-C PD into an addon is v2 (community comment on #88).
- I2C address space: addon MCUs should default to 0x3A–0x3E and document the address in the addon README. Conflict table lives with the addon, not in the kernel.
- Do not put USB 2.0 D+/D− on this first connector (reserved for a later USB-C addon port).
- Do not put raw battery (VBAT) on the connector. SYS is the only pack-related pin, and it is optional.
- Magnet polarity: phone north on the top-left boss if magnets are used, so addons cannot mate upside-down. Final geometry waits for chassis.

This is electrically a **protected I2C dongle**, which matches the `mad-maker-i2c-expander` idea and the infrared-LED addon, without requiring custom kernel drivers (userspace `/dev/i2c-*` is enough for v1). Custom drivers remain optional, as discussed on #88.

## Mechanical proposal (v0)

Until #13 publishes attach points:

- Keep the addon PCB ≤ 50 mm × 80 mm × 8 mm so a 3D-printed rear shell from `mechanical/Spirit-Body.FCStd` can grow a pocket.
- Two M2 screws **or** a sliding Berg / pogo block, not glue.
- Pogos: ≥ 1 A peak per power pin if 2 W @ 5 V is required through one pin; otherwise double-up VADD_5V on two pogos and treat them as one net.
- No addon should cover the camera, flashlight, or fingerprint window.

## Documentation each addon must include

Copy this into `external-addons/<name>/README.md` (English only):

1. Purpose and why it is not already on the carrier
2. Pin map vs the table above (mark unused pins NC)
3. Power budget (mA @ 5 V and 3.3 V, sleep and peak)
4. I2C address, registers or a link to a public protocol
5. Schematic + KiCad sources, symbols, footprints, 3D models (CONTRIBUTING.md)
6. MPN, datasheet URL, DigiKey or LCSC link for every new part ([Suggesting new parts](https://github.com/SPIRIT-org/SPIRIT/wiki/Suggesting-new-parts))
7. How to test on a CM5 IO board **before** the phone PCB exists
8. Safety notes (IR LEDs, heaters, RF)

The infrared-LED readme today is only “to do: provide an explanation…”. That folder is the first candidate to fill against this template, not this PR (keep PRs atomic).

## What this PR does not do

- No new connector on `power.kicad_sch` or the PCB (power is IN PROGRESS).
- No magnet CAD.
- No kernel driver.
- No endorsement of high-voltage or weapon addons.
