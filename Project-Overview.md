# Overview

**RadioBerry Buildroot — Dedicated Linux for Raspberry Pi SDR**

The goal is to build a dedicated Linux system for RadioBerry V2.0 on Raspberry Pi 4 and Pi 5. A single command will build a bootable image for the selected Pi model. The image can then be written to a microSD card.

SDR stands for software-defined radio. The FPGA on the RadioBerry board sends digital samples to the Pi. The SDR application processes the samples, displays the radio spectrum, and plays audio.

## Project Goals and Motivation

The aim is to run the radio without installing drivers and applications by hand.

- Build separate images for Pi 4 and Pi 5.
- Use the Pi display to switch between two SDR applications. Only one application will use the radio at a time.
- Reduce image size, RAM use, and boot time.
- Verify that the system runs on a Raspberry Pi with 1 GB of RAM and no swap.

The course demonstration will focus on reception. Transmission will not be tested. On each Pi, both applications must work with the same public RadioBerry gateware and driver.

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

Only one Pi and one display will be used at a time. The initial setup uses HDMI for video and USB for touch input and audio. The first boot tests will use SSH over Ethernet.

The official [Raspberry Pi Touch Display 2](https://www.raspberrypi.com/documentation/accessories/touch-display-2.html) is an optional alternative for Pi 5. Its DSI connector carries video and touch data. Power comes from the 40-pin header. With the RadioBerry board fitted, cable clearance and access to the power pins will be checked before testing. Support may be added in Sprint 3 if time permits, or after the course.

#### RadioBerry connections on the 40-pin header

The FPGA gateware is loaded through GPIO pins. SPI0 is used to send radio commands and read status. Received samples are transferred over separate GPIO lines. The Pi 4 driver reads eight bits at a time. On Pi 5, the RP1 chip uses programmable I/O (PIO) to read four bits at a time.

Header pins are physical positions on the connector. GPIO numbers are used in software. Both lists follow the signal order shown.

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

On Pi 4, GPIO 13 is used first to load the FPGA and then to receive data bit D2. The header also provides I²C on pins 3 and 5 (GPIO 2 and 3). The [official RadioBerry pinout](https://github.com/pa3gsb/Radioberry-2.x/wiki/GPIO-RPI---Radioberry) shows all 40 pins for both layouts.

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

An FPGA is a programmable chip. Depending on the board variant, RadioBerry uses a Cyclone 10 LP 10CL016 or 10CL025. Gateware is the configuration loaded into the FPGA. The gateware file must match the chip on the board.

Linux radio support includes the kernel driver, the device tree overlay, and the required radio services.

#### Device tree overlays

The RadioBerry project provides a separate device tree source file for each driver. Both files are named `radioberry.dts`, but their contents differ.

- **[Pi 4 overlay](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-4/device_driver/driver/radioberry.dts)** — The overlay assigns GPIO 25 to the sample-ready signal. The other pins are set in the driver code for [FPGA configuration](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-4/device_driver/driver/radioberry_gateware.h) and [sample transfer and SPI](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-4/device_driver/driver/radioberry_firmware.h).
- **[Pi 5 PIO overlay](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-5/device_driver/pio-mode/driver/radioberry.dts)** — The overlay enables RP1 PIO and SPI0. It also assigns the GPIO pins for FPGA configuration and sample transfer.

For each image, the matching source file will be compiled into `radioberry.dtbo` and placed in the `overlays` directory on the boot partition. The line `dtoverlay=radioberry` in `config.txt` tells the Pi to load the overlay at boot.

# Target Build System

[Buildroot](https://buildroot.org/) runs in [Docker](https://docs.docker.com/build/) on the host computer. Board configurations are kept in a `BR2_EXTERNAL` tree. RadioBerry packages will be added there. Software versions will be fixed for each working image. Updates will be tested before they are included.

# Hardware Platform

Both Raspberry Pi boards are supplied by the author. Each has 8 GB of RAM and a RadioBerry V2.0 clone on the 40-pin header. The RadioBerry on the Pi 4 uses a 10CL016 FPGA. The one on the Pi 5 uses a 10CL025.

The images use the upstream Buildroot configurations for [Pi 4](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi4_64_defconfig) and [Pi 5](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi5_defconfig) as starting points. The kernel, driver, device tree overlay, and matching gateware will be tested together on each Pi model.

The [course hardware guide](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms) points to the Buildroot examples. The [Raspberry Pi example](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support) defaults to Pi 3.

Both base images passed local checks. Boot tests on the boards are still pending.

- **Pi 4** — The [RadioBerry software release for Pi 4](https://github.com/pa3gsb/Radioberry-2.x/releases/tag/radioberry) is marked as deprecated. The driver still needs to be tested on the board.
- **Pi 5** — The kernel includes RP1 PIO support (`CONFIG_RP1_PIO=m`), as required by the [RadioBerry installer for Pi 5](https://github.com/pa3gsb/Radioberry-2.x/blob/master/SBC/rpi-5/releases/dev/radioberry_install.sh).

# Open Source Projects Used

- [Buildroot](https://buildroot.org/) builds the images, and [Docker](https://docs.docker.com/build/) provides the build environment.
- [Raspberry Pi Linux](https://github.com/raspberrypi/linux) and [firmware](https://github.com/raspberrypi/firmware) support both boards. [Dropbear](https://github.com/mkj/dropbear) provides SSH access.
- [RadioBerry 2.x](https://github.com/pa3gsb/Radioberry-2.x) provides the public gateware, driver, and radio service.
- [piHPSDR](https://github.com/dl1ycf/pihpsdr) is the first SDR application candidate. It includes the [WDSP signal processing library](https://github.com/dl1ycf/pihpsdr/tree/master/wdsp).
- [SDRberry](https://github.com/paulh002/sdrberry) is the second candidate. It uses [SoapySDR](https://github.com/pothosware/SoapySDR) and [SoapyRadioberry](https://github.com/paulh002/SoapyRadioberry) to access the radio.

SoapyRadioberry includes custom gateware and is incompatible with the Pi 4 driver. On Pi 5, the [SDRberry installer](https://github.com/paulh002/sdrberry/blob/master/install/install.sh) uses an older GPIO driver. Access through [SoapyHPSDR](https://github.com/paulh002/SoapyHPSDR) still needs testing. If SDRberry requires a different driver or gateware, another application will be selected.

# Previously Discussed Content

Buildroot will cross-compile the kernel and applications. Linux drivers and startup scripts will set up the radio and start its services. Changes will be tracked in Git. The [course hardware guide](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints) covers SPI and device tree checks. Kernel messages will be checked with `dmesg` over SSH.

No source code from previous assignments will be copied.

# New Content

**Course topics beyond the assignments** — Each image will include the RadioBerry device tree overlay and boot settings for its Pi model.

**New topics** — FPGA gateware will be loaded, radio samples will be received over GPIO or RP1 PIO, and applications will be switched from the Pi display. The applications use existing digital signal processing (DSP) libraries to process the samples and calculate the spectrum using a fast Fourier transform (FFT).

Image size, RAM use, and boot time will be measured in Sprint 2. The measurements will be repeated after optimization in Sprint 3.

A simple tuning application may be added if time permits. New gateware and interfaces such as Quad SPI will be left until after the course.

# Shared Material

This project is not being submitted for another course. No material from other courses or previous student projects will be used.

# Source Code Organization

The build system and project source code will be kept in [SP9TKO/radioberry-buildroot](https://github.com/SP9TKO/radioberry-buildroot).

- The build script is `build.sh`. Board configurations are kept in `external/configs/` in the `BR2_EXTERNAL` tree.
- The project code will include the application switcher and scripts.
- Build instructions are in `README.md`, tests in `tests/`, and test notes in `docs/`. The Sprint 1 files are still local.

Upstream radio software will come from the repositories linked above. The [wiki](https://github.com/SP9TKO/radioberry-buildroot/wiki) contains the project overview and schedule. Tasks will be tracked in [GitHub Issues](https://github.com/SP9TKO/radioberry-buildroot/issues).

# Schedule Page

The [Project Schedule](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Schedule) covers Sprint 0 for planning and three implementation sprints.

**Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)) is responsible for all tasks. Each issue will include a Definition of Done (DoD) and list any blockers. Test results will be added before the issue is closed.
