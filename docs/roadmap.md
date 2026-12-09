# 🗺️ Roadmap

[⬅️ Back to main README](../README.md)

This document lists the project phases and possible future work.

---

## 📑 Table of Contents

- [Phases](#-phases)
- [Future Work](#-future-work)
- [Possible Service Directions](#-possible-service-directions)

---

## 🪜 Phases

| Phase | Goal | Deliverables | Status |
|---|---|---|---|
| 0 | Scaffold | Repository, docs, firmware and test skeleton | ✅ Done |
| 1 | Sensing bring-up | I2C, INA226 driver, voltage, current, power on serial and OLED | ⬜ Not started |
| 2 | Energy and alerts | Energy and charge integration, alert state machine, hardware ALERT path, persistence | ⬜ Not started |
| 3 | Connectivity and dashboard | Wi-Fi, MQTT telemetry, status, alerts, commands, dashboard | ⬜ Not started |
| 4 | Calibration and validation | Run the test plan against a reference, document measured errors and limits | ⬜ Not started |
| 5 | Extensions | See below | ⬜ Not started |

---

## 🔭 Future Work

| Item | Notes |
|---|---|
| INA219 backend | Behind the same HAL interface |
| SNTP | Wall-clock timestamps in payloads |
| TLS for MQTT | Encrypted transport and certificates |
| Separate charge and discharge counters | Useful for batteries |
| Undervoltage and overpower alerts | Battery use cases |
| Per-device calibration | Gain and offset correction stored in non-volatile memory |
| External shunt support | Higher current ranges |
| Multi-channel monitoring | More than one sensor |
| Local logging | SD card or flash |
| OLED power saving | Dim or turn off after a timeout |
| OTA firmware update | Needs its own security review |

---

## 💼 Possible Service Directions

| Direction | Builds on |
|---|---|
| Solar system monitoring | Node, MQTT telemetry, dashboard |
| Battery system monitoring | Node, alerts, charge and discharge counters |
| Embedded device power profiling | Fast sampling, energy per operation |
| Test laboratory logging | Reference calibration, logging, reports |
| EV component test benches | Higher current ranges, multi-channel |
