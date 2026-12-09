# 📡 MQTT Topics

[⬅️ Back to main README](../README.md)

This document defines the MQTT topics and payloads of the DC Energy Monitor.

> 💡 Whether these names and payloads align with the existing Smart Energy Management platform is an open question. See [Design Decisions](design-decisions.md).

---

## 📑 Table of Contents

- [Conventions](#-conventions)
- [Topics](#-topics)
- [Telemetry Payload](#-telemetry-payload)
- [Status Payload](#-status-payload)
- [Alert Payload](#-alert-payload)
- [Config Payload](#-config-payload)
- [Commands](#-commands)
- [Security](#-security)

---

## 📏 Conventions

| Item | Rule |
|---|---|
| Base topic | `gestell/dcmonitor/<device_id>/` |
| device_id | Derived from the device MAC address |
| Payload | JSON, UTF-8 |
| Units | SI: V, A, W, Wh, Ah, seconds |
| Precision | Decimal places do not imply accuracy |
| Timestamps | Device uptime. Wall-clock time is stamped by the dashboard on receipt until SNTP is added. |

---

## 🗂️ Topics

| Suffix | Direction | QoS | Retained | Rate |
|---|---|---|---|---|
| `telemetry` | Device → broker | 0 | No | Configurable publish period |
| `status` | Device → broker | 1 | Yes | On connect, on change |
| `alerts` | Device → broker | 1 | No | On alert state change |
| `config` | Device → broker | 1 | Yes | On connect, on change |
| `cmd` | Broker → device | 1 | No | On demand |
| `cmd/result` | Device → broker | 1 | No | After each command |

The last will of the device sets `status` to offline.

---

## 📊 Telemetry Payload

| Field | Type | Description |
|---|---|---|
| seq | integer | Message counter |
| uptime_s | integer | Seconds since boot |
| voltage_v | number | Bus voltage |
| current_a | number | Signed current |
| power_w | number | Power |
| energy_wh | number | Accumulated energy |
| charge_ah | number | Accumulated charge |
| valid | boolean | False if the sensor reading is not valid |
| alerts | object | Active alert flags: overvoltage, overcurrent |

> 💡 Illustrative message with **demo values**, not measurements:

```
{"seq":42,"uptime_s":3600,"voltage_v":5.00,"current_a":0.50,"power_w":2.50,
 "energy_wh":2.50,"charge_ah":0.50,"valid":true,
 "alerts":{"overvoltage":false,"overcurrent":false}}
```

---

## 🟢 Status Payload

| Field | Description |
|---|---|
| state | `online` or `offline` |
| firmware | Firmware version |
| sensor | Sensor type and health |
| rssi_dbm | Wi-Fi signal strength |
| storage_ok | Persistence health |

---

## 🔴 Alert Payload

| Field | Description |
|---|---|
| alert | `overvoltage` or `overcurrent` |
| state | `triggered`, `acknowledged`, or `cleared` |
| value | Value at the event |
| threshold | Threshold in effect |
| uptime_s | Seconds since boot |

---

## ⚙️ Config Payload

| Field | Description |
|---|---|
| sample_period_ms | Sampling period |
| publish_period_s | Telemetry period |
| overvoltage | Threshold, hysteresis, debounce, latch, enabled |
| overcurrent | Threshold, hysteresis, debounce, latch, enabled |
| shunt_ohm | Configured shunt value |

---

## 🎮 Commands

Sent to `cmd`, answered on `cmd/result`.

| Command | Parameters | Effect |
|---|---|---|
| `reset_energy` | none | Zero energy and charge counters |
| `ack_alert` | alert name | Acknowledge a latched alert |
| `set_thresholds` | alert name, threshold, hysteresis, debounce, latch, enabled | Update alert settings after validation |
| `set_periods` | sample and publish periods | Update periods within allowed ranges |

| Rule | Description |
|---|---|
| Result | Every command gets a result: accepted or rejected, with a reason |
| Validation | Out-of-range values are rejected and state is unchanged |
| Correlation | Commands carry an identifier that the result echoes |

---

## 🔒 Security

| Item | Rule |
|---|---|
| Credentials | Stored in `secrets.h`, never committed |
| Bench | Local broker with authentication |
| Commands | Only accepted from authenticated clients with write permission on `cmd` |
| TLS | Planned. See the [Roadmap](roadmap.md). |

> ⚠️ Do not expose a broker with command topics to an open network without authentication and TLS.
