# Lab: CM5 IO Board

The lab has a Raspberry Pi Compute Module 5 IO Board. It is not connected to the build host's network boot, serial logging or power switching, and no test row uses it.

- The CM5 belongs to the Pi 5 family (BCM2712, RP1 I/O chip). Redox needs separate driver work for it; see [Pi 5 and CM5](Pi-5).
- Issue [#752](https://github.com/redox-rpi/redox-rpi/issues/752) discusses a Compute Module lab board for tests without a person: eMMC flashing over USB (`rpiboot`) and resets by pin.
