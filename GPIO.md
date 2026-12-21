# GPIO: switch and read pins

The Raspberry Pi has 54 GPIO pins, and 28 of them (GPIO 0 to 27) are on the
40-pin header. A program can switch a pin on and off, for example for an LED,
or read whether it is high or low, for example for a button.

On Redox every pin is a small folder with text files. You read and write
them like any other file, from the shell or from a program. The driver
behind them is `bcm2835-gpiod`. It runs on the Pi 3 family and the Zero 2 W.

> **3.3 V only.** 5 V on a GPIO pin can destroy the Pi. Put a resistor in
> series with an LED, for example 330 Ω.

## The files

| File | Read | Write |
|---|---|---|
| `/scheme/gpio/pins` | all pins, one line each: number, mode, level | |
| `/scheme/gpio/<pin>/mode` | `in`, `out`, `alt0` to `alt5` | the same |
| `/scheme/gpio/<pin>/value` | the level on the pin, `0` or `1` | `0` or `1`, for a pin in mode `out` |
| `/scheme/gpio/<pin>/pull` | the last setting, or `unknown` | `up`, `down`, `none` |

- `<pin>` is the **GPIO number**, not the position on the header. GPIO 17 is
  header pin 11, GPIO 27 is header pin 13.
- `alt0` to `alt5` hand the pin over to a hardware block such as I2C or SPI.
- `pull` switches a weak resistor inside the chip. It gives an input a fixed
  level while nothing is connected.
- Only root can open these files. The login `user` gets "No such device".
- The pins of the serial console (14, 15) and the SD card (48 to 53) can be
  read but not changed: "Operation not permitted".

## From the shell

Look at all pins:

```
cat /scheme/gpio/pins
```

Switch GPIO 17 on and off:

```
echo out > /scheme/gpio/17/mode
echo 1 > /scheme/gpio/17/value
echo 0 > /scheme/gpio/17/value
```

A test without any wires: the input follows the internal resistor.

```
echo in > /scheme/gpio/27/mode
echo up > /scheme/gpio/27/pull
cat /scheme/gpio/27/value
echo down > /scheme/gpio/27/pull
cat /scheme/gpio/27/value
```

The first `cat` prints `1`, the second `0`.

A test with one wire: connect header pin 11 (GPIO 17) to header pin 13
(GPIO 27). Set GPIO 17 to `out` and GPIO 27 to `in`. What you write to 17
shows in the `value` of 27.

## From Rust

The standard library is enough, no crate is needed:

```rust
use std::{fs, io, thread, time::Duration};

fn set(pin: u32, file: &str, text: &str) -> io::Result<()> {
    fs::write(format!("/scheme/gpio/{pin}/{file}"), text)
}

fn is_high(pin: u32) -> io::Result<bool> {
    let text = fs::read_to_string(format!("/scheme/gpio/{pin}/value"))?;
    Ok(text.trim() == "1")
}

fn main() -> io::Result<()> {
    // GPIO 17: an LED. GPIO 27: a button to ground.
    set(17, "mode", "out")?;
    set(27, "mode", "in")?;
    set(27, "pull", "up")?;

    loop {
        // The button pulls the pin low while it is pressed.
        let pressed = !is_high(27)?;
        set(17, "value", if pressed { "1" } else { "0" })?;
        thread::sleep(Duration::from_millis(20));
    }
}
```

- Open `value` again for every read, as `read_to_string` does. An open file
  keeps the level from the moment it was opened.
- The driver sends no events when a pin changes, so a program asks at
  regular intervals, as in the loop above.

[Develop Rust software](Develop-Rust-software) shows how to bring your
program onto the card.

## Other languages

Every language that can read and write files works the same way. There is
nothing to link and no header to include.

## How Linux does it

This helps if you port a program from Linux.

Linux has one device file for all pins, `/dev/gpiochip0`. Reading and
writing it does not switch a pin. Instead a program sends commands to the
device with a system call named **ioctl** ("input/output control"): a command
number and a block of data, for example "give me pin 17 as an output".
Programs mostly leave this to a library, such as `libgpiod` in C or
`gpiocdev` and `rppal` in Rust.

| | Redox | Linux |
|---|---|---|
| Where | a folder per pin, `/scheme/gpio/<pin>/` | one device, `/dev/gpiochip0` |
| How | read and write text | ioctl commands with binary data |
| From the shell | `echo` and `cat` | tools such as `gpioset` and `gpioget` |
| Reserve a pin for one program | no | yes |
| Events when a pin changes | no | yes |

Redox has no ioctl system call. A driver is a normal program that offers
files, and a file per setting is the direct way to use it.

To keep one program for both systems, put the pin access into two small
functions like `set` and `is_high` above, with one version per system
(`#[cfg(target_os = "redox")]` and `#[cfg(target_os = "linux")]`). The rest of
the program stays the same.

## More

- I2C and SPI on the pin header, and the drivers:
  [topic page](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/gpio.md)
- What the pins are used for on the board:
  [Pi 3B+ and Zero 2 W](Pi-3B-plus#gpio-on-the-board)
