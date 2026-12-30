<div align="center">

# PawHaystack

### A tiny, low-power pet tracker designed around Nordic nRF52840

[![Target MCU](https://img.shields.io/badge/MCU-nRF52840-blue)](#design-targets)
[![Wireless](https://img.shields.io/badge/radio-Bluetooth%20LE-blueviolet)](#design-targets)
[![License](https://img.shields.io/badge/license-pending-lightgrey)](#license)

**Open by design. Small by intent. Made for curious pets and curious makers.**

</div>

PawHaystack is a pet-tracker project focused on a compact Nordic nRF52840 device, coin-cell-class power, and open hardware and firmware. Its goal is to explore BLE-based, crowdsourced finding networks in a form factor made for a collar—with a design that makers can inspect, build on, and improve.

Inspired by [OpenHaystack](https://github.com/seemoo-lab/openhaystack) and the open nRF52840 community, PawHaystack puts power consumption, privacy, repairability, and honest measurements at the center of the design.

## What we're building toward

- A compact BLE tracker based on the **Nordic nRF52840**.
- A low-power advertising strategy for a **CR2032-class battery**.
- A small PCB with a carefully designed RF path and antenna.
- **SWD pogo pads** for straightforward programming and debugging.
- Open firmware, hardware files, measurements, and build documentation.
- Research into compatibility with crowdsourced finding networks, including Apple Find My and Google Find Hub where technically and legally supported.

## Design targets

| Area | Direction |
| --- | --- |
| Microcontroller | Nordic nRF52840 |
| Radio | Bluetooth Low Energy beacon |
| Power | Coin-cell-sized energy budget; measure real-world runtime |
| Programming | SWD through compact pogo pads |
| Form factor | Lightweight, compact, and suitable for a secure pet collar enclosure |
| Priorities | Low power, privacy, open design, reproducible measurements |

These are design targets, not measured specifications. Battery life, range, size, and network support will depend on the final hardware, firmware, and tests.

## How crowdsourced finding works

```text
PawHaystack BLE beacon
        ↓
A nearby participating phone receives an advertisement
        ↓
The network may relay an encrypted location report
        ↓
The owner retrieves the report through the network
```

The tracker is intended to be a **BLE beacon**, not a GPS or cellular device. Location updates depend on compatible participating phones being nearby and may be delayed or unavailable. Network integration is subject to each provider's technical requirements and policies; compatibility is not guaranteed.

## Privacy and safety

Privacy-aware key handling and rotating identifiers are core design goals. The implementation must follow the requirements of whichever finding network is pursued; no network-specific behavior should be treated as supported until tested.

Crowdsourced BLE finding is not real-time GPS and must not be the only way you keep a pet safe or find them. Any enclosure must securely contain the battery and electronics and prevent chewing, opening, or swallowing. Coin cells are hazardous if swallowed.

## Join the project

Have ideas for the RF design, firmware, power measurements, privacy model, or pet-safe enclosure? Open an issue to share them. Tested measurements and constructive discussion will help shape a useful, reproducible design.

## License

The project is intended to be open source. The license is **pending** and will be selected before publishing hardware or firmware files for reuse.
