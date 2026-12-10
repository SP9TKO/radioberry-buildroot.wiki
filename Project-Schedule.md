# Project Schedule

**Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)) is responsible for all tasks.

The [Project Overview](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview) describes the hardware and software. On each Pi, both SDR applications must work with the same public RadioBerry gateware and driver.

## Sprint plan

✔️ Complete · ➕ In progress · ❌ Not started · 🔴 Blocked

| Sprint | Main work | Status |
| --- | --- | --- |
| 0 | Prepare the wiki and tasks | ✔️ |
| 1 | Build and boot images for Pi 4 and Pi 5 | ➕ |
| 2 | Get the radio and two SDR applications working | ❌ |
| 3 | Optimize the system and add application switching | ❌ |

### Blockers

- [01_5](#01_5) — RadioBerry integration depends on [boot tests on both boards](#01_4).
- [02_3](#02_3) — The toolchain lacks [the Fortran library required by SDRberry](https://github.com/paulh002/sdrberry/blob/dc93f16e988fcfdac898d993b2165f196c30cd9b/CMakeLists.txt#L15-L35). [SoapyRadioberry](https://github.com/paulh002/SoapyRadioberry) is also incompatible with the Pi 4 driver.

## Sprint 1 — Build the system

Both base images were built in Docker and passed local checks. Boot tests on both boards are still pending. The software review is complete, but the display, power supplies, and antenna still need to be confirmed.

### Student Issues

The status below reflects local work. Task IDs link to GitHub issues or to the completion checks below.

| Task | Work | Depends on | Blocks | Status |
| --- | --- | --- | --- | --- |
| [01_1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) | Check the hardware and driver support. Select software versions and two SDR applications for testing. | None | [01_2](#01_2), [01_3](#01_3) | ➕ |
| [01_2](#01_2) | Set up Docker and write a script to build an image with one command. | [01_1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) software review | [01_4](#01_4) | ✔️ |
| [01_3](#01_3) | Add Buildroot configurations for Pi 4 and Pi 5. | [01_1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) software review | [01_4](#01_4) | ✔️ |
| [01_4](#01_4) | Build both base images and boot each one on the matching Pi. | [01_2](#01_2), [01_3](#01_3) | [01_5](#01_5) | ➕ |
| [01_5](#01_5) | Add the RadioBerry driver, matching public gateware, and device tree overlay to each image. | [01_4](#01_4) | [02_1](#02_1) | 🔴 |

### Definition of Done (DoD)

- <a name="01_1"></a>**01_1** — The hardware, software versions and any compatibility issues are listed for each Pi.
- <a name="01_2"></a>**01_2** — One command per board builds the image in Docker and saves a checksum and build log.
- <a name="01_3"></a>**01_3** — Both Buildroot configurations are saved in the repository and pass `./tests/check.sh`.
- <a name="01_4"></a>**01_4** — Both boards boot and accept SSH logins over Ethernet. Boot logs are saved.
- <a name="01_5"></a>**01_5** — Each image includes the correct RadioBerry driver, FPGA gateware and [device tree overlay](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview#device-tree-overlays).

## Sprints 2 and 3

- **Sprint 2** — Test both applications separately on each Pi with the same driver and gateware. Check reception, spectrum display, and audio. Record the image size, the time from power-on until the application is ready to use, and RAM use during reception.

  - <a name="02_1"></a>❌ **02_1** — After [01_5](#01_5), check that the radio service opens `/dev/radioberry` on both boards and responds to discovery.
  - <a name="02_2"></a>❌ **02_2** — Use the [radio service](#02_1) to check tuning, spectrum display, and USB audio in piHPSDR on both boards.
  - <a name="02_3"></a>🔴 **02_3** — Repeat the same checks with a second application and the [same service](#02_1). See [Blockers](#blockers).
  - <a name="02_4"></a>❌ **02_4** — Record the measurements for [piHPSDR](#02_2) and the [second application](#02_3) on each board.

- <a name="sprint-3"></a>**Sprint 3** — Switch between applications from the Pi display. Check that the first application releases the radio before the second starts. Reduce image size, boot time, and RAM use, then repeat the Sprint 2 measurements on the same hardware. Verify that the system runs on a Raspberry Pi with 1 GB of RAM and no swap.

### Optional Pi 5 display support

The course demonstration will use HDMI for video and USB for touch input and audio. Support for the official Raspberry Pi Touch Display 2 may be added to the Pi 5 image once the main Sprint 3 tasks are complete.

- Check cable clearance and access to the display power pins with the RadioBerry board installed.
- Boot the Pi 5 with the Touch Display 2 connected and HDMI disconnected. Check that touch input matches the screen orientation and that taps register in the right place near all four corners.
- Use the touchscreen to tune the radio in each application and switch between them. Check reception and audio after each switch.
- Record the display model, configuration, and test results.

## Task updates

Each task will have a [GitHub issue](https://github.com/SP9TKO/radioberry-buildroot/issues) assigned to SP9TKO. Each task ID in the schedule will link to its issue. The issue will include the sprint, status, Definition of Done, dependencies, and any blockers.

Before an issue is closed, the task will be checked against its Definition of Done. The test results and a commit reference will be added to the issue.
