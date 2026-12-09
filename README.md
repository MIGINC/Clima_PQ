# Clima_PQ

Tested firmware patches for the VW Group **PQ Climatronic** control panel (part numbers `907 044` and `907 040`). A
small tool applies them to **your own** ODX flash file and checks each step.

The first patch brings back **staging**: the short sweep of the blower bar LEDs when you switch the ignition on. VW
put the staging code into most panels but lets you switch it on only on the Passat NMS panel (561). More mod packs
will come later. See [Coming soon](#coming-soon).

This repo contains no VW files. You supply the ODX. The tool refuses a file that is not the exact original that the
patch was tested on.

## Terms

- **Panel**: the Climatronic control unit with its buttons and displays, in the dash. Diagnostic address 08.
- **App**: the application firmware in the panel (ODX block `DB_3`, `0xF80000`–`0xFFFFFF`). The bootloader is not
  changed.
- **PQ**: the VW Group platform. PQ25 is the T5, PQ35 and PQ46 are, for example, the Golf 5 and 6 and the Passat B6
  and B7.
- **Staging**: VW "Inszenierung" or "Sceneing", adaptation `0x22A2`. See [`docs/staging.md`](docs/staging.md).
- **Terminal 15**: the ignition-on signal.
- **NVM**: the non-volatile memory of the panel, for coding and adaptations. A reflash of the app does not erase it.
- **ODX**: the VW flash file for one part number and software version.
- **FRF**: the encrypted container that holds the ODX. Many public tools convert an `.frf` into an `.odx`.
- **IPS**: a simple, standard format for binary patches.
- **Flap motor**: a small motor that moves one air flap (temperature, distribution, defrost, recirculation). A
  potentiometer (pot) on the motor tells the panel the position of the flap.
- **BAP**: the protocol between a module and the cluster or the head unit. The head unit uses it to show the climate
  settings and to change them.
- **Emulator**: a software model of the panel's microcontroller that runs the real bootloader and app.

## Recipes

| Recipe | For | ODX it needs | Tested |
|---|---|---|---|
| `staging-7e0-0614` | 7E0 907 040 (T5, 3-zone) | `FL_7E0907040___0614` | On real T5 units |
| `staging-3aa-0102` | 3AA 907 044 | `FL_3AA907044___0102` | **Emulator only** |
| `staging-3aa-0303` | 3AA 907 044 | `FL_3AA907044___0303` | **Emulator only** |
| `staging-3aa-0404` | 3AA 907 044 | `FL_3AA907044___0404` | **Emulator only** |
| `staging-5c0-0203` | 5C0 907 044 | `FL_5C0907044___0203` | **Emulator only** |
| `staging-5c0-0305` | 5C0 907 044 | `FL_5C0907044___0305` | **Emulator only** |
| `staging-5c0-0505` | 5C0 907 044 | `FL_5C0907044___0505` | **Emulator only** |
| `staging-1k8-0102` | 1K8 907 044 J | `FL_1K8907044_J_0102` | **Emulator only** |
| `staging-7n0-0202` | 7N0 907 044 | `FL_7N0907044___0202` | **Emulator only** |
| `staging-7n0-0303` | 7N0 907 044 | `FL_7N0907044___0303` | **Emulator only** |

All the recipes do the same thing: staging at each ignition on. The "ODX it needs" column gives the file name.
`list` and `check` show the flash ID inside the file, for example `FL_7E09070400614`.

"Emulator only" means that the patched app ran in the emulator with the real bootloader: the stock app keeps the bar
dark, and the patched app plays the sweep with no fault and no reset. It was not flashed onto a real panel. `list` and
`apply` show a warning for these recipes. If you flash one, please open an issue with the result. See
[`docs/staging-recipes.md`](docs/staging-recipes.md) for each changed byte and the tests.

A 561 panel does not need a patch: write adaptation `0x22A2` = 1. For the community "561 round trip", read
[`docs/staging.md`](docs/staging.md).

## Coming soon

These mod packs work in the emulator. They will be released after I test them in my own car.

### Flap motors that hunt ("stick drift")

When the pot of a flap motor wears, the motor does not stop at its position. It moves forward and back again and
again. The motor itself still works. The panel firmware stops a flap only when the pot reads within approximately
±20 mV of the target, and it uses one reading with no filter. A worn track has steps that are larger than that window,
so the reading jumps over it. In the emulator, the motor then reverses up to 50 times each second.

The patch makes the stop and start windows of the position control a little wider, so that a worn pot can land in the
window. The cost is approximately 1 % of the flap travel, which you cannot see on a flap. In the emulator, with a
simulated worn pot, the stock firmware hunts and the patched firmware stops. A new motor is still the correct repair
for a pot that has dead spots.

### BAP for PQ

A head unit such as the MIB2 can show the climate settings of a PQ panel, but the stock panel ignores the changes that
the head unit sends. The patch makes the panel accept them over BAP, as MQB panels do: temperature, seat heating,
blower, A/C, defrost, air distribution, on and off, recirculation and the REAR lock. A change from the head unit does
not show a popup on the head unit again, but a turn of a knob on the panel still does. It passes in the emulator on
the 561 panel (SW 0505 and 1010).

The BAP protocol itself, and the other PQ backport work, are in **[BAP_RE](https://github.com/MIGINC/BAP_RE)**.

## Usage

The tool needs Python 3.8 or newer. You do not need to install other packages.

```
python odx_patcher.py list
python odx_patcher.py check FL_7E0907040___0614.odx
python odx_patcher.py apply FL_7E0907040___0614.odx staging-7e0-0614
```

If you have only the `.frf` file, convert it to `.odx` first.

`apply` writes `FL_7E0907040___0614_STAGING.odx` in the folder of the input file. Use `-o <file>` to write it to a
different file. The tool does these steps:

1. It reads the flash ID from the ODX. If the file is for a different part or version, it stops.
2. It calculates a SHA-256 hash of each firmware block. If a block is not the original, it stops. The hash covers
   only the data, so line endings and the text format have no effect.
3. It applies the recipe's IPS patch to each block.
4. It compares the result with the output hash of the tested file.
5. It writes the new ODX. Only the data and the checksum (`CRC32F`) of the patched blocks change.

> **CAUTION:** KEEP YOUR ORIGINAL ODX. IF YOU FLASH IT AGAIN, THE PANEL GOES BACK TO THE ORIGINAL FIRMWARE.

Flash the new file onto address 08 as you flash a usual ODX for the panel. ODIS accepts the `.odx` file directly. The
patches do not change the coding or the adaptations.

The `.ips` files are standard IPS files. You can apply them to the extracted block data with any IPS tool. If you do
this, you must correct the block CRC32 in the ODX yourself.

## Not supported

- `.frf` containers, and compressed or encrypted blocks. The tool shows a message and stops. Convert the file first.
- Other software versions. Each version needs its own recipe.
- The older panel family (5K0 and 3T0 907 044). It has no staging code.

## Hardware

[`hardware/pogo-adapter/`](hardware/pogo-adapter/): a 3D-printed pogo-pin adapter for the 2×5 programming header on
the back of the `907 044` panel. Print files, STEP, parts list and pinout. You do not open the panel.

## Disclaimer

These patches are research. There is no warranty, and you flash at your own risk. A defective flash can make the
panel unusable until you flash it again. Make sure that the result is legal in your country. This project has no
connection with Volkswagen AG.

## License

MIT, see [LICENSE](LICENSE). Contributions, logs and corrections are welcome. Open an issue.
