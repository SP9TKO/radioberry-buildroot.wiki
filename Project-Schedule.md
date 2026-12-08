# Project Schedule

I am doing this project alone, as SP9TKO. I plan three sprints, about 15 hours each and 45 hours in total. Sprint 0 is for the proposal, wiki, and tasks.

For the course project, I will use the public Radioberry gateware and its matching driver.

## Sprint plan

| Sprint | Main work | Status |
| --- | --- | --- |
| 0 | Prepare the wiki and tasks | In progress |
| 1 | Build and boot images for Pi 4 and Pi 5 | To do |
| 2 | Get the radio and two SDR applications working | To do |
| 3 | Optimize the system and add application switching | To do |

## Sprint 1 — Build the system

Docker will run on my computer. I will prepare a separate image for each Pi model.

| Task | Work | Hours | Depends on | Status |
| --- | --- | --- | --- | --- |
| 01_1 | Check hardware. Select software versions and two SDR application candidates. | 2 | None | To do |
| 01_2 | Prepare Docker and a one-command build script. | 3 | 01_1 | To do |
| 01_3 | Add Buildroot configurations for Pi 4 and Pi 5. | 3 | 01_1 | To do |
| 01_4 | Build both images and test boot on the Pi boards. | 4 | 01_2, 01_3 | To do |
| 01_5 | Build the driver and include matching public gateware. | 3 | 01_4 | To do |