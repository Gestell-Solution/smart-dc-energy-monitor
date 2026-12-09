# 🏗️ Architecture

[⬅️ Back to main README](../README.md)

This document describes the firmware layers, their components, and the data flow.

---

## 📑 Table of Contents

- [Layer Model](#-layer-model)
- [Dependency Rules](#-dependency-rules)
- [Components](#-components)
- [Data Flow](#-data-flow)
- [Tasks and Queues](#-tasks-and-queues)
- [Timing](#-timing)
- [Display](#-display)
- [Failure Handling](#-failure-handling)

---

## 🧱 Layer Model

| Layer | Responsibility | Includes ESP-IDF? |
|---|---|---|
| `main` | Composition root: initialization, tasks, queues, wiring | Yes (OS primitives only) |
| APP | Application logic: measurement processing, energy, alarms, UI content, MQTT API | **No** |
| SRV | Stateful services: connectivity session and persistence policy | **No** |
| HAL | Device abstraction: power sensor, display, alert I/O, storage, network, clock | **No** (uses MCAL) |
| MCAL | Thin wrappers over ESP-IDF drivers and stacks | Yes |
| ESP-IDF | Drivers, Wi-Fi, MQTT client, NVS, FreeRTOS | n/a |

---

## 📐 Dependency Rules

| # | Rule |
|---|---|
| 1 | Direction is `main → APP → SRV → HAL → MCAL → ESP-IDF`. Never upward. |
| 2 | Each layer is an ESP-IDF component with explicit `REQUIRES`, so the build rejects violations. |
| 3 | Only MCAL includes ESP-IDF headers. `main` may also include OS headers to own tasks and queues. |
| 4 | Public headers of HAL, SRV, and APP contain no ESP-IDF includes, so unit tests run on a PC. |
| 5 | Lower layers notify upward only through callbacks or queues. |
| 6 | Pins, I2C addresses, shunt value, and defaults live only in the `config` component. |
| 7 | Settings reach APP and SRV as init parameters from `main`. |
| 8 | Dependencies inside one layer are allowed but must be acyclic. |
| 9 | Credentials live in `secrets.h` (ignored by Git) and are passed in by `main`. |

---

## 🧩 Components

| Layer | Component | Purpose |
|---|---|---|
| config | `config` | Pin map, I2C addresses, shunt value, sampling and publish periods, default thresholds, topic prefix |
| MCAL | `mcal_i2c` | I2C master driver wrapper |
| MCAL | `mcal_gpio` | GPIO input (ALERT, button) and output (indicator, LED) with interrupt support |
| MCAL | `mcal_timer` | Microsecond monotonic time |
| MCAL | `mcal_nvs` | Non-volatile key-value storage |
| MCAL | `mcal_wifi` | Wi-Fi station wrapper |
| MCAL | `mcal_mqtt` | MQTT client wrapper |
| HAL | `hal_power_sensor` | INA226 driver (INA219 later): init, calibration, read voltage and current, alert limit setup |
| HAL | `hal_display` | OLED driver: text and simple graphics |
| HAL | `hal_alert_io` | ALERT pin event and alert indicator output |
| HAL | `hal_storage` | Key-value storage interface |
| HAL | `hal_net` | Wi-Fi and MQTT transport interface |
| HAL | `hal_clock` | Uptime and time base |
| SRV | `srv_connectivity` | Connection session: reconnect with backoff, last will, publish and subscribe API |
| SRV | `srv_persist` | Persistence policy: when and what to save (wear-aware) |
| APP | `app_measure` | Sample type, validation, power calculation |
| APP | `app_energy` | Energy and charge integration |
| APP | `app_alarm` | Threshold evaluation: hysteresis, debounce, latch, acknowledgment |
| APP | `app_ui` | Display pages content |
| APP | `app_mqtt_api` | Builds telemetry, status, alert messages. Parses commands. |

---

## 🔄 Data Flow

```
 INA226 ──I2C──► hal_power_sensor (raw → physical units)
                        │
                        ▼
                  app_measure   validate, compute P = V × I
                        │
          ┌─────────────┼───────────────┐
          ▼             ▼               ▼
     app_energy     app_alarm        app_ui ──► hal_display ──► OLED
   (integrate)   (evaluate limits)
          │             │
          └──────┬──────┘
                 ▼
           app_mqtt_api ──► srv_connectivity ──► hal_net ──► MQTT broker
                 ▲
                 │ commands
           srv_connectivity (subscribe)

 srv_persist ◄── app_energy (periodic snapshot) ──► hal_storage ──► NVS

 INA226 ALERT pin ──► hal_alert_io (interrupt) ──► event queue ──► app_alarm
```

---

## 🧵 Tasks and Queues

| Item | Owner | Description |
|---|---|---|
| Sampling task | `main` | Fixed-period read of the sensor, then APP processing |
| Event queue | `main` | Carries ALERT events, button events, and incoming commands |
| Network task | `main` | Runs connectivity processing without blocking sampling |
| Display refresh | `main` | Updates the OLED at a lower rate than sampling |
| Persistence timer | `main` | Triggers periodic energy snapshots |

> 💡 Sampling must never block on the network or on storage. Slow paths use queues.

---

## ⏱️ Timing

| Item | Note |
|---|---|
| Sample period | Configurable. Proposed default to be confirmed on the bench. |
| Energy integration | Uses the measured time between samples, not the nominal period |
| Gaps | A sample gap larger than a configured limit is flagged and handled as described in [Measurement and Energy](measurement-and-energy.md) |
| Publish period | Independent of the sample period |

---

## 🖥️ Display

| Page | Content |
|---|---|
| 1 | Voltage, current, power |
| 2 | Energy, charge, uptime |
| 3 | Alert state, Wi-Fi and MQTT status |

> 💡 An active alert is shown on every page.

---

## 🛟 Failure Handling

| Failure | Behavior |
|---|---|
| Sensor not found or I2C error | Reported on the display and in `status`. Values are marked invalid, never shown as zero. |
| Wi-Fi or broker lost | Local measurement, display, and alerts continue. Reconnect with backoff. |
| Storage error | Reported in `status`. Measurement continues. |
| Invalid command | Rejected with a result message. State is unchanged. |
