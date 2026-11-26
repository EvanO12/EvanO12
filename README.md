## Hello! 👋
My name is Evan Owens, and I am a third year Computer Engineering Student at the University of British Columbia. I am passionate about embedded systems, firmware development, and the semiconductor industry. 

I previously worked for a year at Intel as a Firmware Engineer Intern, where I gained experience writing hardware interfacing firmware applications and drivers for SoC based microcontrollers. I also previously led the Embedded Systems team at UBC Solar, in writing safety critical embedded software for our Fourth Generation solar car. 

## Past Work
### [UBC Solar](https://github.com/UBC-Solar/firmware_v4)
I was the Embedded Lead of UBC Solar from June 2025 - August 2026. I led a team of 5 in writing drive control, and telemetry firmware across four ECUs on a solar car. I led our team's transition to a new build system and development environment, using CMake and VS Code. I also spent time working on the team's development flows to better match that of industry, including automated builds, unit testing, standarized debugging via JLink, and enforced code formatting.  

Before that, as a member of the team, I worked on telemetry firmware to log and transmit CAN messages OTA, drive control state machines, and common code libraries such as a FreeRTOS based CAN Communication layer and a Debug Print library.

### [EvanRTOS](https://github.com/EvanO12/EvanRTOS)
EvanRTOS is a custom Real Time Operating System built for ARM Cortex-M microcontrollers. It features a pre-emptive, Priority-Based Scheduler, Counting Semaphores, and Message Queues. It also supports task timeouts, and FPU context perservation during context switches. In the time since I did this project - I have learned a lot, and would do a lot of things differently. I am currently working on rewriting it in Rust (both to improve it, and to learn Rust).

### [Bootloader Prototype](https://github.com/EvanO12/Bootloader-Proto)
A custom bootloader prototype built on the STM32 F411RE microcontroller. It allows for the external flashing of the Microcontroller with new binaries over UART, from a host application written in Python. This project was designed in order to gain the skills and expertise to integrate a full, proper bootloader at UBC Solar. In the near future, we plan to use this as a basis of a CAN Bus and perhaps even OTA bootloader for all the electronic control units on our car.

### Other
I have gotten to work on a number of other cool projects through my course work at UBC. This has included:
- Autonomous self driving RC car algorithms using ROS2 and python.
- a Turing Complete RISC Machine in SystemVerilog.
- a Java based image processing program
and more!
  

### Contact
If you have any questions, please do not heisitate to contact me. You can email me at [evancdowens@gmail.com](mailto:evancdowens@gmail.com) or connect with me on LinkedIn [here](https://www.linkedin.com/in/evan-owens-62594128b/)

<!--
**EvanO12/EvanO12** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
