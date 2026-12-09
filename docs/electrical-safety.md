# ⚠️ Electrical Safety

[⬅️ Back to main README](../README.md)

This document lists electrical safety rules for working with this project.

> ⚠️ Start with **low-voltage DC only**. Do not connect to exposed AC wiring for a demo.

---

## 📑 Table of Contents

- [Current Policy](#-current-policy)
- [Voltage and Current Limits](#-voltage-and-current-limits)
- [Bench Practice](#-bench-practice)
- [Batteries](#-batteries)
- [Solar Panels](#-solar-panels)
- [Grounding and USB](#-grounding-and-usb)
- [Not a Protection Device](#-not-a-protection-device)

---

## 🚦 Current Policy

| Item | Policy |
|---|---|
| AC mains | **Not allowed** in any demo or test of this project |
| First demo | Low-voltage DC, current-limited bench supply, resistive load. Proposed ceiling: 12 V. |
| Batteries | Not in the first demo |
| Solar panels | Not in the first demo |
| Work on installed systems | Out of scope |

---

## 📏 Voltage and Current Limits

| Item | Rule |
|---|---|
| Sensor input | Never exceed the sensor's rated voltage. Check the datasheet of the exact part. |
| Shunt current | Stay inside the shunt's current rating and the sensor's shunt voltage range |
| Margin | Keep a margin below every limit |
| Supply of the node | The ESP32 and the sensor logic use 3.3 V levels |

> 💡 Module limits can be lower than chip limits because of connectors, traces, and shunt rating.

---

## 🛠️ Bench Practice

| Practice | Description |
|---|---|
| Current limit | Set the supply current limit before connecting |
| Fuse | Use an inline fuse sized for the circuit |
| Load rating | Choose a resistor rated well above the dissipated power. Resistors get hot. |
| Polarity | Check polarity before powering |
| Power down | Power down before changing wiring |
| Wire size | Use wire rated for the current |
| Heat | Keep hot components away from the boards and cables |
| Supervision | Do not leave a powered bench unattended |

---

## 🔋 Batteries

Batteries can deliver very high short-circuit currents and may start a fire. Before any battery test:

| # | Requirement |
|---|---|
| 1 | A written procedure and an appropriate fuse or protection device |
| 2 | Knowledge of the chemistry and its limits |
| 3 | A safe place to run the test |
| 4 | Review of this document and the limits above |

---

## ☀️ Solar Panels

| Topic | Note |
|---|---|
| Open-circuit voltage | Can be well above the nominal voltage and can exceed the sensor limit |
| Check first | Compare the panel's open-circuit voltage, with margin for cold conditions, against the sensor limit |
| Live source | A panel in light cannot be switched off. Treat it as energized. |

---

## 🔗 Grounding and USB

| Topic | Note |
|---|---|
| Common ground | The sensor module and the ESP32 share ground with the measured circuit |
| USB | The laptop connection ties the measured circuit's ground to the laptop ground. Mind ground loops and floating supplies. |
| Isolation | Consider isolation for anything beyond a simple bench |

---

## 🛑 Not a Protection Device

The node reports alerts. It does not disconnect a load, limit current, or replace fuses, breakers, or a battery management system.
