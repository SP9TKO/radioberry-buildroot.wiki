# Overview

**RadioBerry Buildroot — Dedicated Linux for Raspberry Pi SDR**

A dedicated Linux system is being built for RadioBerry V2.0 on Raspberry Pi 4 and Pi 5. A bootable microSD card image is built with one command for each board.

In a software-defined radio (SDR), digital samples from the RadioBerry FPGA are processed on the Pi. The radio spectrum is shown on the display and audio is played through a USB audio device.

## Project Goals and Motivation

The radio should be ready for use without manual installation of drivers or applications.

- A separate image is built for each Pi.
- Two SDR applications will be tested. The application will be selected on the Pi display. Only one application will be used at a time.
- Image size, RAM use and boot time will be reduced.
- Operation with 1 GB of RAM and no swap will be checked.

Only reception will be demonstrated. Transmission will not be tested. On each Pi, the same driver and public FPGA gateware must be used for both applications.

### Hardware setup

```mermaid
flowchart TD
    ANT["Receive antenna"] --> RB["RadioBerry V2.0 with FPGA"]
    RB <-->|"40-pin header: power and signals"| PI["Raspberry Pi 4 or 5"]
    POWER["Pi power supply"] -->|"USB-C power"| PI
    SD["microSD card"] -->|"microSD slot"| PI
    PI -->|"HDMI video"| DISPLAY["Display with USB touch"]
    DISPLAY -->|"USB touch input"| PI
    PI <-->|"DSI, planned for Pi 5"| PANEL["Touch Display 2 (optional)"]
    PI -->|"Power from the 40-pin header"| PANEL
    PI -->|"USB"| AUDIO["USB audio output"]
    INPUT["Keyboard or mouse"] -->|"USB"| PI
    HOST["Development PC"] <-->|"SSH over Ethernet"| PI
```

One Pi and one display will be used at a time. HDMI is planned for video and USB for touch input and audio. SSH access over Ethernet was verified on both boards.

