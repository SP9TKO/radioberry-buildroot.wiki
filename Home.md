# RadioBerry Buildroot

A 64-bit Linux image for RadioBerry V2.0 is built with one command for Raspberry Pi 4 or Pi 5. Buildroot is run in Docker on the build PC.

## Sprint 1 results

Both images were built and tested on the boards. Boot, SSH access, the RadioBerry driver, the device tree overlay and FPGA activation were verified.

| Board | Kernel | Driver | FPGA |
| --- | --- | --- | --- |
| Pi 4 | `6.18.66-v8` | GPIO 4.02 | 10CL016 |
| Pi 5 | `6.18.66-v8-16k` | RP1 PIO 5.55 | 10CL025 |

Radio reception, spectrum display and USB audio will be tested in Sprint 2.

## Project goals

- Two software-defined radio (SDR) applications will be tested on each Pi. Only one application will be used at a time.
- The application will be selected on the Pi display.
- Image size, RAM use and boot time will be reduced.
- Operation with 1 GB of RAM and no swap will be checked.

Only reception will be demonstrated. HDMI will be used for video and USB for touch input and audio.

## Project pages

- [Build and SSH instructions](https://github.com/SP9TKO/radioberry-buildroot#readme)
- [Project Overview](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview)
- [Project Schedule](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Schedule)
- [GitHub Issues](https://github.com/SP9TKO/radioberry-buildroot/issues)

Solo final project by **Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)) for **Linux Embedded System Topics and Projects**.
