# 🔧 Hardware

[⬅️ Back to main README](../README.md)

This folder describes the bench hardware for the DC Energy Monitor.

---

## 📑 Contents

| File | Description |
|---|---|
| [bom.md](bom.md) | Bill of materials |
| [wiring.md](wiring.md) | Pin mapping, sensing wiring, checklist |

---

## 🧱 Overview

| Part | Role |
|---|---|
| ESP32 | Controller, Wi-Fi, MQTT |
| INA226 module (or INA219) | Voltage, current, and power monitor with shunt |
| OLED display (I2C) | Local readout |
| DC supply | Source for the bench |
| Resistive load | Known, safe load |

> ⚠️ The measurable current depends on the shunt value of your module. Many common INA226 breakout boards use a 0.1 Ω shunt, which limits current to below about 1 A.

> ⚠️ Read [Electrical Safety](../docs/electrical-safety.md) before wiring.
