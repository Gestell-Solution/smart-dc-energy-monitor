# 📖 User Guide

[⬅️ Back to main README](../README.md)

This guide explains how to set up and operate the DC Energy Monitor.

> ⚠️ The firmware and dashboard are not implemented yet. This guide describes the intended workflow and will be finalized with Phases 1 to 3.

---

## 📑 Table of Contents

- [Prerequisites](#-prerequisites)
- [Hardware Setup](#-hardware-setup)
- [Secrets and Configuration](#-secrets-and-configuration)
- [Broker](#-broker)
- [Build and Flash](#-build-and-flash)
- [Operation](#-operation)
- [Troubleshooting](#-troubleshooting)

---

## ✅ Prerequisites

| Item | Notes |
|---|---|
| ESP-IDF v5.x | Installed and exported in your shell |
| ESP32 board | See [BOM](../hardware/bom.md) |
| INA226 module and OLED | I2C |
| Current-limited DC supply and resistive load | Low voltage only |
| MQTT broker | Local, with authentication |

---

## 🔌 Hardware Setup

1. Follow [Wiring](../hardware/wiring.md).
2. Set the supply current limit before connecting the load.
3. Confirm the shunt value of your module and set it in `config`.
4. Connect the ESP32 to the laptop by USB.

> ⚠️ Read [Electrical Safety](electrical-safety.md) first.

---

## 🔐 Secrets and Configuration

| Item | Where |
|---|---|
| Wi-Fi and MQTT credentials | A local `secrets.h`, created from `secrets.example.h`. Git ignores it. |
| Pins, I2C addresses, shunt value | `config` component |
| Thresholds and periods | Defaults in `config`, changeable by MQTT commands |

---

## 🖧 Broker

Run a local MQTT broker with authentication, create a user for the node and one for the dashboard, and give each only the topic permissions it needs. See [MQTT Topics](mqtt-topics.md).

---

## 🛠️ Build and Flash

Use the standard ESP-IDF workflow on the `firmware/` project: set the target to ESP32, build, flash, and open the monitor.

---

## 🎛️ Operation

| Item | Where to read about it |
|---|---|
| Display pages | [Architecture](architecture.md) |
| Alerts | [Alerts](alerts.md) |
| Messages and commands | [MQTT Topics](mqtt-topics.md) |
| Measurement details | [Measurement and Energy](measurement-and-energy.md) |

---

## 🩺 Troubleshooting

| Symptom | Possible cause | Check |
|---|---|---|
| Sensor not found | Wiring or address | SDA, SCL, power, address pins |
| Current reads zero or saturates | Shunt value or range mismatch | Shunt value in `config` matches the module |
| Wrong sign | Current direction | Swap the sense connections or read the sign convention |
| Display blank | Address or wiring | OLED address, power |
| No MQTT messages | Credentials, network, broker | `secrets.h`, broker log, topic permissions |
| Alert never triggers | Disabled or thresholds out of range | `config` topic and thresholds |
| Energy reset after reboot | Persistence interval | Time since the last save |
