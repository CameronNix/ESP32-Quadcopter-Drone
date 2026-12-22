# ESP32-Quadcopter-Drone
A 250 mm quadcopter built from scratch around an ESP32, with custom C++ flight firmware and a custom 2-layer PCB.

## Features
- PID stabilization of roll, pitch and yaw
- MPU6500 gyroscope read over SPI at 94 Hz
- Individual PWM control of four BLHeli_S ESCs
- 2-layer KiCad PCB with 3.3 V / 5 V regulation and 3S LiPo input

## Hardware
| Part | Details |
|---|---|
| Microcontroller | ESP32 |
| Gyroscope | MPU6500 (SPI) |
| Motors | 2300KV brushless |
| ESCs | 4x BLHeli_S |
| Battery | 3S LiPo |
| Frame | 250 mm |

## How it works
The ESP32 reads rotation rates from the gyroscope, compares them to the target, and the PID loop adjusts each motor's PWM to correct the error.

## Repository layout
- `firmware/`: flight code
- `hardware/`: KiCad files, schematic PDF, Gerbers
- `docs/`: parts list and wiring notes
- `media/`: photos and video

## Challenges and what I learned
- Adding Pull down/up resistors throughout the circuit to make everything work correctly.
- Testing each component after implementing and before moving to the next step.

## Future improvements
- Implement PCB in 3D drone frame made in CAD software.
