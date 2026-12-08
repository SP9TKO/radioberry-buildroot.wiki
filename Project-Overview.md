# Overview

**Radioberry Buildroot -> Dedicated Linux for Raspberry Pi SDR**

The main idea is a dedicated Linux image for RadioBerry V2.0 on Raspberry Pi 4 and Pi 5. A user should be able to build an image with one command and write it to a SD card.

SDR means Software Defined Radio. Radioberry and its FPGA send digital radio samples to the Pi. The radio application processes these samples, shows signals on the screen, and plays audio.

Curently Radioberry is installed directly on Raspberry Pi OS. I want to include the required drivers and applications in one ready custom dedicated image.

The main goals are:

- Build separate images for Pi 4 and Pi 5.
- Run and switch between two compatible SDR applications on a Pi display.
- Reduce image size, RAM use, and boot time.
- Target 1 GB RAM without swap. Confirm this on hardware.

The course demonstration will focus on reception, transmition is not tested. I will use public Radioberry gateware and its matching driver.

## Hardware setup

```mermaid
flowchart TD
    ANT["Receive antenna"] --> RB["Radioberry board with FPGA"]
    RB <-->|"40-pin header"| PI["Raspberry Pi 4 or 5"]
    PI -->|"HDMI"| DISPLAY["Display"]
    PI -->|"USB"| AUDIO["Audio output"]
    INPUT["Keyboard and/or mouse and/or touch screen"] -->|"USB"| PI
```

One Pi is connected to the Radioberry board at a time. HDMI, tach screen and USB audio are the planned connections.

## Software setup

```mermaid
flowchart TD
    BUILD["Docker and Buildroot on PC"] --> IMAGE["SD-card image"]
    IMAGE --> APP
    IMAGE --> LINUX
    IMAGE --> GATEWARE
    subgraph PI["Software on Raspberry Pi"]
        APP["SDR application"] <-->|"Samples and control"| LINUX["Linux and radio support"]
        GATEWARE["Public gateware file"] --> LINUX
    end
    LINUX <-->|"Loads gateware and exchanges samples"| FPGA["Radioberry FPGA"]
```

An FPGA is a programmable hardware chip (intel Cyclone X CL016 or CL025) used by Radioberry board variant. Gateware is its configuration. Linux radio support includes the driver and required services.

# Target Build System

Buildroot with project settings in `BR2_EXTERNAL` will be used. Docker will provide the build environment on local machine. Working images will use fixed software versions. Updates will be tested first.

# Hardware Platform

I will use my own Raspberry Pi 4, Pi 5, and two variants of RadioBerry V2.0 board clones.

Each setup also needs a microSD card, power supply, antenna, display, input devices, and audio output.

The project will be started from the Buildroot board configurations and test the kernel, driver, and gateware together.

# Open Source Projects Used

- Radioberry 2.x: public gateware, driver, and radio service.
- piHPSDR: first SDR application candidate.
- WDSP: signal processing library used by piHPSDR.
- SDRberry: candidate for the second application.
- SoapySDR and SoapyRadioberry: possible support for SDRberry.

The second application must work with the selected public gateware and driver. I will check this in Sprint 1.

# Previously Discussed Content

I will use Buildroot, cross-compilation, Linux drivers, startup scripts, Git, and debugging methods from the course.

There is no copy source code from previous assignments.

# New Content

New work includes FPGA loading, radio sample transfer, and application switching. The applications use existing digital signal processing (DSP) libraries.

A simple tuning application is an optional bonus. New gateware and connections such as Quad SPI are future work after the course sprints.

# Shared Material

This project is not being submitted for another course. No material from other courses or previous student projects is planned.

# Source Code Organization

The main repository is `SP9TKO/radioberry-buildroot`. It will contain the Buildroot setup, packages, Docker files, scripts, applications, and test notes.

The wiki will contain the Project Overview and Schedule. No extra source repositories are planned. The course planning repository name will be added later.

# Schedule Page

See the Schedule page in the same repository wiki. I plan three sprints of about 15 hours each.

This is a solo project by SP9TKO. I am responsible for all work. Completion criteria and test results will be kept in the issues.