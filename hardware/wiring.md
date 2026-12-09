# 🔌 Wiring

[⬅️ Back to main README](../README.md)

This document defines the bench wiring. Pin numbers are **proposed defaults** and are changed only in the `config` component.

> ⚠️ Read [Electrical Safety](../docs/electrical-safety.md) first. Power down before changing wiring.

---

## 📑 Table of Contents

- [Connection Diagram](#-connection-diagram)
- [ESP32 Pins](#-esp32-pins)
- [INA226 Module](#-ina226-module)
- [Power Path](#-power-path)
- [I2C Notes](#-i2c-notes)
- [Checklist](#-checklist)

---

## 🗺️ Connection Diagram

```
  Power path (high-side sensing)

  DC Supply (+) ──► Fuse ──► IN+ ─[ shunt ]─ IN− ──► Load ──► DC Supply (−)
                              └────── INA226 ──────┘

  Logic side (3.3 V)

  INA226 ── SDA / SCL ──┬──► ESP32
  OLED   ── SDA / SCL ──┘
  INA226 ── ALERT ─────────► ESP32 GPIO (pull-up)
  INA226 ── VS ◄─────────── ESP32 3.3 V

  Ground: supply (−) = INA226 GND = ESP32 GND = OLED GND
```

> 💡 High-side sensing: the shunt is in the positive line. Check how your module connects its VBUS pin, since it decides which side the bus voltage is measured on.

---

## 📍 ESP32 Pins

| Function | Proposed GPIO | Notes |
|---|---|---|
| I2C SDA | GPIO 21 | Shared by INA226 and OLED |
| I2C SCL | GPIO 22 | Shared by INA226 and OLED |
| INA226 ALERT | GPIO 27 | Open-drain output, needs a pull-up |
| Alert indicator (optional) | GPIO 26 | LED or buzzer through a resistor or driver |
| Button (optional) | GPIO 14 | Page change and alert acknowledgment |
| Status LED | GPIO 2 | Onboard LED on many boards. Varies by board. |

> 💡 Proposed pins avoid the ESP32 strapping pins where possible. Confirm them on your board at bring-up.

---

## 🔩 INA226 Module

| Module pin | Connection |
|---|---|
| VS (or VCC) | ESP32 3.3 V |
| GND | Common ground |
| SDA | ESP32 SDA |
| SCL | ESP32 SCL |
| ALERT | ESP32 ALERT input, with pull-up |
| A0, A1 | Address selection. Default address 0x40 per datasheet. |
| IN+ | Supply side of the shunt |
| IN− | Load side of the shunt |

---

## ⚡ Power Path

| Item | Requirement |
|---|---|
| Fuse | Inline, sized for the circuit |
| Wire | Rated for the current |
| Shunt | Rated for the current and its dissipation |
| Load | Resistive, power rating well above dissipation |
| Voltage | Low-voltage DC only. Proposed ceiling 12 V for the first demo. |

---

## 🧵 I2C Notes

| Topic | Note |
|---|---|
| Pull-ups | Breakout modules often include them. Avoid stacking too many in parallel. |
| Addresses | INA226 default 0x40. Many OLED modules use 0x3C. They do not conflict. |
| Wiring | Keep I2C wires short |
| Level | Everything on the I2C bus runs at 3.3 V |

---

## ✅ Checklist

| # | Check | Done |
|---|---|---|
| 1 | Supply current limit set before connecting | ⬜ |
| 2 | Fuse installed | ⬜ |
| 3 | Shunt value of the module confirmed and set in `config` | ⬜ |
| 4 | IN+ on the supply side and IN− on the load side | ⬜ |
| 5 | Common ground between supply, INA226, ESP32, OLED | ⬜ |
| 6 | Sensor powered from 3.3 V | ⬜ |
| 7 | Voltage and current within the documented limits | ⬜ |
| 8 | No AC mains anywhere in the setup | ⬜ |
