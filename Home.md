# RadioBerry Buildroot

Dedicated Linux for RadioBerry V2.0 on Raspberry Pi 4 and Pi 5.

RadioBerry is an amateur radio board that sends digital samples to the Raspberry Pi. A software-defined radio (SDR) application processes the samples, displays the radio spectrum, and plays audio.

The goal is to build a bootable microSD card image for each Pi model with one command. Buildroot will run in Docker on the host computer. Each image will include the Linux kernel, the RadioBerry driver, matching public FPGA gateware, and two SDR applications.

## Main goals

- Build separate images for Pi 4 and Pi 5.
- Use the Pi display to switch between two SDR applications. Only one application will use the radio at a time.
- Reduce image size, RAM use, and boot time.
- Verify that the system runs on a Raspberry Pi with 1 GB of RAM and no swap.

The course demonstration will focus on reception and use an HDMI display with USB touch input. Support for the official Raspberry Pi Touch Display 2 on Pi 5 may be added in Sprint 3 if time permits, or after the course.

New FPGA interfaces are outside the scope of the course project.

## Project pages

- [Source repository](https://github.com/SP9TKO/radioberry-buildroot) — README and project files.
- [Project Overview](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview) — project goals, hardware, software, and scope.
- [Project Schedule](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Schedule) — sprint plan, tasks, and status.

## Current status

Sprint 0 is in progress. The proposal and Sprint 1 tasks are being prepared. Image builds and hardware tests are planned.

This is a solo final project by **Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)) for **Linux Embedded System Topics and Projects**.
