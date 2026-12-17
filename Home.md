# ROV Thrust Control System Wiki

Welcome to the documentation for the Arduino ROV thrust-control system.

## Start Here

- [Getting Started](Getting-Started)
- [Hardware Reference](Hardware)
- [Firmware Overview](Firmware)
- [Controls and Arm/Disarm Behavior](Controls)
- [Safety Procedures](Safety)
- [Proof-of-Concept Programs](Proof-of-Concepts)
- [Calibration Guide](Calibration)
- [Development Roadmap](Roadmap)

## Project Summary

The system controls two underwater thrusters with an Arduino Uno R4 Minima, two ESCs, an analog joystick, and an MPU6050 IMU. The current firmware provides joystick differential-thrust control with neutral-stick arming and disarming.

## Repository Layout

```text
firmware/
  rov_full_controller_v1/
  poc/
docs/
  wiki/
```

The main controller is `firmware/rov_full_controller_v1/rov_full_controller_v1.ino`. Individual POC sketches live under `firmware/poc/`.
