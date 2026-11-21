# VideoCore IV

Besides the four ARM cores, every Pi 3B+ and Zero 2 W has a VideoCore IV
(VC4). It has two halves:
- the **VPU**, a separate processor that starts first and runs the boot
  firmware (`bootcode.bin`, `start.elf`)
- the **GPU** with the display pipeline (HVS) and 3D

The Raspberry Pi firmware for it is closed. We work on it from both sides:

- **ARM side, the display:** [vc4d](https://github.com/redox-rpi/vc4d) is a
  Redox driver that drives the HVS and later 3D directly, instead of the
  firmware's simple framebuffer. It is ported from Linux vc4. The display
  hardware itself (HVS, pixel valves, HDMI, EDID) is described on
  [VideoCore IV display](VideoCore-IV-display).
- **VPU side, the firmware:** our open boot firmware
  [rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware), with
  its compiler, simulator and toolchain, is described in the
  [rpi-open-firmware wiki](https://github.com/redox-rpi/rpi-open-firmware/wiki).
  [tinycc](https://github.com/redox-rpi/tinycc) is also the C compiler on
  the Pi.


## Sources

Related projects outside redox-rpi, for reference:

- **QPU programming, by Idein:** Python assemblers and runtimes for the
  GPU's shader cores (QPUs), used for GPU computing such as matrix
  multiplication. Useful as a reference for the QPU instruction set and for
  starting QPU programs, should Redox get 3D or GPU computing later
  ([graphics, step 3](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/graphics.md#step-3-3d-with-the-v3d-gpu)).
  Not used by vc4d today, which drives only the display (HVS, HDMI).
  - [py-videocore](https://github.com/Idein/py-videocore): VideoCore IV (Pi 1 to 3, Zero 2 W)
  - [py-videocore6](https://github.com/Idein/py-videocore6): VideoCore VI (Pi 4, 400)
  - [py-videocore7](https://github.com/Idein/py-videocore7): VideoCore VII (Pi 5)
