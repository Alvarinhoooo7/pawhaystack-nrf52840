<div align="center">

# PawHaystack

### An open pet-tracker concept built around Nordic nRF52840 and Bluetooth LE

[![Project status](https://img.shields.io/badge/status-concept-orange)](#project-status)
[![Target MCU](https://img.shields.io/badge/target-nRF52840-blue)](#goals)
[![License](https://img.shields.io/badge/license-not%20selected-lightgrey)](#license)

**Small. Low-power. Hackable. Designed with pets in mind.**

</div>

> PawHaystack is an early-stage hardware and firmware project exploring a tiny, battery-powered BLE tracker for pets. The goal is to build in the open, document the trade-offs, and learn from the community.

## The idea

A compact custom tracker based on the **Nordic nRF52840**, with a coin-cell-sized power budget and a simple programming interface. We are exploring whether open firmware and carefully designed BLE advertisements can work with crowdsourced finding networks.

The project is inspired by [OpenHaystack](https://github.com/seemoo-lab/openhaystack) and community nRF52840 beacon work. Network compatibility is a research question—not a feature we claim is working today.

## Goals

- Design a compact nRF52840-based board and pet-safe enclosure.
- Explore BLE advertising, privacy-preserving key handling, and low-power duty cycling.
- Investigate coin-cell power, RF layout, antenna performance, and measurable battery life.
- Keep programming and debugging simple with exposed SWD pogo pads.
- Publish the design process, firmware, measurements, and lessons learned.

## How the concept could work

```text
PawHaystack BLE beacon
        ↓
Nearby participating phones receive an advertisement
        ↓
The finding network may relay an encrypted location report
        ↓
The owner retrieves the report through that network
```

The tag itself is envisioned as a **Bluetooth beacon**, not a GPS or cellular device. What networks can be used, and under what requirements, still needs investigation.

## Project status

**Concept stage — no production-ready hardware or firmware yet.**

- [ ] Review existing OpenHaystack and nRF52840 implementations.
- [ ] Choose the initial firmware stack and define the privacy model.
- [ ] Prototype BLE advertising and measure real current consumption.
- [ ] Test coin-cell behavior, RF range, and antenna layouts.
- [ ] Design a compact PCB with SWD programming pads.
- [ ] Build and test a secure enclosure before any pet use.

Apple Find My and Google Find Hub compatibility are **not guaranteed**. Their protocols, requirements, and access methods may change; any implementation must be evaluated against the applicable technical and privacy requirements.

## Safety and limitations

Crowdsourced BLE finding is not GPS tracking and may not provide frequent or real-time updates. This project is experimental and must not be relied on to keep a pet safe or locate a lost animal. Coin cells are dangerous if swallowed; any future enclosure must secure the battery and prevent pets from chewing or opening the device.

## Help shape it

Ideas, technical discussion, and constructive feedback are welcome. Open an issue to discuss hardware, firmware, power measurements, privacy, or network compatibility. Please distinguish tested results from hypotheses so the project stays honest and useful.

## License

The project is intended to be open source, but **a license has not been selected yet**. A license will be added before source code or hardware design files are published for reuse.

---

## En español

**PawHaystack** es un concepto de tracker BLE para mascotas basado en el nRF52840. La idea es investigar una placa pequeña y de bajo consumo, alimentada por una pila tipo moneda, con pads pogo para programar por SWD.

El proyecto está en fase de concepto: todavía no hay firmware, placa ni compatibilidad confirmada con Apple Find My o Google Find Hub. El rastreo crowdsourced por Bluetooth no es GPS ni garantiza actualizaciones en tiempo real. La seguridad de la mascota y de la pila es prioritaria.

¡Se agradecen ideas y comentarios en los issues! La licencia sigue pendiente y se elegirá antes de publicar archivos reutilizables.
