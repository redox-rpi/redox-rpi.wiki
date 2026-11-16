# VideoCore IV display

The display hardware of the BCM2837 (Pi 3B+, Zero 2 W): how a picture
gets from RAM to the HDMI connector, what Broadcom's `start.elf` sets up
before Redox starts, and what our own software takes over.

Two projects share this page:

- [vc4d](https://github.com/redox-rpi/vc4d), the Redox display driver.
  Its code, stages and tests are documented in that repository.
- HDMI in our open firmware ([rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware),
  [rpi-open-firmware#21](https://github.com/redox-rpi/rpi-open-firmware/issues/21)).

See also [VideoCore IV](VideoCore-IV) for the chip as a whole.

## The pipeline

```
RAM (framebuffer) -> HVS -> pixel valve 2 -> HDMI encoder -> HDMI PHY -> connector
                      ^ display list          ^ timing        ^ PLLH pixel clock
```

| Block | Bus address | What it does |
|---|---|---|
| HVS (Hardware Video Scaler) | `0x7e400000` | Reads planes from RAM, scales and blends them, writes pixels into an output FIFO. Three channels, one per pixel valve. |
| Pixel valve 0 | `0x7e206000` | Timing for DSI0 or DPI |
| Pixel valve 1 | `0x7e207000` | Timing for DSI1 |
| Pixel valve 2 | `0x7e807000` | Timing for HDMI |
| HDMI core | `0x7e902000` | Encoder: timing, scheduler (DVI or HDMI), audio packets, PHY |
| HD | `0x7e808000` | HDMI video and audio control, colour space converter, frame counter |
| BSC2 (I2C) | `0x7e805000` | The HDMI DDC lines, for the monitor's EDID |

These are bus addresses (the devicetree's `/soc` view). On the Pi 3 the
ARM sees them at `0x3f000000` + (address − `0x7e000000`).

### HVS

- Global registers: `DISPCTRL` (0x00, enable bit 31), `DISPSTAT`, `DISPID`,
  `DISPECTRL`, and `DISPLIST0..2` (0x20–0x28): where each channel's display
  list starts.
- Per channel (stride 0x10, from 0x40): `DISPCTRLn` (enable, width,
  height), `DISPBKGNDn` (background), `DISPSTATn` (FIFO state, frame
  count), `DISPBASEn` (the channel's part of the output FIFO, called COB).
- Display list memory: 4096 words at offset 0x2000 inside the block.
- A list holds one entry per plane and ends with a word whose END bit
  (bit 31) is set. Each entry starts with control word 0:
  - bit 30: VALID
  - bits 29:24: entry size in words
  - bit 4: UNITY (no scaling)
  - bits 3:0: pixel format
- Position word 0 holds x (bits 11:0) and y (bits 23:12). With scaling,
  word 1 is the destination size and word 2 the source size. Without
  scaling, word 2 is the size. Pointer and pitch words follow.
- The HVS takes a new list at the next frame when `DISPLISTn` changes.
  Moving one plane (a mouse pointer) means changing one word.

### Pixel valve

Registers, the same in all three:

| Offset | Register | |
|---|---|---|
| 0x00 | `CONTROL` | enable, clock select, FIFO fill level |
| 0x04 | `V_CONTROL` | video enable, continuous mode |
| 0x0c, 0x10 | `HORZA`, `HORZB` | back porch and sync width; active width and front porch |
| 0x14, 0x18 | `VERTA`, `VERTB` | the same, vertically |
| 0x24, 0x28 | `INTEN`, `INTSTAT` | vertical blank and other interrupts |
| 0x2c | `STAT` | |

Pixel valve 2 runs at the HDMI pixel clock (`pllh_pix`).

### HDMI

- **Clocks:** the encoder needs the `hsm` clock and PLLH. PLLH's `pix`
  divider is the pixel clock: 148.5 MHz for 1080p60, 74.25 MHz for 720p60.
  Reading the HDMI block while its clocks are off can hang the bus, so a
  reader must check the clocks first.
- **Core registers (BCM2835 offsets):**
  - `HOTPLUG` 0x00c
  - `FIFO_CTL` 0x05c
  - `SCHEDULER_CONTROL` 0x0c0
  - timing: `HORZA` 0x0c4, `HORZB` 0x0c8, `VERTA0` 0x0cc, `VERTB0` 0x0d0
  - `MISC_CONTROL` 0x0e4
  - PHY: `TX_PHY_RESET_CTL` 0x2c0, `TX_PHY_CTL_0` 0x2c4
- **HD block:** `M_CTL` 0x0c, `MAI_CTL` 0x14, `VID_CTL` 0x38, colour
  space converter 0x40–0x58, `FRAME_COUNT` 0x68.
- **Side effects:** reading `MAI_DATA` (the audio FIFO) or the CEC data
  registers changes state, so a register dump must leave them out.
- **BCM2711 (Pi 4, 400):** the offsets are different, e.g. `HORZA` 0xe4,
  `HOTPLUG` 0x1a8. Pi 4 code cannot reuse this table.
- **Hotplug:** on the 3B+ hotplug is SoC GPIO 28, active low (devicetree
  `hpd-gpios`, read in `GPLEV0` at offset 0x34). The HDMI core's own
  `HOTPLUG` bit stays 0 on this board.

### EDID over DDC

- The monitor's EDID sits at I2C address 0x50 on the DDC lines. On the
  BCM2837 these go to BSC2, which the devicetree's hdmi node names in its
  `ddc` property.
- BSC registers (BCM2835 ARM Peripherals, chapter 3):
  - `C` 0x00: I2CEN bit 15, ST bit 7, CLEAR bits 5:4, READ bit 0
  - `S` 0x04: TA, DONE, TXW, RXR, TXD, RXD, TXE, RXF, ERR, CLKT
  - `DLEN` 0x08, `A` 0x0c, `FIFO` 0x10, `DIV` 0x14, `CLKT` 0x1c
- A read is two transfers: write the offset byte (0 or 128), then read
  128 bytes. The BSC has no repeated start, but EDID EEPROMs keep the
  offset between transfers.
- Blocks past the second need the E-DDC segment pointer at address 0x30.
- `DIV` 4000 gives 62.5 kHz SCL at a 250 MHz core clock and 100 kHz at
  400 MHz, inside DDC's limit either way.
- Write the FIFO after setting ST, while TXD is set. QEMU's model drops
  bytes written before the start; the real BSC accepts both.

## What start.elf sets up today

Measured under Broadcom's firmware with a 1080p monitor
([pi-tests row 337](https://github.com/redox-rpi/pi-tests/blob/main/reports/337.md); the full
dump is in redox-rpi [`tools/socdump/reference/`](https://github.com/redox-rpi/redox-rpi/tree/main/tools/socdump/reference)):

| Block | Value |
|---|---|
| Pixel clock | `pllh_pix` 148.5 MHz, 60.000 Hz |
| Pixel valve 2 | `CONTROL` 0x00177005, h 1920 / fp 88 / sync 44 / bp 148, v 1080 / 4 / 5 / 36 |
| HDMI core | the same timing, `SCHEDULER_CONTROL` 0x000cb02b, `TX_PHY_CTL_0` 0x8c000000, frame count rising |
| HVS | channel 1 on, 1920x1080; one plane, RGBA8888 1824x984 scaled to 1920x1035 at (0, 22): the firmware's overscan (`disable_overscan=1` in `config.txt` turns it off) |

The monitor's EDID, read later over DDC by vc4d
([row 387](https://github.com/redox-rpi/pi-tests/blob/main/reports/387.md)), prefers exactly this
mode: 1920x1080@60, 148.5 MHz, h 88/44/148, v 4/5/36, both syncs positive.
So the firmware takes the EDID's preferred mode.

The firmware also changes PLLA, PLLB, PLLC and several clock dividers
while it runs (dynamic clocking). Compare only the display blocks between
two dumps.

## What vc4d takes over, and what is missing

| Part | start.elf | vc4d today |
|---|---|---|
| PLLH, `hsm` clock | sets up | uses as it is |
| HDMI PHY, encoder, scheduler | sets up | reads only (diagnostics) |
| Pixel valve 2 | sets up | reads only (diagnostics) |
| HVS channel | starts, with its own display list | writes its own display lists: primary plane straight from the client's buffer, 64x64 cursor plane |
| EDID | reads (for its mode choice) | reads and decodes, logs the modes |
| Mode choice | from EDID and `config.txt` | none yet: keeps the firmware's mode |

So vc4d needs a running HDMI output from the firmware. Without it there
is no picture, from vc4d or from the firmware's framebuffer.

Missing, for vc4d mode setting and for HDMI from our open firmware:

1. PLLH at the pixel clock of the chosen mode, `hsm` clock on.
2. HDMI PHY power-up and the PHY settings, HD block reset, video control.
3. HDMI core timing and sync polarity, then the scheduler (DVI or HDMI
   mode, from the EDID's CEA extension).
4. Pixel valve 2: timing, control (clock source HDMI, FIFO fill), enable,
   then video enable.
5. HVS channel: size, its share of the output FIFO, a display list with
   one plane on the framebuffer, enable.
6. For the firmware: answer the mailbox framebuffer calls with that
   buffer, so U-Boot and the boot framebuffer keep working.

This order follows Linux's vc4 driver. Nobody has tried it on our side
yet. Open questions: the exact PHY values per pixel clock, audio (MAI) and
CEC, and whether `start.elf` uses BSC2 again on a hotplug.

## Sources

- Linux `drivers/gpu/drm/vc4/`: `vc4_regs.h` (HVS, pixel valves, HD),
  `vc4_hdmi_regs.h` (HDMI, BCM2835 and BCM2711 tables), `vc4_hvs.c`,
  `vc4_crtc.c`, `vc4_hdmi.c`, `vc4_hdmi_phy.c`
  ([kernel source](https://github.com/torvalds/linux/tree/master/drivers/gpu/drm/vc4)).
- Linux devicetree `arch/arm/boot/dts/broadcom/bcm283x.dtsi` and
  `bcm2837-rpi-3-b-plus.dts`: addresses, clocks, `ddc`, `hpd-gpios`.
- [BCM2835 ARM Peripherals](https://datasheets.raspberrypi.com/bcm2835/bcm2835-peripherals.pdf):
  BSC (I2C), GPIO, clock manager. It does not document the HVS or HDMI.
- VESA E-EDID and CTA-861 (EDID base block and the HDMI extension).
- Our measurements: `socdump display` and `socdump regs`
  (redox-rpi `tools/socdump/`), pi-tests rows 337 (firmware registers at
  1080p) and 387 (EDID over DDC).
