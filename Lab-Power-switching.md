# Lab: power switching

The Pi 3B+ is powered through a Wi-Fi smart plug (Shelly Plug S Gen3) on the lab LAN. The [build host](Lab-Build-host) controls it over the plug's local HTTP RPC API.

| Call | Use |
|---|---|
| `Switch.GetStatus?id=0` | read the state and the power draw in watts |
| `Switch.Set?id=0&on=false` / `on=true` | switch off / on |

- Reading is open to everyone.
- Only the Pi test agent switches it: to recover a hung board, or for a test that needs a power cycle. Never while a person works at the board.
- A power-cycled board boots whatever is staged for it on the TFTP server.
- The power reading also shows whether a board really powered off (for example after `poweroff`).

The Pi 400 and the Zero 2 W are not on a switched plug. They are reset over the serial console or by a person.
