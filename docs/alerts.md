# 🚨 Alerts

[⬅️ Back to main README](../README.md)

This document defines how the node detects and reports overvoltage and overcurrent conditions.

> ⚠️ Alerts are **reports**. The node does not disconnect any load and is not a protection device.

---

## 📑 Table of Contents

- [Alert Types](#-alert-types)
- [Parameters](#-parameters)
- [State Machine](#-state-machine)
- [Hardware ALERT Pin](#-hardware-alert-pin)
- [Outputs](#-outputs)
- [Commands](#-commands)

---

## 🔔 Alert Types

| Alert | Condition |
|---|---|
| Overvoltage | Bus voltage above the voltage threshold |
| Overcurrent | Absolute current above the current threshold |

> 💡 Undervoltage and overpower are possible additions. See the [Roadmap](roadmap.md).

---

## 🎛️ Parameters

| Parameter | Description |
|---|---|
| Threshold | Trigger level |
| Hysteresis | Clear level is lower than the trigger level by this amount, to avoid chatter |
| Debounce | The condition must persist for a number of samples or a time before triggering |
| Latch mode | Latched (stays until acknowledged) or auto-clear |
| Enable | Each alert can be enabled or disabled |

Defaults live in `config`. Runtime changes arrive through MQTT commands and are validated before use.

| Validation rule | Description |
|---|---|
| Range | Thresholds must be inside the measurable range of the sensor and shunt |
| Order | Clear level must be below the trigger level |
| Rejection | Invalid values are rejected with a result message. The active settings are not changed. |

---

## 🔁 State Machine

| State | Meaning |
|---|---|
| NORMAL | Below the threshold |
| PENDING | Above the threshold, debounce running |
| TRIGGERED | Alert active |
| ACKNOWLEDGED | Alert active and acknowledged (latched mode) |
| CLEARED | Condition gone, hysteresis satisfied |

| Transition | Condition |
|---|---|
| NORMAL → PENDING | Value above the threshold |
| PENDING → NORMAL | Value returns below the threshold before debounce ends |
| PENDING → TRIGGERED | Debounce satisfied |
| TRIGGERED → ACKNOWLEDGED | Acknowledged by command or local button (latched mode) |
| TRIGGERED → CLEARED | Value below the clear level (auto-clear mode) |
| ACKNOWLEDGED → CLEARED | Value below the clear level |
| CLEARED → NORMAL | Reported once, then normal |

---

## 📌 Hardware ALERT Pin

The INA226 ALERT pin can signal a limit crossing without waiting for the next software sample.

| Item | Note |
|---|---|
| Function selection | The pin watches one function at a time |
| Use in this project | Overcurrent (through a shunt voltage limit) |
| Overvoltage | Evaluated in software |
| Pin type | Open-drain, so the ESP32 input needs a pull-up |
| Role | Fast path to wake alarm evaluation. Final state is still decided by `app_alarm`. |

> ⚠️ Verify the alert function behavior against the datasheet at Phase 2 bring-up.

---

## 📤 Outputs

| Output | Description |
|---|---|
| OLED | Alert banner on every page |
| MQTT | Event on the `alerts` topic and flags in `telemetry` |
| Indicator output | Optional LED or buzzer driver pin |
| Status LED | Alert pattern |

---

## 🎮 Commands

| Command | Effect |
|---|---|
| Acknowledge | Moves a latched alert to ACKNOWLEDGED |
| Set thresholds | Changes thresholds, hysteresis, debounce, mode, after validation |

Message formats: [MQTT Topics](mqtt-topics.md).
