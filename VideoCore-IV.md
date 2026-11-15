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
- **VPU side, the firmware:**
  [rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware) is an
  open-source `bootcode.bin` that brings up the RAM and loads the next stage.
  The experiment boots on the 3B+.
- **Tools for the VPU:**
  - [tinycc](https://github.com/redox-rpi/tinycc) is our TinyCC with a VC4
    backend, so the firmware can be built with a small compiler of our own,
    without the old vc4-elf GCC. The same TinyCC is the C compiler on the Pi.
  - [resim](https://github.com/redox-rpi/resim) is a VC4 simulator, so
    compiler and firmware can be tested without a Pi. A weekly run compiles
    1,000 random programs (csmith) with both compilers and compares the
    results in the simulator.
  - [vc4-toolchain](https://github.com/redox-rpi/vc4-toolchain) pins every
    one of these tools to an exact commit and has the scripts that build and
    test them.

All of this is experimental. Releases still boot with the Raspberry Pi
firmware.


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
