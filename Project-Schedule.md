# Project Schedule

All tasks are assigned to **Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)).

[Project Overview](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview) · [GitHub Issues](https://github.com/SP9TKO/radioberry-buildroot/issues)

## Sprint plan

✔️ Complete · ➕ In progress · ❌ Not started · 🔴 Blocked

| Sprint | Main work | Status |
| --- | --- | --- |
| 0 | Project proposal and schedule | ✔️ |
| 1 | Linux images, boot and RadioBerry drivers | ✔️ |
| 2 | Radio service, reception and measurements | ➕ |
| 3 | Application switching and optimization | ❌ |

### Blockers

- [02_3](#02_3) — The [Fortran library required by SDRberry](https://github.com/paulh002/sdrberry/blob/dc93f16e988fcfdac898d993b2165f196c30cd9b/CMakeLists.txt#L15-L35) is missing from the toolchain. The [direct RadioBerry plug-in](https://github.com/paulh002/SoapyRadioberry) is also incompatible with the Pi 4 driver. Access through the radio service will be checked.

## Sprint 1 — Build the system

The Sprint 1 changes were saved in commit [6477cb0](https://github.com/SP9TKO/radioberry-buildroot/commit/6477cb02870e0aabfcabbcb62a26d50d329ba791). Both images were built in Docker. Boot, SSH access and FPGA activation were verified on both boards. The hardware checks still open in [01_1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) are listed under [02_5](#02_5).

### Student Issues

| Task | Depends on | Blocks | Status |
|---|---|---|---|
| [01_1: Review hardware and software #1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) | None | 01_2, 01_3 | ✔️ |
| [01_2: Docker build #4](https://github.com/SP9TKO/radioberry-buildroot/issues/4) | 01_1 | 01_4 | ✔️ |
| [01_3: Buildroot configurations #5](https://github.com/SP9TKO/radioberry-buildroot/issues/5) | 01_1 | 01_4 | ✔️ |
| [01_4: Boot and SSH #6](https://github.com/SP9TKO/radioberry-buildroot/issues/6) | 01_2, 01_3 | 01_5 | ✔️ |
| [01_5: RadioBerry integration #7](https://github.com/SP9TKO/radioberry-buildroot/issues/7) | 01_4 | 02_1 | ✔️ |

### Definition of Done (DoD)

- <a name="01_1"></a>**01_1** — RAM, FPGA type, USB audio devices and software versions are recorded. Driver support and both SDR applications are reviewed.
- <a name="01_2"></a>**01_2** — Each image is built with one command. A checksum, kernel version and build log are saved.
- <a name="01_3"></a>**01_3** — Both configurations are saved in the repository and verified with `./tests/check.sh`.
- <a name="01_4"></a>**01_4** — Both images are booted on the matching Pi. SSH login over Ethernet is verified and the boot logs are saved.
- <a name="01_5"></a>**01_5** — The driver, gateware and [device tree overlay](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview#device-tree-overlays) are installed for each Pi. The device `/dev/radioberry` and FPGA activation are verified.

## Sprints 2 and 3

### Sprint 2 — Radio reception

Both applications will be tested separately on each Pi. The same driver and public FPGA gateware will be used for both applications on that Pi.

| Task | Definition of Done | Depends on | Status |
| --- | --- | --- | --- |
| <a name="02_1"></a>**02_1** | The radio service is started on each Pi. Access to `/dev/radioberry` and HPSDR discovery are verified. Logs are saved. | [01_5](#01_5) | ➕ |
| <a name="02_2"></a>**02_2** | Tuning, spectrum display and USB audio are tested with piHPSDR on both boards. The radio is released when the application is closed. | [02_1](#02_1), [02_5](#02_5) | ❌ |
| <a name="02_3"></a>**02_3** | Tuning, spectrum display, USB audio and release of the radio are verified with a second application on both boards. | [02_1](#02_1), [02_5](#02_5), [blockers](#blockers) | 🔴 |
| <a name="02_4"></a>**02_4** | Image size, RAM use during reception and time from power-on until the application is ready are recorded for each Pi and application. | [02_2](#02_2), [02_3](#02_3) | ❌ |
| <a name="02_5"></a>**02_5** | The display model, both power supply ratings and the receive antenna are confirmed and recorded. | [01_1](#01_1) | ❌ |

For **02_1**, the service was tested locally on Pi 5. The radio device was opened and an HPSDR discovery reply was received. Automatic startup after a reboot still needs to be checked on the board. The service has not yet been tested on Pi 4.

<a name="sprint-3"></a>
### Sprint 3 — Application switching and optimization

The SDR application will be selected on the Pi display. The radio must be released before the other application is started. Image size, RAM use and boot time will be reduced. The Sprint 2 measurements will be repeated on the same hardware. Operation with 1 GB of RAM and no swap will be checked.

### Optional Pi 5 display support

HDMI and USB touch input will be used for the course demonstration. The official Raspberry Pi Touch Display 2 may be tested after the main Sprint 3 tasks are completed.

- Cable clearance and access to the power pins will be checked with the RadioBerry board fitted.
- The Pi 5 will be booted with the Touch Display 2 connected and HDMI disconnected. Screen orientation and touch input at all four corners will be checked.
- Tuning and application switching will be tested on the touchscreen. Reception and audio will be checked after each switch.
- The display model, settings and results will be recorded.

## Task updates

The sprint, Definition of Done, dependencies and blockers are listed in the issue. Before closure, the description is updated and the Definition of Done is checked. Test results, a commit link and any follow-up issue are added in a comment.
