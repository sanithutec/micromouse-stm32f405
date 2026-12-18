# STM32F405 Micromouse

My first micromouse robot, built around an STM32F405RGT6. The current repository
contains PCB layout files and a component BOM. Firmware, build settings, test
results, and robot photos have not been added yet.

> **Project status:** Hardware files uploaded; documentation is being completed.
> Check the TODOs below before treating this as a reproducible build.

## Features

- STM32F405RGT6 microcontroller.
- Gyroscope / accelerometer hardware listed in the supplied BOM; exact part number
  and sensor configuration still need confirmation.
- Four phototransistors are listed in the BOM; confirm whether these are the
  maze-wall sensors and document their placement.
- Suction fan for additional grip, as described by the builder; fan model,
  power circuit, and control method are not in the supplied BOM.
- Two PCB layout files and the assembly/order BOM are included.

## Hardware

| Item | Details |
| --- | --- |
| Microcontroller | STM32F405RGT6 |
| IMU | Accelerometer/gyroscope IC listed in the BOM; exact manufacturer part number to verify |
| Maze sensors | BOM lists 4 phototransistors; sensor role and circuit details to verify |
| Drive | Motor-driver ICs appear in the BOM; motor type, model, and gearing are not specified |
| Extra grip | Suction fan (model and electrical details to be added) |
| PCB files | `hardware/pcb/board-3.lay6` and `hardware/pcb/encoder-board.lay6` |
| Full BOM | [`hardware/bom/micromouse-bom.xlsx`](hardware/bom/micromouse-bom.xlsx) |

### Components (BOM overview)

The spreadsheet is the source of truth for designators, footprints, JLCPCB part
numbers, and order quantities. It includes:

- 1 STM32 microcontroller.
- 1 accelerometer/gyroscope IC.
- 1 stepper-motor driver IC and 1 brushed-DC-motor driver IC.
- 4 phototransistors.
- 5 V and 1.8 V voltage regulators, passives, LEDs, switches, headers, and a
  buzzer.

The supplied BOM does not identify the motors, wheels, battery, fan, chassis, or
all sensor details. Add those parts and their exact models before publishing a
complete build guide.

## Repository layout

```text
firmware/       Firmware source and STM32CubeIDE project (not included yet)
hardware/
  bom/          Component / assembly BOM
  pcb/          PCB design files
docs/           Build notes, wiring, calibration, and maze-solving details
images/         Robot, PCB, and demo photos/videos
```

## Firmware

Firmware source was not included in the uploaded files. Add the source and
STM32CubeIDE project under `firmware/`, then document the toolchain version,
clock configuration, pin map, sensor calibration, and motor-control settings.

### Build and flash

These are general STM32CubeIDE steps; exact project settings cannot be verified
until the firmware project is added.

1. Install STM32CubeIDE and the ST-LINK USB driver for your operating system.
2. Connect an ST-LINK debugger to the board's SWDIO, SWCLK, GND, and target-voltage
   reference pins. Check the board schematic before powering it.
3. In STM32CubeIDE, import the project from `firmware/`.
4. Select the STM32F405RGT6 target if the project prompts for a device.
5. Build with **Project → Build Project** and resolve any project-specific errors.
6. Connect the debugger, choose **Run → Debug**, and confirm the ST-LINK/SWD
   settings when prompted. Use **Run** to flash and start the firmware.

Do not connect or power the robot until the board pinout and supply voltages have
been checked.

## Maze-solving approach

**To be documented:** Add the algorithm actually used (for example, flood fill),
how cells and walls are represented, the exploration/return strategy, and how
the robot chooses turns and speed. Do not describe an algorithm here until it is
implemented and tested on the robot.

## Results

**To be measured:** Add maze size, best completion time, run conditions, and
whether the result was a practice or competition run. Include a short note on
repeatability and any known issues.

## Photos and video

Add images to `images/` and link them here. A short demo video can be linked
below:

- Robot photos: _coming soon_
- Maze run video: _coming soon_
- PCB photos: _coming soon_

## Future improvements

- Add firmware, a pin map, wiring diagram, and reproducible build instructions.
- Verify the exact IMU, distance-sensor, motor, encoder, battery, and fan models.
- Document calibration, control loops, maze algorithm, and measured results.
- Add clear robot/PCB photos and a demonstration video.

## License

This starter repository uses the MIT License. See [`LICENSE`](LICENSE). If you
want a license tailored specifically to reusable hardware designs, consider
licensing the PCB files separately under CERN-OHL-P-2.0 and documenting that
choice clearly.
