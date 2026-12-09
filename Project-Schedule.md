# Project Schedule

**Taras Kuchynskyy** ([SP9TKO](https://github.com/SP9TKO)) is responsible for all tasks. Sprint 0 covers the proposal, wiki, and task planning. About 15 hours are planned for each of the three implementation sprints, for a total of 45 hours.

The [Project Overview](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview) describes the hardware and software. On each Pi, both SDR applications must work with the same public RadioBerry gateware and driver.

## Sprint plan

| Sprint | Main work | Status |
| --- | --- | --- |
| 0 | Prepare the wiki and tasks | In progress |
| 1 | Build and boot images for Pi 4 and Pi 5 | To do |
| 2 | Get the radio and two SDR applications working | To do |
| 3 | Optimize the system and add application switching | To do |

### Blockers

The initial review was completed in Sprint 0. No blockers were found that would delay the start of Sprint 1. Any new blockers will be recorded in the relevant GitHub issues.

## Sprint 1 — Build the system

Buildroot will run in Docker on the host computer. A separate image will be built for each Pi model.

| Task | Work | Hours | Depends on | Status |
| --- | --- | --- | --- | --- |
| 01_1 | Check the hardware and driver support. Select software versions and two SDR applications for testing. | 2 | None | To do |
| 01_2 | Set up Docker and write a script to build an image with one command. | 3 | 01_1 | To do |
| 01_3 | Add Buildroot configurations for Pi 4 and Pi 5. | 3 | 01_1 | To do |
| 01_4 | Build both base images and boot each one on the matching Pi. | 4 | 01_2, 01_3 | To do |
| 01_5 | Add the RadioBerry driver, matching public gateware, and device tree overlay to each image. | 3 | 01_4 | To do |

### Definition of Done (DoD)

- **01_1** — The Pi models, RAM sizes, FPGA variants, display, audio devices, and software versions are recorded. The review covers Pi 4 driver compatibility, RP1 PIO support in the Pi 5 kernel, and whether both applications can use the same driver and gateware on each Pi. Any blockers are listed.
- **01_2** — A single command selects the Pi model and starts the build in Docker. The build instructions are in the repository.
- **01_3** — Both board configurations are stored in the project's `BR2_EXTERNAL` tree.
- **01_4** — Each base image boots to a Linux shell on the matching Pi. Build and boot logs are saved for both boards.
- **01_5** — The driver builds for both kernels. Each image contains the correct kernel module and gateware for the selected FPGA. The overlay is built from the [RadioBerry device tree source for that Pi model](https://github.com/SP9TKO/radioberry-buildroot/wiki/Project-Overview#device-tree-overlays). The boot partition contains `overlays/radioberry.dtbo`, and `config.txt` includes `dtoverlay=radioberry`. The Pi model and FPGA variant are recorded for each check.

## Sprints 2 and 3

- **Sprint 2** — Test both applications separately on each Pi with the same driver and gateware. Check reception, spectrum display, and audio. Record the image size, the time from power-on until the application is ready to use, and RAM use during reception.
- **Sprint 3** — Switch between applications from the Pi display. Check that the first application releases the radio before the second starts. Reduce image size, boot time, and RAM use, then repeat the Sprint 2 measurements on the same hardware. Verify that the system runs on a Raspberry Pi with 1 GB of RAM and no swap.

### Optional Pi 5 display support

The course demonstration will use HDMI for video and USB for touch input and audio. Support for the official Raspberry Pi Touch Display 2 may be added to the Pi 5 image once the main Sprint 3 tasks are complete. If time runs out, this work will be left until after the course.

- Check cable clearance and access to the display power pins with the RadioBerry board installed.
- Boot the Pi 5 with the Touch Display 2 connected and HDMI disconnected. Check that touch input matches the screen orientation and that taps register in the right place near all four corners.
- Use the touchscreen to tune the radio in each application and switch between them. Check reception and audio after each switch.
- Record the display model, configuration, and test results.

## Task updates

Each task will have a [GitHub issue](https://github.com/SP9TKO/radioberry-buildroot/issues) assigned to SP9TKO. Each task ID in the schedule will link to its issue. The issue will include the sprint, status, Definition of Done, dependencies, and any blockers.

The status will be updated as work progresses. Before an issue is closed, the task will be checked against its Definition of Done. The test results and a commit reference will be added to the issue.
