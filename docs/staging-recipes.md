# Staging recipes

Each recipe makes the panel play the staging sweep at each ignition on. Background: [`staging.md`](staging.md).

## Why a patch

These apps have the staging code, the curve and the readable adaptation `0x22A2`, but they have no write case for
`0x22A2`. Thus no tester can switch staging on. The patch removes the check of the staging byte, so the sweep plays as
if the adaptation were set to 1.

## The change

`DB_3` is the app, `0xF80000`–`0xFFFFFF`. The block offset is the address minus `0xF80000`.

The panel task reads the staging byte (`MOV A,<RAM>`, `52 lo hi`) and jumps past the sweep when it is 0 (`BZ`,
`F0 xx`). The patch changes that `BZ` to 2 × `NOP` (`00 00`). The newer builds read the byte a second time, so that
the "blower display off" coding cannot blank the bar during the sweep. The patch changes that `BZ` too. The older
builds do not have the second read.

| Recipe | ODX it needs | Staging byte (RAM) | `BZ` → `00 00` at block offset | `DB_3` checksum | Tested |
|---|---|---|---|---|---|
| `staging-1k8-0102` | `FL_1K8907044_J_0102` | `0x3657` | `0x7057` `F0 3F`, `0x70A1` `F0 0B` | `1F5A7F6B` → `D6EC5750` | Emulator only |
| `staging-3aa-0102` | `FL_3AA907044___0102` | `0x3721` | `0x6FCF` `F0 3F` | `44768194` → `84D7AC31` | Emulator only |
| `staging-3aa-0303` | `FL_3AA907044___0303` | `0x3719` | `0x6FBA` `F0 3F` | `7A9BADD5` → `81FF7CD0` | Emulator only |
| `staging-3aa-0404` | `FL_3AA907044___0404` | `0x371D` | `0x703E` `F0 3F`, `0x708C` `F0 0B` | `32878EEB` → `DBA3A926` | Emulator only |
| `staging-5c0-0203` | `FL_5C0907044___0203` | `0x3711` | `0x6FCF` `F0 3F` | `B1F096CF` → `7151BB6A` | Emulator only |
| `staging-5c0-0305` | `FL_5C0907044___0305` | `0x36DB` | `0x6FB7` `F0 3F` | `D1A0CDC1` → `05975ECE` | Emulator only |
| `staging-5c0-0505` | `FL_5C0907044___0505` | `0x3679` | `0x701C` `F0 3F`, `0x706A` `F0 0B` | `4CD8A0E5` → `A9575855` | Emulator only |
| `staging-7e0-0614` | `FL_7E0907040___0614` | `0x37A2` | `0x6745` `F0 3F`, `0x67B8` `F0 15` | `65270C93` → `9D2AD5C9` | Real T5 units |
| `staging-7n0-0202` | `FL_7N0907044___0202` | `0x38A3` | `0x71DE` `F0 3F` | `930C59C8` → `92888FB5` | Emulator only |
| `staging-7n0-0303` | `FL_7N0907044___0303` | `0x38B1` | `0x721E` `F0 3F`, `0x7270` `F0 0B` | `AFCECBFF` → `684EEB9D` | Emulator only |

In each app, the byte search `52 <RAM> F0` finds only the sites in the table. The RAM address comes from the app's
entry for `0x22A2` in its table of readable data identifiers.

The other conditions do not change. The sweep plays only in the start-up window of the panel, after terminal 15 comes
on (`0x575` `mBSG_3`, byte 0 bit 1). Thus it plays one time at each ignition on, as on a stock 561 with the
adaptation set.

## Checksums

The bootloader checks only the CRC-32 of the ODX block (`CRC32F`, the same CRC-32 as zlib) when you flash. The tool
writes the new value (the table above). `DB_1` (flash driver) does not change. The 7E0 0614 app has no ROM self-check
that the change triggers: the real units show no faults and do not reset. The other apps come from the same code base
and show no faults in the emulator, but this is not tested on real units.

## Tests

**Emulator** (all 10 recipes). The emulator runs the real bootloader of a bench unit and the app from the ODX, with a
data flash that has the app's own NVM layout and the staging byte at 0. Terminal 15 comes on at 100 ms, and the run
lasts 2.5 s. Each app runs two times, stock and patched:

- Stock: the blower bar stays dark.
- Patched: the bar goes 1 → 7 segments and back to 0 one time. The sweep starts as soon as the panel has started and
  sees terminal 15 (at 243 ms in each run), and it takes 834 ms. All 10 apps give the same timing, the same as a
  stock 561 with the adaptation set.
- Both: no fault, no reset, the staging byte stays 0, and the panel shows the temperatures after the start-up window.

The emulator board is a 1-zone panel. It shows the LED data that the firmware sends, not the LEDs of a 3-zone panel.

**Real units** (`staging-7e0-0614` only): flashed with the ODX over UDS on T5 units. The bootloader accepted the
file, no faults, and the staging plays at ignition on.

The recipes marked "Emulator only" are not tested on a real panel. If you flash one, please open an issue with the
result, so that we can change its status.

## Notes

- There is no off switch. To remove staging, flash your original ODX again.
- `22 22A2` still reads 0. The patch does not change the adaptation or the NVM.
