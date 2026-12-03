# Staging (Inszenierung)

Staging is a short animation of the blower bar on the Climatronic panel. When you switch the ignition on, the 7 LEDs
of the blower bar come on one after the other, stay on for a short time, then go off again. The full sweep takes
approximately 0.85 s. After the sweep, the bar shows the blower speed as usual.

VW calls it "Sceneing" in ODIS: adaptation **`0x22A2`** (`IDE01087`), parameter "Inszenierung
Gebläse-Funktionsbeleuchtung" (staging of the blower function lighting), values 0 and 1.

## How the firmware does it

- A step counter goes from 0 to 50, one step for each cycle of the panel task (20 ms). A curve in the calibration
  data changes the step into a number of segments: 0 → 7, hold, 7 → 0.
- The sweep plays only when all these conditions are true:
  - the staging byte (the RAM copy of adaptation `0x22A2`) is not 0;
  - the panel is in its start-up window (approximately 1 s);
  - terminal 15 is on (`0x575` `mBSG_3`, byte 0 bit 1).
- Thus it plays one time at each ignition on. It does not play when the panel wakes up for other reasons.
- The staging byte comes from an NVM record. A reflash of the app does not erase it.

## Which panels have it

| Firmware | Staging code | Adaptation `0x22A2` |
|---|---|---|
| 561 907 044 (Passat NMS) | Yes | Read and write. ODIS shows it only for this panel |
| 3AA, 5C0, 1K8 907 044 | Yes | Read only |
| 7N0 907 044, 7E0 907 040 | Yes | Read only, and the staging byte is in a different NVM record |
| 5K0, 3T0 907 044 (the older family) | **No** | **No** |

A panel with "read only" has all of the code but cannot switch it on: the app has no write case for `0x22A2`.
The older family (5K0, 3T0) has no staging code, so no patch can add it with a small change.

## Ways to switch it on

- **561:** write adaptation `0x22A2` = 1 with ODIS or VCDS. No patch is necessary.
- **The 561 round trip** (a community method): flash the 561 app, write `0x22A2` = 1, then flash the original app
  again. The NVM record stays, and the original app reads it. We did not test this method. The firmware agrees with
  it on 3AA, 5C0 and 1K8, because the record has the same number and length in these apps. It **does not** work on
  7N0 and 7E0, because their staging byte is in a different record.
- **A patch:** the recipes in this repo. The patch removes the check of the staging byte, so the sweep always plays.

The recipes cover 3AA, 5C0, 1K8, 7N0 and 7E0 builds. The 7E0 0614 recipe is tested on real T5 units, and the
others are tested in the emulator only. See [`staging-recipes.md`](staging-recipes.md).

Other software versions need their own recipe, because the addresses are different. They can come later.
