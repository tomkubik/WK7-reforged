# Hardware halt & USB switch — real attempt results on a retail locked WK7

> **Status: FAILED — the front-PCB halt pads did not stop the boot on this retail
> unit. USB never enumerated on the host. This document records the exact pads
> attempted and the observed results so nobody re-runs the same dead-end.**
>
> Date of attempt: **2026-11-29**. Photos below are of the same opened retail unit.
> The goal was to halt the SoC in Fastboot/EDL (so the USB controller stays on)
> and then flip the `IC502` MICOM USB switch via `R708` to route the
> `"SERVICE ONLY"` micro-USB port to this PC. That is the only way to get a
> locked retail unit to talk to a host over USB, per `docs/locked.md`.

---

## Context

Retail locked WK7: `user` / `release-keys` build (`ro.debuggable=0`), Linux
3.10.49 / Android Things 0.4.5. Once Android boots it sets
`/sys/class/android_usb/android0/enable = 0` and the SoC USB controller powers
down — so `R708` alone is useless unless the device is first halted in
Fastboot/EDL. The halt is therefore a strict prerequisite.

Two documented halt methods exist (see the `wk7-reforged-flashing` skill and
`docs/locked.md`):

- **Back PCB `KEY` pad** (preferred) — short to GND while applying 19 V, hold ~2 s.
- **Front PCB `TP401`** (fallback) — apply 19 V, wait ~1 s, short `TP401` to GND ~1 s.

**Constraint on this attempt: the main PCB was NOT to be removed** to reach the
back-base `KEY` pad, so only the front-PCB pads could be exercised.

---

## Pads attempted & observed results

| Pad / point | Location | Method used | Observed result |
|---|---|---|---|
| **`R708` / `R752`** (USB-switch probe) | Front PCB, `IC700` `100GEA` corner | Insulated probe, 3.3 V on FTDI, **not** full-signal → only touched during `--switch-usb` loop | No USB device ever appeared on the host bus |
| **`TP401`** (halt fallback) | Front PCB, below `IC400`, next to `R400` | 19 V power → wait ~1 s → short to GND ~1 s | Device **booted normally** (LEDs/sound); no halt |
| **`TP401`** repeated | Front PCB | Same sequence, several reboots | Device **still booted normally** every time |
| **`TP110`** (alternate) | Front PCB, larger ringed pad left of `TP401` | Held to GND across the whole 19 V power-on (zero-timing) | Device **booted normally**; still no halt |

**The decisive test:** `TP401` and `TP110` were each held to GND for the entire
power-on sequence (zero timing window), and the unit **still booted normally**.
That rules out a timing error and strongly suggests those pads are not wired to
anything that gates the boot on this retail revision (or the interconnect to the
trigger is no-connects on this PCB variant).

In all states the speaker booted into the retail Android OS. Because Android
then disables the SoC USB controller, the `IC502` switch — even if it flipped on
`R708` — has nothing on its downstream side to expose. That is why the host USB
bus stayed empty (only the PC's Logitech gear, RØDE mic, and the FTDI UART
adapter ever showed in `lsusb`; never `18d1:d00d` Fastboot or `05c6:9008` EDL).

---

## What this rules out / rules in

- ❌ **Front-PCB halt (`TP401`/`TP110`) on this retail unit does not work.** The
  documented fallback that works on some opened retail PCBs does not halt *this*
  one. Do not repeat it.
- ❌ **USB enumeration cannot be reached without a working halt.** `R708`/`R752`
  flipping does not help while Android boots.
- ⚠️ **Untested on this unit (blocked by the no-mainboard-removal constraint):**
  the back-base **`KEY`** pad. It remains the only documented halt that bypasses
  the front-PCB pads entirely and is the preferred method in the skill. If the
  constraint is ever lifted, it is the next thing to try before concluding the
  hardware halt is impossible.
- ℹ️ The **`1.8V` UART console (`TP514`/`TP515`)** sits on the same front PCB and
  does *not* require a halt — it bypasses `IC502` entirely (see `docs/locked.md`).
  It remains a viable local path independent of this failed halt attempt.

---

## Photos

- [`assets/wk7_board_small.jpg`](assets/wk7_board_small.jpg) — full front PCB overview.
- [`assets/wk7_grid.png`](assets/wk7_grid.png) — board labelled with the pad locations referenced above.
- [`assets/wk7_switch_usb_map.jpg`](assets/wk7_switch_usb_map.jpg) — annotated `R708`/`R752`/`IC700` (USB-switch probe point).
- [`assets/wk7_switch_usb_zooms.jpg`](assets/wk7_switch_usb_zooms.jpg) — close-ups of the USB-switch probe points.
- [`assets/wk7_zoom_ic700.jpg`](assets/wk7_zoom_ic700.jpg) — `IC700` (`100GEA`) region.
- [`assets/wk7_zoom_tp514_tp515.jpg`](assets/wk7_zoom_tp514_tp515.jpg) — UART console pads (untouched this session).