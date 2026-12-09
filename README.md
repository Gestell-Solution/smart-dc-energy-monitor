<div align="center">

# ⚡ Smart DC Energy Monitor

**ESP32 DC monitoring node: measure voltage, current, power and energy, raise overvoltage / overcurrent alerts, and publish everything over MQTT.**

![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.x-E7352C?logo=espressif&logoColor=white)
![Target](https://img.shields.io/badge/Target-ESP32-blue)
![Sensor](https://img.shields.io/badge/Sensor-INA226-green)
![Protocol](https://img.shields.io/badge/Protocol-MQTT-purple)
![Status](https://img.shields.io/badge/Status-Scaffold-orange)
![License](https://img.shields.io/badge/License-Proprietary-lightgrey)

**Gestell — Professional Embedded Solutions**

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Scope](#-scope)
- [Measurement Principle](#-measurement-principle)
- [Architecture](#-architecture)
- [Hardware](#-hardware)
- [MQTT Dashboard](#-mqtt-dashboard)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Testing](#-testing)
- [Roadmap](#-roadmap)
- [Target Customers](#-target-customers)
- [Safety Notice](#-safety-notice)
- [Documentation](#-documentation)
- [Team](#-team)
- [License](#-license)

---

## 🎯 Overview

The **Smart DC Energy Monitor** is an ESP32-based DC monitoring node. It measures the voltage and current of a DC source or load using an INA226 (or INA219) power monitor, calculates power, accumulates energy, watches for overvoltage and overcurrent conditions, shows the values on an OLED display, and publishes telemetry and alerts to an MQTT broker.

It is designed as a **DC monitoring node that complements Gestell's Smart Energy Management project**, for battery systems, solar systems, and DC power supplies.

> 💡 **Note:** The first demo is low-voltage DC only, using a bench supply and a resistive load. No AC mains wiring is involved.

---

## ✨ Features

| Feature | Description | Status |
|---|---|---|
| Voltage measurement | Bus voltage from the power monitor | 📋 Planned |
| Current measurement | Signed current through a shunt resistor | 📋 Planned |
| Power calculation | Power from voltage and current | 📋 Planned |
| Energy consumption | Energy (Wh) and charge (Ah) accumulation over time | 📋 Planned |
| Overcurrent alert | Threshold with hysteresis and debounce | 📋 Planned |
| Overvoltage alert | Threshold with hysteresis and debounce | 📋 Planned |
| OLED display | Live values, energy, alert and connection status | 📋 Planned |
| MQTT telemetry | Periodic measurements, status, and alert events | 📋 Planned |
| Remote commands | Reset energy, acknowledge alert, update thresholds | 📋 Planned |
| Energy persistence | Energy counters survive a reboot | 📋 Planned |

> ⚠️ **Status:** This repository currently contains the project scaffold only. No feature above is implemented or tested yet.

---

## 🚫 Scope

This project is a **monitoring core**, not a complete energy product.

| In scope | Out of scope (for now) |
|---|---|
| Low-voltage DC monitoring | AC mains measurement or wiring |
| INA226 (primary), INA219 (later, same HAL interface) | Billing-grade or certified metering |
| Monitoring and alerting | Protection: the node does not disconnect any load |
| Voltage, current, power, energy, charge | Battery state-of-charge or health estimation |
| One measurement channel | Multi-channel monitoring |
| Bench demo with a resistive load | Production installation in a vehicle, battery bank, or solar plant |

> ⚠️ This device **reports** alerts. It is not a safety or protection device.

---

## 📐 Measurement Principle

The power monitor measures the voltage drop across a shunt resistor and the bus voltage:

$$I = \frac{V_{shunt}}{R_{shunt}}$$

$$P = V \times I$$

$$E = \int P(t)\,dt \;\approx\; \sum_k P_k \cdot \Delta t_k$$

| Symbol | Meaning | Unit |
|---|---|---|
| V | Bus voltage | V |
| I | Current (signed) | A |
| P | Power | W |
| E | Energy | Wh (accumulated as watt-seconds internally) |
| Δt | Time between samples, taken from measured timestamps | s |

Details: [Measurement and Energy](docs/measurement-and-energy.md)

---

## 🏗️ Architecture

```
  DC Supply ──► [ Shunt + INA226 ] ──► Load
                    │ I2C      │ ALERT
                    ▼          ▼
  ┌──────────────────────────────────────────────────────┐
  │ ESP32                                                │
  │                                                      │
  │  main   composition root: tasks, queues, wiring      │
  │    │                                                 │
  │    ▼                                                 │
  │  APP    measure · energy · alarm · ui · mqtt_api     │
  │    │                                                 │
  │    ▼                                                 │
  │  SRV    connectivity · persist                       │
  │    │                                                 │
  │    ▼                                                 │
  │  HAL    power_sensor · display · alert_io ·          │
  │         storage · net · clock                        │
  │    │                                                 │
  │    ▼                                                 │
  │  MCAL   i2c · gpio · timer · nvs · wifi · mqtt       │
  │    │                                                 │
  │    ▼                                                 │
  │  ESP-IDF                                             │
  └─────────┬──────────────────────────┬─────────────────┘
            │ I2C                      │ Wi-Fi
            ▼                          ▼
          OLED                   MQTT Broker ──► Dashboard
```

**Layer rules**

| Rule | Description |
|---|---|
| Direction | `main → APP → SRV → HAL → MCAL → ESP-IDF` |
| Enforcement | Each layer is an ESP-IDF component with `REQUIRES`, so the build blocks violations |
| ESP-IDF isolation | Only MCAL (and `main` for OS primitives) includes ESP-IDF headers |
| Upward notification | Lower layers report upward through callbacks or queues |
| Pins | Defined only in the `config` component |
| Secrets | Wi-Fi and MQTT credentials live in `secrets.h`, which Git ignores |

> 💡 The Service (SRV) layer is included in this project because Wi-Fi, MQTT, and persistence are stateful services. See [Design Decisions](docs/design-decisions.md).

Details: [Architecture](docs/architecture.md)

---

## 🧰 Hardware

| Component | Usage |
|---|---|
| ESP32 | Main controller, Wi-Fi, MQTT |
| INA226 (or INA219) | Voltage, current, and power monitor over I2C |
| OLED display (I2C) | Local readout |
| DC supply | Source for the bench demo |
| Resistive load (or suitable DC load) | Known, safe load |

> ⚠️ The measurable current depends on the shunt resistor value on your module. Many common INA226 breakout boards have a 0.1 Ω shunt, which limits current to below about 1 A. Check your module.

Details: [Hardware README](hardware/README.md) · [BOM](hardware/bom.md) · [Wiring](hardware/wiring.md)

---

## 📡 MQTT Dashboard

The node publishes telemetry, status, and alert events, and accepts a small set of commands.

| Topic (under `gestell/dcmonitor/<device_id>/`) | Direction | Purpose |
|---|---|---|
| `telemetry` | Device → broker | Voltage, current, power, energy, charge |
| `status` | Device → broker | Online / offline, firmware version, link info |
| `alerts` | Device → broker | Alert events |
| `config` | Device → broker | Active configuration |
| `cmd` | Broker → device | Commands |
| `cmd/result` | Device → broker | Command results |

> 💡 All numbers shown in any dashboard demo are **demo data** unless they come from a real measurement, and must be labeled that way.

Details: [MQTT Topics](docs/mqtt-topics.md) · [Dashboard README](dashboard/README.md)

---

## 📁 Project Structure

```
esp32-smart-dc-energy-monitor/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore  .gitattributes  .editorconfig
├── .github/                 Issue and PR templates
├── firmware/                ESP-IDF project
│   ├── Src/
│   │   ├── main/            Composition root
│   │   └── components/
│   │       ├── config/      Pins and tunables
│   │       ├── mcal/        i2c · gpio · timer · nvs · wifi · mqtt
│   │       ├── hal/         power_sensor · display · alert_io · storage · net · clock
│   │       ├── srv/         connectivity · persist
│   │       └── app/         measure · energy · alarm · ui · mqtt_api
│   └── Test/
│       ├── unit/            PC tests (Unity)
│       ├── mocks/           HAL / SRV mocks
│       ├── on_target/       Tests running on the ESP32
│       └── bench/           Bench procedures with a reference meter
├── dashboard/               MQTT dashboard
├── hardware/                BOM and wiring
└── docs/                    Architecture, measurement, alerts, MQTT, testing, safety, roadmap
```

---

## 🚀 Getting Started

1. Install ESP-IDF v5.x and set up the toolchain.
2. Assemble the low-voltage bench: ESP32, INA226, OLED, current-limited DC supply, resistive load. See [Wiring](hardware/wiring.md) and [Electrical Safety](docs/electrical-safety.md).
3. Create your local `secrets.h` from the provided example (Wi-Fi and MQTT credentials). Git ignores it.
4. Adjust pins, shunt value, and thresholds in the `config` component if needed.
5. Build and flash the `firmware/` project with the standard ESP-IDF workflow.
6. Start an MQTT broker and open the dashboard.

Full instructions: [User Guide](docs/user-guide.md)

> ⚠️ The firmware and dashboard are not implemented yet. Steps 5 and 6 become available after Phases 1 to 3 of the [Roadmap](docs/roadmap.md).

---

## 🧪 Testing

Testing runs on three levels: unit tests on the PC, on-target tests on the ESP32, and bench tests against a reference meter with a known load.

> ⚠️ No accuracy, resolution, or response-time figures will be published until they are measured and compared against a reference.

Details: [Testing Plan](docs/testing-plan.md) · [Firmware Test README](firmware/Test/README.md)

---

## 🗺️ Roadmap

| Phase | Goal | Status |
|---|---|---|
| 0 | Project scaffold and documentation | ✅ Done |
| 1 | Sensing bring-up: INA226 and OLED | ⬜ Not started |
| 2 | Energy, alerts, persistence | ⬜ Not started |
| 3 | Wi-Fi, MQTT, dashboard | ⬜ Not started |
| 4 | Calibration and validation | ⬜ Not started |
| 5 | Extensions (INA219, SNTP, TLS, charge/discharge split) | ⬜ Not started |

Details: [Roadmap](docs/roadmap.md)

---

## 💼 Target Customers

| Customer | Possible use |
|---|---|
| Solar system companies | Monitor DC power and energy on the panel or battery side |
| Battery management companies | Add a measurement and alerting node next to a battery system |
| Embedded device manufacturers | Measure the DC consumption of their products |
| Test laboratories | Log power and energy during tests |
| EV component companies | Monitor DC supplies and loads on test benches |

> 💡 These are possible directions. This repository is a foundation, not a finished product for any of them.

---

## ⚠️ Safety Notice

Start with **low-voltage DC only**. Do not connect to exposed AC wiring for a demo. Read [Electrical Safety](docs/electrical-safety.md) before any wiring.

---

## 📚 Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | Layers, components, data flow |
| [Design Decisions](docs/design-decisions.md) | Decisions, rationale, open questions |
| [Measurement and Energy](docs/measurement-and-energy.md) | Shunt sensing, calibration, power and energy |
| [Alerts](docs/alerts.md) | Thresholds, hysteresis, latching, hardware alert |
| [MQTT Topics](docs/mqtt-topics.md) | Topics, payloads, QoS |
| [Testing Plan](docs/testing-plan.md) | Test levels, bench setup, test cases |
| [Electrical Safety](docs/electrical-safety.md) | Limits and safe practice |
| [User Guide](docs/user-guide.md) | Setup and operation |
| [Roadmap](docs/roadmap.md) | Phases and future work |

---

## 👥 Team

**Gestell — Professional Embedded Solutions**

| Name | Role |
|---|---|
| Hesham | Embedded Systems Engineer |

---

## 📄 License

Proprietary. Copyright © 2026 Gestell. All rights reserved. See [LICENSE](LICENSE).
