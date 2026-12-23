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

- [02_3](https://github.com/SP9TKO/radioberry-buildroot/issues/10) — The [Fortran library required by SDRberry](https://github.com/paulh002/sdrberry/blob/dc93f16e988fcfdac898d993b2165f196c30cd9b/CMakeLists.txt#L15-L35) is missing from the toolchain. The [direct RadioBerry plug-in](https://github.com/paulh002/SoapyRadioberry) is also incompatible with the Pi 4 driver. Access through the radio service will be checked.

## Sprint 1 — Build the system

The Sprint 1 changes were saved in commit [6477cb0](https://github.com/SP9TKO/radioberry-buildroot/commit/6477cb02870e0aabfcabbcb62a26d50d329ba791). Both images were built in Docker. Boot, SSH access and FPGA activation were verified on both boards. The hardware checks still open in [01_1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) are listed under [02_5](https://github.com/SP9TKO/radioberry-buildroot/issues/2).

### Issues

| Task | Depends on | Blocks | Status |
|---|---|---|---|
| [01_1: Review hardware and software #1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) | None | 01_2, 01_3 | ✔️ |
| [01_2: Docker build #4](https://github.com/SP9TKO/radioberry-buildroot/issues/4) | 01_1 | 01_4 | ✔️ |
| [01_3: Buildroot configurations #5](https://github.com/SP9TKO/radioberry-buildroot/issues/5) | 01_1 | 01_4 | ✔️ |
| [01_4: Boot and SSH #6](https://github.com/SP9TKO/radioberry-buildroot/issues/6) | 01_2, 01_3 | 01_5 | ✔️ |
| [01_5: RadioBerry integration #7](https://github.com/SP9TKO/radioberry-buildroot/issues/7) | 01_4 | 02_1 | ✔️ |

## Sprint 2 — Radio reception

Both applications will be tested separately on each Pi. The same driver and public FPGA gateware will be used for both applications on that Pi.

| Task | Depends on | Blocks | Status |
|---|---|---|---|
| [02_1: RadioBerry service #8](https://github.com/SP9TKO/radioberry-buildroot/issues/8) | [01_5](https://github.com/SP9TKO/radioberry-buildroot/issues/7) ✔️ | [02_2](https://github.com/SP9TKO/radioberry-buildroot/issues/9), [02_3](https://github.com/SP9TKO/radioberry-buildroot/issues/10) | ➕ In progress |
| [02_2: piHPSDR reception #9](https://github.com/SP9TKO/radioberry-buildroot/issues/9) | [02_1](https://github.com/SP9TKO/radioberry-buildroot/issues/8), [02_5](https://github.com/SP9TKO/radioberry-buildroot/issues/2) | [02_4](https://github.com/SP9TKO/radioberry-buildroot/issues/11) | ❌ Planned |
| [02_3: Second SDR application #10](https://github.com/SP9TKO/radioberry-buildroot/issues/10) | [02_1](https://github.com/SP9TKO/radioberry-buildroot/issues/8), [02_5](https://github.com/SP9TKO/radioberry-buildroot/issues/2), [Blockers](#blockers) | [02_4](https://github.com/SP9TKO/radioberry-buildroot/issues/11) | 🔴 Blocked |
| [02_4: Performance measurements #11](https://github.com/SP9TKO/radioberry-buildroot/issues/11) | [02_2](https://github.com/SP9TKO/radioberry-buildroot/issues/9), [02_3](https://github.com/SP9TKO/radioberry-buildroot/issues/10) | None | ❌ Planned |
| [02_5: Confirm the display, power supplies and receive antenna #2](https://github.com/SP9TKO/radioberry-buildroot/issues/2) | None. Follow-up to [01_1](https://github.com/SP9TKO/radioberry-buildroot/issues/1) | [02_2](https://github.com/SP9TKO/radioberry-buildroot/issues/9), [02_3](https://github.com/SP9TKO/radioberry-buildroot/issues/10) | ❌ Planned |

For **02_1**, the service was tested locally on Pi 5. The radio device was opened and an HPSDR discovery reply was received. Automatic startup after a reboot still needs to be checked on the board. The service has not yet been tested on Pi 4.

<a name="sprint-3"></a>
## Sprint 3 — Application switching and optimization

The SDR application will be selected on the Pi display. The radio must be released before the other application is started. Image size, RAM use and boot time will be reduced. The Sprint 2 measurements will be repeated on the same hardware. Operation with 1 GB of RAM and no swap will be checked.

### Optional Pi 5 display support

HDMI and USB touch input will be used for the course demonstration. The official Raspberry Pi Touch Display 2 may be tested after the main Sprint 3 tasks are completed.

- Cable clearance and access to the power pins will be checked with the RadioBerry board fitted.
- The Pi 5 will be booted with the Touch Display 2 connected and HDMI disconnected. Screen orientation and touch input at all four corners will be checked.
- Tuning and application switching will be tested on the touchscreen. Reception and audio will be checked after each switch.
- The display model, settings and results will be recorded.

## Task updates

The sprint, Definition of Done, dependencies and blockers are listed in the issue. Before closure, the description is updated and the Definition of Done is checked. Test results, a commit link and any follow-up issue are added in a comment.
