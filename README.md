<div align="center">

# Pump Power Controller

[![MicroPython](https://img.shields.io/badge/firmware-MicroPython-2B2728?logo=micropython&logoColor=white)](https://micropython.org/)
[![Raspberry Pi Pico W](https://img.shields.io/badge/controller-Raspberry%20Pi%20Pico%20W-A22846?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/products/raspberry-pi-pico/)
[![KiCad](https://img.shields.io/badge/hardware-KiCad-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![MQTT](https://img.shields.io/badge/protocol-MQTT-660066?logo=mqtt&logoColor=white)](https://mqtt.org/)
[![Status](https://img.shields.io/badge/status-active%20development-orange)](https://github.com/Lambchops118/Pump-Power-Controller)

</div>

A four-channel pump controller designed for the
[Monkey Butler](https://github.com/Lambchops118/Talos) home-automation system.
The repository contains the KiCad board design, manufacturing files, and
fail-safe MicroPython firmware for a Raspberry Pi Pico W.

The firmware accepts bounded pump commands over MQTT, queues requests, reports
state and health telemetry, and enforces local shutdown deadlines independently
of the network or the main Butler service.

## Repository layout

```text
Firmware/      Pico W firmware and device configuration
Hardware/      KiCad schematic, PCB, and project files
Manufacture/   Manufacturing and board-production files
```

