# WK7 software for LOCKED bootloaders — experimental

> ## ⚠ EXPERIMENTAL — UNTESTED ON ANY LOCKED DEVICE
>
> **No WK7 with a locked bootloader has ever been tested with these tools.**
> Every hardware observation here comes from a unit whose bootloader was already
> unlocked. See [docs/locked.md](docs/locked.md) for exactly what is known,
> what is inferred, and what is unknown.

A parallel toolkit for WK7 owners whose bootloader is **locked** and who cannot
unlock it. The main project targets unlocked units; this folder exists because
a locked unit can still run the software stack — just not the firmware.

## What this can and cannot do

| | Unlocked unit | Locked unit |
|---|---|---|
| Install the stack into `/data` | Yes, verified | Untested, probably yes |
| AirPlay 2 / Spotify / moOde / dashboard | Yes, verified | Untested, probably yes |
| Auto-start at power-on | Yes | **No** |
| Slot B firmware work | Yes | **No** |

The stack lives in `/data`. The bootloader lock governs `fastboot`, not
block-device writes, so root access is the only real requirement.

Auto-start is impossible while locked: it needs a modified `vbmeta_b`, which a
locked bootloader refuses to accept. Start the stack manually instead.

## Scripts

| Script | Purpose | Needs device root | Destructive |
|---|---|---|---|
| `install-locked.sh` | Install the stack; writes **only** to `/data` | yes | no |
| `00_probe.sh` | Identify device, mode, unlock state, build posture | no | no |
| `01_backup.sh` | Dump critical partitions | yes | no |
| `02_restore.sh` | Write partitions back (brick recovery) | yes | **YES** |
| `03_flash_adb_root.sh` | Flash boot/system without fastboot | yes | **YES** |
| `04_edl_enter.sh` | Enter EDL 9008 mode | n/a | no |
| `05_edl_firehose.sh` | Flash over EDL (needs LG-signed loader) | n/a | **YES** |
| `exploits/00_triage.sh` | Enumerate escalation options | no | no |
| `exploits/01_generic_escalation.sh` | Writable-path escalation chain | partial | **YES** |
| `exploits/02_cve_scout.py` | Map kernel version to CVE candidates | no | no |

`install-locked.sh` and `00_probe.sh` are read-only or `/data`-only and safe to
run. Destructive scripts require typing the literal word `YES`.

## Quick start

```bash
cd WK7-software-for-locked-bootloader-EXPERIMENTAL

# Always start here. Read-only, works as a plain ADB shell, no root needed.
./install-locked.sh <speaker-ip> --probe

# If the probe reports root available:
./install-locked.sh <speaker-ip> --stage1 /path/to/stage1

# Start the stack (required after every power-on while locked):
./install-locked.sh <speaker-ip> --start --stage1 /path/to/stage1
```

`--probe` tells you which of three rungs you are on: ADB reachable, root
available or not, and what to do next. On a locked unit it is almost always the
only step you can run.

## Known hazards

**Other devices answer on port 5555.** A Google Home on the same network will
respond to `adb connect` just as readily as the speaker. Both `install-locked.sh`
and the main project's `install.sh` verify `ro.product.model` before writing
anything. Do not remove that check.

**Unlocked units should use the other folder.** If
`getprop ro.boot.vbmeta.device_state` returns `unlocked`, use
`WK7-software-for-unlocked-bootloader/` — it is better tested, supports
auto-start, and has the full feature set including slot B firmware work.

**No kernel exploit is included.** `exploits/` contains a triage pipeline and a
CVE shortlist, not a working privilege-escalation PoC. See
[docs/KERNEL.md](docs/KERNEL.md) for why, and for the prerequisites any real
attempt would need.

## Hardware halt & USB switch — real attempt results on a retail locked WK7

> **Status: FAILED — the front-PCB halt pads did not stop the boot on this retail
> unit. USB never enumerated on the host. This section records the exact pads
> attempted and the observed results so nobody re-runs the same dead-end.**
>
> Date of attempt: **2026-11-29**. Photos below are of the same opened retail unit.
> The goal was to halt the SoC in Fastboot/EDL (so the USB controller stays on)
> and then flip the `IC502` MICOM USB switch via `R708` to route the
> `"SERVICE ONLY"` micro-USB port to this PC. That is the only way to get a
> locked retail unit to talk to a host over USB, per [docs/locked.md](docs/locked.md).

### Context

Retail locked WK7: `user` / `release-keys` build (`ro.debuggable=0`), Linux
3.10.49 / Android Things 0.4.5. Once Android boots it sets
`/sys/class/android_usb/android0/enable = 0` and the SoC USB controller powers
down — so `R708` alone is useless unless the device is first halted in
Fastboot/EDL. The halt is therefore a strict prerequisite.

Two documented halt methods exist (see the `wk7-reforged-flashing` skill and
[docs/locked.md](docs/locked.md)):

- **Back PCB `KEY` pad** (preferred) — short to GND while applying 19 V, hold ~2 s.
- **Front PCB `TP401`** (fallback) — apply 19 V, wait ~1 s, short `TP401` to GND ~1 s.

