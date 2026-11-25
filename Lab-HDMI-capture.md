# Lab: HDMI capture (KVM)

The Pi 3B+'s HDMI output goes to a Sipeed NanoKVM on the lab LAN. The NanoKVM shows the screen in a web browser. When its USB cable is in the board, it can also act as a USB keyboard and mouse.

- A person signs in to the NanoKVM. Agents never type its password.
- With nothing else on HDMI, the Pi firmware picks 656x416 for the NanoKVM.
- On the Pi 400, which drives a normal monitor, screenshots come from the board itself: `vc4shot` reads the frame the display controller scans out and writes it as a PPM file, which the test fetches over devsh.
