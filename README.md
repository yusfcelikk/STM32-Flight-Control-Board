# STM32-Based Flight Control Board

**Personal Hardware Design Project | Rev. 1.0 | 2026**

A custom four-layer flight control board designed in Altium Designer around the STM32F405RGT6 microcontroller. The project focuses on embedded hardware design, sensor integration, power management, communication interfaces and multilayer PCB layout for unmanned aerial vehicle (UAV) applications.

![Flight control board — 3D perspective](PCB_3D_Perspective.png)

## Hardware Specifications

| Feature | Specification |
| --- | --- |
| Microcontroller | STM32F405RGT6 — ARM Cortex-M4 |
| PCB | 4-layer design |
| IMU | ICM-42688-P — 3-axis accelerometer and 3-axis gyroscope |
| Barometer | BMP390 |
| Magnetometer | LIS2MDLTR |
| CAN transceiver | TCAN332 |
| Power management | TPS54202 buck converter, TLV75533 and TPS7A2033 LDOs |
| Current sensing | INA281 with shunt resistor |
| Interfaces | SPI, I2C, CAN, UART, USB-C and SWD |
| Actuator interfaces | Four servo outputs and one ESC control output |
| Design software | Altium Designer |

## System Architecture

- **Processing:** STM32F405 microcontroller with clock, reset, boot configuration and SWD programming/debug interface.
- **Sensor interfaces:** SPI-based IMU and I2C-based barometer and magnetometer.
- **External communication:** CAN bus, USB Full-Speed via USB-C, UART interfaces for GPS and telemetry, and GPIO expansion.
- **Power management:** Protected battery input, 5 V buck conversion, separate 3.3 V digital and sensor supply rails, and an independent external 5 V servo supply input.
- **Monitoring and control:** Battery voltage and current measurement circuits, servo PWM outputs and an ESC control interface.

## PCB Design and Engineering Considerations

The PCB was designed with functional separation between power conversion, digital processing, sensor circuits and external interfaces.

| Layer | Function |
| --- | --- |
| L1 — Top | Component placement and signal routing |
| L2 — GND | Ground reference plane |
| L3 — POWER | Power distribution and routing |
| L4 — Bottom | Additional signal routing |

Key design considerations include:

- Component placement and local power supply decoupling.
- Differential routing for USB and CAN signals.
- Signal integrity and return-path considerations.
- Separation of switching power circuitry from sensitive sensor circuits.
- Power distribution using copper pours and vias.
- Schematic capture, footprint selection, PCB routing and design rule checking (DRC).

## PCB Visualization

### 3D Top View

![Flight control board — top view](PCB_3D_Front.png)

### Top Layer

![Top layer routing](Top_Layer.png)

### Bottom Layer

![Bottom layer routing](Bottom_Layer.png)

## Design Files

- [Schematic documentation (PDF)](Schematics.pdf)

## Design Status

This repository documents the hardware design of Revision 1.0. The board has not yet been fabricated or physically tested. Firmware development, electrical bring-up, hardware validation and flight testing are outside the current project scope. Production readiness and compliance have not been established.

## Technical Skills Demonstrated

`Altium Designer` · `STM32` · `Schematic Capture` · `Multilayer PCB Design` · `Power Management` · `Sensor Electronics` · `Communication Interfaces` · `Signal Integrity Considerations` · `Hardware Design`