**Constraint on this attempt: the main PCB was NOT to be removed** to reach the
back-base `KEY` pad, so only the front-PCB pads could be exercised.

![Full front PCB overview of the opened retail WK7](docs/assets/wk7_board_small.jpg)
*Full unannotated front-PCB overview of the opened retail WK7 (board `EBR85799604`) with the Wi-Fi/BT daughterboard folded to the left. Visible ICs include the Qualcomm `APQ8009` SoC (`IC300`), SK Hynix `H9TQ64A8GTCC` eMCP (`IC400`), Qualcomm `PM8916` PMIC (`IC200`), `IC700` (`100GEA` MICOM), `IC502` USB switch, and the Burr-Brown `88CP5F1G4` audio amplifier (`IC600`).*

![Annotated front PCB map showing GND, TP401, IC700, and R708/R752](docs/assets/wk7_switch_usb_map.jpg)
*Annotated front-PCB probe map marking the points targeted in this session: the top-left mounting screw copper ring (`GND`, green circle), the `TP401` halt fallback pad below `IC400` (`STEP 2`, cyan circle), the `IC700` (`100GEA`) MICOM chip (yellow box), and the `R708`/`R752` 3.3 V TXD USB-switch probe point at `IC700`'s bottom-right corner (`STEP 3`, red circle).*

### Pads attempted & observed results

| Pad / point | Location | Method used | Observed result |
|---|---|---|---|
| **`R708` / `R752`** (USB-switch probe) | Front PCB, `IC700` `100GEA` corner | Insulated probe, 3.3 V on FTDI, **not** full-signal → only touched during `--switch-usb` loop | No USB device ever appeared on the host bus |
| **`TP401`** (halt fallback) | Front PCB, below `IC400`, next to `R400` | 19 V power → wait ~1 s → short to GND ~1 s | Device **booted normally** (LEDs/sound); no halt |
| **`TP401`** repeated | Front PCB | Same sequence, several reboots | Device **still booted normally** every time |
| **`TP110`** (alternate) | Front PCB, larger ringed pad left of `TP401` | Held to GND across the whole 19 V power-on (zero-timing) | Device **booted normally**; still no halt |

![Side-by-side close-ups of TP401/TP110 and R708/R752](docs/assets/wk7_switch_usb_zooms.jpg)
*Side-by-side macro close-ups of the front-PCB probe points. **Left:** `TP401` (cyan circle) next to `R400`, directly below `IC300`/`IC400`, with the larger ringed `TP110` pad immediately to its left. **Right:** `R708` / `R752` (red circle) in the SMD resistor row beneath the bottom-right corner of `IC700` (`100GEA`).*

![Unannotated close-up of IC700 (100GEA) and R708/R752](docs/assets/wk7_zoom_ic700.jpg)
*Unannotated macro close-up of `IC700` (`100GEA` / `B13U212`, marked with the blue factory dot) showing the `R708` and `R752` silkscreen labels and SMD resistors along its lower-right edge next to `C126`, `C127`, and `C129`.*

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

### What this rules out / rules in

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
  does *not* require a halt — it bypasses `IC502` entirely (see [docs/locked.md](docs/locked.md)).
  It remains a viable local path independent of this failed halt attempt.

![Close-up of TP514 and TP515 UART console pads below IC300](docs/assets/wk7_zoom_tp514_tp515.jpg)
*Unannotated macro close-up of the `1.8V` UART console test pads **`TP514`** and **`TP515`** (the two tinned via pads directly to the right of their silkscreen labels) below `IC300` (`QUALCOMM APQ8009`), next to `R205`/`R206`/`R208`, `BBCLK`, `PS_HOLD`, and `TP210`. Untouched during this session.*

![Coordinate grid overlay of the TP514 and TP515 UART pads](docs/assets/wk7_grid.png)
*50-pixel coordinate grid overlay of the `TP514`/`TP515` UART pad close-up (`IC300` region) for precise pad localization (`TP514` pad near `(405, 285)` and `TP515` pad near `(365, 365)`).*

## Documentation

- [docs/locked.md](docs/locked.md) — the locked-device path, what is verified, the blocking unknown
- [docs/findings.md](docs/findings.md) — verified Wi-Fi, Cast, and BLE GATT access attempts on a locked retail unit (what works vs. what does not)
- [docs/EDL.md](docs/EDL.md) — EDL 9008 and the firehose loader requirement
- [docs/KERNEL.md](docs/KERNEL.md) — escalation triage and CVE shortlist
- [docs/unauthenticated-api.md](docs/unauthenticated-api.md) — the unauthenticated local Cast/setup API found on locked retail units
- [lib/common.sh](lib/common.sh) — device constants and the verified partition table
- [../README.md](../README.md) — top-level project README and opened-PCB hardware probe guide

## Backups

Backups are written to `backups/` inside this folder and are gitignored. That
directory holds verbatim LG firmware images (`aboot`, `boot`, `system_b`,
`vbmeta`, …), which are LG-copyrighted and must never be committed or uploaded.
