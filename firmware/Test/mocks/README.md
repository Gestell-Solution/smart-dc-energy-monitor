# 🎭 Mocks

[⬅️ Back to main README](../../../README.md)

Test doubles for the HAL and SRV interfaces.

---

## 🎯 Purpose

Mocks let APP and SRV logic be tested on a PC without the ESP32.

---

## 🧩 Planned Mocks

| Mock | Replaces | Use |
|---|---|---|
| Power sensor mock | `hal_power_sensor` | Feed scripted voltage and current sequences |
| Clock mock | `hal_clock` | Control time and gaps |
| Net mock | `hal_net` | Simulate connect, disconnect, and messages |
| Storage mock | `hal_storage` | Simulate saved data and failures |
| Display mock | `hal_display` | Capture drawn content |
| Connectivity mock | `srv_connectivity` | Capture published messages, inject commands |

---

## 📐 Rules

| Rule | Description |
|---|---|
| Same interface | Mocks use the real public headers of the layer they replace |
| No logic | Mocks only record calls and return scripted values |
