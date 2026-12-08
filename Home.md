# Radioberry Buildroot

Dedicated Linux for RadioBerry V2.0 on Raspberry Pi 4 and Pi 5.

RadioBerry is an amateur radio board with an FPGA. It sends digital radio samples to the Raspberry Pi. An SDR application processes these samples, shows signals on the display, and plays audio.

The goal is to build a ready Linux image with one command. Buildroot will include the required kernel, driver, public gateware, and SDR applications. Docker will provide the build environment on my computer.

## Main goals

- Build separate images for Pi 4 and Pi 5.
- Run two compatible SDR applications and switch between them from the Pi display.
- Reduce image size, RAM use, and boot time.
- Target 1 GB RAM without swap and verify this on hardware.

The course demonstration will focus on reception. New FPGA interfaces are future work.

## Project pages

- [Project Overview](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview) — project goals, hardware, software, and scope.
- [Project Schedule](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Schedule) — sprint plan, tasks, and status.