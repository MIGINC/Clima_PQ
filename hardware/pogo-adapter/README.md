# Pogo adapter for the programming header

A 3D-printed pogo-pin adapter for the 2×5 programming header on the back of the PQ Climatronic panel
(`907 044`, Fujitsu MB96F918 MCU). It drops into the header's moulded pocket, the T-tab lines it up, and the ten
spring pins press on the pads of the PCB. You do not open the panel and you do not solder on the board.

The header connects to the boot ROM serial port of the MCU. Use it for work on the bench, for example to read the
flash. A tool for this will follow.

| Adapter | On the panel |
|---|---|
| ![pins](img/adapter_pins.jpg) | ![on the panel](img/adapter_on_panel.jpg) |

The geometry comes from a 3D scan of a `3AA 907 044` panel. The first print of this version fitted and made contact
on all pads, with no shims.

## Files

| File | What |
|---|---|
| `stl/pogo_holder_body.stl` | Body: nose, pin holes, solder cavity, wire slot |
| `stl/pogo_holder_plate.stl` | Top plate. The pin tails bear on it, and it sets the spring preload |
| `stl/pogo_holder_shim.stl` | Optional 0.5 mm shim, between the body and the plate. Not needed on the tested print |
| `stl/tuning/test_pin_coupon.stl` | 6 pin holes, Ø1.20 to Ø1.45 in 0.05 steps, notch = smallest. To tune the pin hole for your printer |
| `stl/tuning/test_fit_key{1,2,3}.stl`, `test_fit_keys.3mf` | Only the nose, 3 clearances (1, 2, 3 dots). To tune the fit in the pocket |
| `pogo_holder.step` | Body, plate and shim as solids, to change the design |
| `img/holder_section.png` | Section through the panel, adapter and pins, and views of the parts |
| `img/header_from_scan.png` | The header pocket on the panel, measured from the scan |

## Parts

- 10 × **PL75-E2** pogo pins (75 mil series, Ø1.02 barrel, Ø1.3 head, 33.35 mm long).
- 2 × **M3 × 8 countersunk** screws.
- 2 × **M3 heat-set inserts** (the holes are Ø4.0 × 6.5 deep).
- Thin wire, 7 cores (see [Pinout](#pinout)).

Other pins are possible only if they have the same length and barrel diameter. The preload is set for this length.

## Print

- **Body:** plate face down on the bed. The cavity and the wire slot are open on the bed, all the holes are vertical,
  no supports.
- **Plate:** flat, countersinks up.
- The pin holes are drawn at **Ø1.30**. This is correct on the printer that made the tested adapter, which prints
  small holes approximately 0.3 mm under size. If your printer is different, print the coupon first. The correct hole
  is the one that a pin barrel presses into firmly by hand, not loose and not so tight that the plastic cracks. Then
  change the pin hole in the STEP, or scale the hole in your slicer.
- If the nose is too tight or too loose in the pocket, print the 3 fit keys (0.05, 0.10 and 0.15 mm clearance). The
  body uses 0.10.

## Assembly

1. Melt the 2 heat-set inserts into the body.
2. Push the pins in **from the front** (the nose side) until the barrel is fully in the press fit.
3. Solder the wires to the **sides** of the pin tails in the cavity. Keep the end faces of the tails clean: they bear
   on the plate and set the preload. Put the wires out through the slot on the side.
4. Screw the plate on. The plate pushes all the pins to the same depth.

The preload with no shim is 2.5 mm. Each shim takes 0.5 mm off. Add a shim only if the pins bottom out.

## Pinout

Seven of the ten pads are used. The wiring is for a USB-serial adapter with an FT232R, with VCCIO set to **5 V**.

Pad positions, when you look at the back of the panel with the T-tab up. The power pads (1 GND, 3 VCC) are in the
row on the tab side, and pad 1 is at the right end:

```
             [ tab ]
    9    7    5    3    1      <- tab side
   10    8    6    4    2
```

| Pad | Signal | Connect to |
|---:|---|---|
| 1 | GND | GND |
| 2 | RSTX (reset) | DTR |
| 3 | VCC 5 V | 5 V of the adapter |
| 4 | SCK0 | not connected |
| 5 | SOT0 (MCU TX) | RXD |
| 6 | SIN0 (MCU RX) | TXD |
| 7 | not used | not connected |
| 8 | Watchdog hold | 5 V of the adapter |
| 9 | MD0 (mode) | RTS |
| 10 | P00_1 | not connected |

> **CAUTION:** DISCONNECT THE 12 V CONNECTOR OF THE PANEL WHEN THE ADAPTER SUPPLIES 5 V ON PAD 3. IF YOU DO NOT, TWO
> 5 V SUPPLIES ARE CONNECTED TOGETHER.

- **Pad 8 is necessary.** If pad 8 is not on 5 V, the watchdog on the board resets the MCU approximately every 84 ms.
- MD0 and pad 8 have resistors on the PCB, so you can connect them directly.
- MD0 low during reset starts the boot ROM serial mode. MD0 high starts the application as usual. An FT232R keeps
  RTS and DTR high when no program uses the port, so the panel starts its application when you connect it.

## License

MIT, the same as the rest of this repository. See [LICENSE](../../LICENSE).