The official [Raspberry Pi Touch Display 2](https://www.raspberrypi.com/documentation/accessories/touch-display-2.html) may be tested on Pi 5 in Sprint 3 or after the course. Video and touch data are sent over DSI. Power is supplied from the 40-pin header. Cable clearance and access to the power pins must be checked with the RadioBerry board fitted.

#### RadioBerry connections on the 40-pin header

The FPGA gateware is loaded through GPIO pins. SPI0 is used for radio commands and status. Samples are received over separate GPIO lines. Eight bits are read at a time on Pi 4. On Pi 5, four bits are read at a time through the RP1 programmable I/O (PIO) interface.

Header pins are numbered by their position on the connector. GPIO numbers are used in software. Both sets of numbers are listed in signal order.

| Function | Signals | GPIO numbers | Header pins |
| --- | --- | --- | --- |
| Power | 5 V | — | 2, 4 |
| Power | 3.3 V | — | 1, 17 |
| Ground | GND | — | 6, 9, 14, 20, 25, 30, 34, 39 |
| FPGA configuration | nCONFIG, DATA0, DCLK | 27, 13, 24 | 13, 33, 18 |
| FPGA status | nSTATUS, CONF_DONE | 26, 22 | 37, 15 |
| Radio control over SPI0 | MOSI, MISO, SCLK, CE0 | 10, 9, 11, 8 | 19, 21, 23, 24 |
| Receive clock and sample ready | RX clock, RX ready | 6, 25 | 31, 22 |
| Pi 4 receive data | D0 to D7 | 5, 12, 13, 16, 18, 19, 20, 23 | 29, 32, 33, 36, 12, 35, 38, 16 |
| Pi 5 receive data in PIO mode | D0 to D3 | 18, 19, 20, 21 | 12, 35, 38, 40 |

On Pi 4, GPIO 13 is used first to load the FPGA and then to receive bit D2. I²C is available on pins 3 and 5 (GPIO 2 and 3). All 40 pins are shown in the [official RadioBerry pinout](https://github.com/pa3gsb/Radioberry-2.x/wiki/GPIO-RPI---Radioberry).

### Software setup

```mermaid
flowchart TD
    BUILD["Buildroot in Docker on the host PC"] --> IMAGE["microSD card image"]
    IMAGE --> APP
    IMAGE --> LINUX
    IMAGE --> GATEWARE
    subgraph PI["Software on Raspberry Pi"]
        APP["One active SDR application"] <-->|"Samples and control"| LINUX["Linux and radio support"]
        GATEWARE["Public gateware file"] --> LINUX
    end
    LINUX <-->|"Loads gateware and exchanges samples"| FPGA["RadioBerry FPGA"]
```

An FPGA is a programmable chip. Its configuration is called gateware. The gateware must be selected for the chip fitted on the RadioBerry board, either a Cyclone 10 LP 10CL016 or a 10CL025.

The driver, device tree overlay and gateware were added in Sprint 1. The radio service and SDR applications will be tested in Sprint 2.

#### Device tree overlays

A separate source file named `radioberry.dts` is used for each driver.

- **[Pi 4 overlay](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-4/device_driver/driver/radioberry.dts)** — GPIO 25 is assigned to the sample-ready signal. The other pins are set in the driver for [FPGA configuration](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-4/device_driver/driver/radioberry_gateware.h) and [sample transfer and SPI](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-4/device_driver/driver/radioberry_firmware.h).
- **[Pi 5 PIO overlay](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-5/device_driver/pio-mode/driver/radioberry.dts)** — RP1 PIO and SPI0 are enabled. GPIO pins are assigned for FPGA configuration and sample transfer.

The source file is compiled into `radioberry.dtbo` and saved in the `overlays` directory on the boot partition. The overlay is loaded at boot with `dtoverlay=radioberry` in `config.txt`.

# Target Build System

[Buildroot](https://buildroot.org/) 2026.11 is used in [Docker](https://docs.docker.com/build/) on the build PC. Board configurations and the RadioBerry package are kept in a `BR2_EXTERNAL` tree.

Linux `6.18.66` is fixed in both board configurations for Sprint 1. This version was tested on both boards.

# Hardware Platform

Both Raspberry Pi boards were supplied by the author. Each board has 8 GB of RAM. A RadioBerry V2.0 clone is fitted on each 40-pin header.

The board configurations were based on the Buildroot examples for [Pi 4](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi4_64_defconfig) and [Pi 5](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi5_defconfig).

Buildroot examples are listed in the [course hardware guide](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms). Pi 3 is selected by default in the course [Raspberry Pi example](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support).

### Sprint 1 results

Both images were booted on the matching boards. SSH login over Ethernet was verified and boot logs were saved. The driver and overlay were loaded on each Pi. Both gateware checksums and FPGA activation were verified. The device `/dev/radioberry` was created on both boards.

| Board | Kernel | RadioBerry driver | FPGA | USB audio device |
| --- | --- | --- | --- | --- |
| Pi 4 Model B Rev 1.5 | `6.18.66-v8` | GPIO 4.02 | 10CL016 | Apple USB-C to 3.5 mm adapter |
| Pi 5 Model B Rev 1.0 | `6.18.66-v8-16k` | RP1 PIO 5.55 | 10CL025 | Apple USB EarPods |

- **Pi 4** — The older [RadioBerry software release for Pi 4](https://github.com/pa3gsb/Radioberry-2.x/releases/tag/radioberry) is marked as deprecated. Driver 4.02 was built with a corrected interrupt handler and tested on the board.
- **Pi 5** — RP1 PIO was built as a module (`CONFIG_RP1_PIO=m`), as required by the [RadioBerry installer for Pi 5](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-5/releases/dev/radioberry_install.sh). Driver 5.55 was tested with this module.

Radio reception and audio playback have not been tested on these images. The display, power supply ratings and antenna still need to be confirmed in [02_5](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Schedule#02_5).

# Open Source Projects Used

- [Buildroot](https://buildroot.org/) and [Docker](https://docs.docker.com/build/) — Image builds
- [Raspberry Pi Linux](https://github.com/raspberrypi/linux) and [firmware](https://github.com/raspberrypi/firmware) — Board support
- [Dropbear](https://github.com/mkj/dropbear) — SSH access
- [RadioBerry 2.x](https://github.com/pa3gsb/Radioberry-2.x) — Drivers, public FPGA gateware and radio service
- [piHPSDR](https://github.com/dl1ycf/pihpsdr) with the [WDSP signal processing library](https://github.com/dl1ycf/pihpsdr/tree/master/wdsp) — First SDR application
- [SDRberry](https://github.com/paulh002/sdrberry) with [SoapySDR](https://github.com/pothosware/SoapySDR) — Second SDR application under review

The [SoapyRadioberry](https://github.com/paulh002/SoapyRadioberry) plug-in is incompatible with the Pi 4 driver. Custom gateware is included with this plug-in. An older GPIO driver is used by the [SDRberry installer](https://github.com/paulh002/sdrberry/blob/master/install/install.sh) on Pi 5. Access through [SoapyHPSDR](https://github.com/paulh002/SoapyHPSDR) still needs to be tested. If a different driver or gateware is required, another application will be selected.

# Previously Discussed Content

The kernel was cross-compiled with Buildroot. The same build system will be used for the applications. Linux drivers and startup scripts are used to set up the radio. Changes are tracked in Git. SPI and device tree checks are described in the [course hardware guide](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints). Kernel messages are checked with `dmesg` over SSH.

No source code from previous assignments will be copied.

# New Content

**Course topics beyond the assignments** — A separate RadioBerry device tree overlay and boot settings are included for each Pi.

**New topics** — FPGA gateware is loaded by the driver. Radio samples will be received through GPIO or RP1 PIO. The spectrum will be calculated with a fast Fourier transform (FFT) using existing digital signal processing (DSP) libraries. Applications will be switched from the Pi display.

Image size, RAM use, and boot time will be measured in Sprint 2. The measurements will be repeated after optimization in Sprint 3.

A simple tuning application may be added if time permits. New gateware and interfaces such as Quad SPI will be left until after the course.

# Shared Material

This project is not being submitted for another course. No material from other courses or previous student projects will be used.

# Source Code Organization

The build script and source code are kept in [SP9TKO/radioberry-buildroot](https://github.com/SP9TKO/radioberry-buildroot). The [Sprint 1 code](https://github.com/SP9TKO/radioberry-buildroot/commit/6477cb02870e0aabfcabbcb62a26d50d329ba791) is available for review.

- `build.sh` — Image build in Docker
- `external/configs/` — Pi 4 and Pi 5 configurations
- `external/package/radioberry/` — Driver, gateware and overlay
- `README.md` — Build and SSH instructions
- `./tests/check.sh` — Configuration check for both boards

The application switcher will be added in Sprint 3. Upstream software is listed above. The project overview and schedule are kept in the [wiki](https://github.com/SP9TKO/radioberry-buildroot/wiki). Tasks are tracked in [GitHub Issues](https://github.com/SP9TKO/radioberry-buildroot/issues).

# Schedule Page

The sprint tasks, dependencies and blockers are listed on the [Project Schedule](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Schedule).

All tasks are assigned to **Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)). A Definition of Done (DoD) is included in each issue. Test results are added before the issue is closed.
