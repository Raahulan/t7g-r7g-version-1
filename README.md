# T7G and R7G Version 1 PCB Design

A learning-focused PCB design project containing the **T7G and R7G Version 1**
boards, developed using **KiCad 10**.

The main purpose of this project was to gain practical experience in electronic
schematic development, PCB layout, component placement, routing, footprint
management, design-rule checking, and 3D PCB visualisation.

![T7G and R7G Version 1](cover.jpeg)

## Project Overview

This repository documents the first PCB design version of the T7G and R7G
system. The uploaded project images show:

- Circuit schematic development
- Arduino Nano and ESP32-S3 related sections
- RF module and antenna connections
- Power-input and regulation sections
- LEDs, push buttons, buzzer, relay, and connector interfaces
- Through-hole component placement
- Two-layer PCB routing
- Mounting-hole and board-outline design
- KiCad 3D visualisation

## Main Objective

The main objective of this project was to develop practical **PCB designing
skills** using KiCad 10 rather than to present a final production-ready
commercial board.

Skills gained include:

- Creating and organising schematic sheets
- Selecting symbols and assigning footprints
- Defining PCB board shapes
- Placing components logically
- Routing front and back copper layers
- Adding power and ground connections
- Designing RF and antenna connection areas
- Adding silkscreen labels and reference markings
- Checking the design in KiCad's 3D Viewer
- Understanding manufacturing-output requirements

## Software

- **EDA Software:** KiCad 10
- **Project Type:** Electronic schematic and PCB design
- **PCB Style:** Two-layer through-hole PCB
- **Development Stage:** Version 1 / learning prototype

## Repository Structure

```text
t7g-r7g-version-1-kicad/
├── Hardware/
│   ├── T7G/
│   │   └── KiCad/
│   ├── R7G/
│   │   └── KiCad/
│   └── Shared-Libraries/
├── Manufacturing/
│   ├── T7G/Gerbers/
│   ├── R7G/Gerbers/
│   ├── BOM/
│   └── Pick-and-Place/
├── Documentation/
├── Images/
├── cover.jpeg
├── README.md
├── LICENSE
├── .gitignore
└── UPLOAD_GUIDE.md
```

## Project Images

### R7G Receiver Schematic

![R7G receiver schematic](Images/01-r7g-receiver-schematic.jpeg)

### R7G PCB Layout

![R7G receiver PCB layout](Images/02-r7g-receiver-pcb-layout.jpeg)

### R7G PCB 3D View

![R7G receiver PCB 3D view](Images/03-r7g-receiver-3d-view.jpeg)

### T7G PCB Layout

![T7G PCB layout](Images/04-t7g-pcb-layout.jpeg)

### T7G PCB 3D View

![T7G PCB 3D view](Images/05-t7g-3d-view.jpeg)

### ESP32-S3 Module Schematic

![ESP32-S3 module schematic](Images/06-esp32-s3-module-schematic.jpeg)

## Recommended KiCad Files

Add the original KiCad project files to the following folders:

```text
Hardware/T7G/KiCad/
Hardware/R7G/KiCad/
```

Typical KiCad project files include:

```text
*.kicad_pro
*.kicad_sch
*.kicad_pcb
*.kicad_prl
*.kicad_sym
*.kicad_mod
```

## Manufacturing Outputs

Before manufacturing, generate and verify:

- Gerber files
- Drill files
- Bill of Materials
- Pick-and-place files, when required
- Board dimensions
- Design Rule Check results
- Electrical Rule Check results

## Important Notice

This is a **Version 1 learning design**. The schematic, footprint assignments,
PCB routing, clearances, power requirements, component ratings, RF layout, and
manufacturing outputs must be reviewed and tested before practical deployment.

## Repository Name

```text
t7g-r7g-version-1-kicad
```

## Repository Description

```text
T7G and R7G Version 1 PCB designs developed in KiCad 10 as a practical project for learning schematic capture, PCB layout, routing, and 3D visualisation.
```

## Suggested GitHub Topics

```text
kicad
kicad-10
pcb-design
schematic-design
electronics
embedded-systems
arduino-nano
esp32-s3
rf
433mhz
transmitter
receiver
hardware-design
```

## License

This repository is provided under the MIT License. See the `LICENSE` file.
