# 🧪 Testing Plan

[⬅️ Back to main README](../README.md)

This document defines how the node is verified. All statuses are **Not run** until a test is executed and its result recorded.

---

## 📑 Table of Contents

- [Principles](#-principles)
- [Test Levels](#-test-levels)
- [Bench Setup](#-bench-setup)
- [Test Cases](#-test-cases)
- [Unit Test Targets](#-unit-test-targets)
- [Recording Results](#-recording-results)

---

## 📏 Principles

| Principle | Description |
|---|---|
| Low voltage first | Bench supply with current limit and a resistive load |
| Reference first | Every accuracy claim is backed by a comparison with a reference instrument |
| Targets before runs | Accuracy targets are written down before a test is run |
| Evidence before claims | No accuracy, resolution, or response-time figure is published until measured |
| Demo data labeled | Any dashboard number that is not a real measurement is labeled as demo data |

---

## 🪜 Test Levels

| Level | Where | What |
|---|---|---|
| Unit | PC, Unity, mocks | APP and SRV logic |
| On-target | ESP32 | HAL and MCAL behavior with real peripherals |
| Bench | Full setup with reference meter | End-to-end measurement, alerts, MQTT |

---

## 🔧 Bench Setup

| Item | Description |
|---|---|
| Node | ESP32 + INA226 + OLED |
| Source | Current-limited DC bench supply, low voltage |
| Load | Resistive load with a power rating above the dissipated power, or a suitable DC load |
| Reference | Calibrated multimeter(s) for voltage and current |
| Broker | Local MQTT broker with authentication |
| Dashboard | Subscribed client for message checks |

Illustrative load sizing (a calculation, not a measurement): 5 V across 10 Ω gives 0.5 A and 2.5 W. With a 0.1 Ω shunt that is a 50 mV shunt drop, inside the ±81.92 mV range.

> ⚠️ Follow [Electrical Safety](electrical-safety.md) for every bench run.

---

## ✅ Test Cases

| ID | Area | Procedure (summary) | Pass criteria | Status |
|---|---|---|---|---|
| TC-01 | I2C | Scan the bus | INA226 and OLED addresses found | Not run |
| TC-02 | Sensor identity | Read the sensor's manufacturer and die ID registers | Values match the datasheet | Not run |
| TC-03 | Zero offset | No load, supply connected | Offset recorded. Reported as measured. | Not run |
| TC-04 | Voltage | Compare with the reference at several set points | Error recorded. Meets the target defined before the run. | Not run |
| TC-05 | Current | Compare with the reference at several loads | Error recorded. Meets the target defined before the run. | Not run |
| TC-06 | Power | Compare P with V × I from the reference readings | Difference recorded | Not run |
| TC-07 | Energy | Constant load for a known time | Result compared with reference calculation and reference meter | Not run |
| TC-08 | Energy persistence | Reset the device during accumulation | Counters restored. Loss bounded by the save interval. | Not run |
| TC-09 | Overvoltage alert | Raise the supply past the threshold, then lower it | Triggers after debounce, clears below the hysteresis level | Not run |
| TC-10 | Overcurrent alert | Increase the load past the threshold | Triggers through the hardware pin path and the software path | Not run |
| TC-11 | Latch and acknowledge | Use latched mode, then acknowledge | State machine follows the [Alerts](alerts.md) document | Not run |
| TC-12 | Sensor failure | Disconnect the sensor | Values marked invalid, never shown as zero | Not run |
| TC-13 | MQTT output | Subscribe to all topics | Topics, retain flags, QoS, and payload fields match [MQTT Topics](mqtt-topics.md) | Not run |
| TC-14 | Connectivity loss | Stop the broker and the Wi-Fi network in turn | Local operation continues. Reconnect works. Last will is delivered. | Not run |
| TC-15 | Commands | Send valid and invalid commands | Valid ones applied. Invalid ones rejected with a reason. | Not run |
| TC-16 | Display | Check all pages and the alert banner | Content matches the values and states | Not run |
| TC-17 | Reverse current | Reverse the current direction in a safe setup | Sign follows the documented convention | Not run |
| TC-18 | Soak | Run for an extended, defined duration | No crash, no counter inconsistency, stable memory use | Not run |

---

## 🧱 Unit Test Targets

| Component | Examples |
|---|---|
| `app_measure` | Raw-to-physical conversion, power calculation, validity handling |
| `app_energy` | Integration, gap handling, reset, wide accumulator behavior |
| `app_alarm` | Hysteresis, debounce, latch, acknowledgment, validation of settings |
| `app_mqtt_api` | Payload formats and command parsing |
| `app_ui` | Page content |
| `srv_connectivity` | Backoff and session state logic |
| `srv_persist` | Save policy and restore logic |

---

## 🗂️ Recording Results

For each executed test record: date, firmware commit, ESP-IDF version, board, sensor module, shunt value, supply and load, reference instrument and its calibration status, result, and notes. Store results in this document or a linked report once Phase 4 starts.
