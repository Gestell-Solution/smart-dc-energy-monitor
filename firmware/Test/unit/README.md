# 🧱 Unit Tests

[⬅️ Back to main README](../../../README.md)

PC-based tests for the APP and SRV layers, using the Unity framework.

---

## 🎯 Scope

| Component | Examples |
|---|---|
| `app_measure` | Conversion, power calculation, validity |
| `app_energy` | Integration, gaps, reset, long-run accumulator behavior |
| `app_alarm` | Hysteresis, debounce, latch, acknowledgment, settings validation |
| `app_mqtt_api` | Payloads match [MQTT Topics](../../../docs/mqtt-topics.md), command parsing |
| `app_ui` | Page content |
| `srv_connectivity` | Backoff and session state |
| `srv_persist` | Save policy and restore |

---

## 📐 Rules

| Rule | Description |
|---|---|
| No hardware | Tests build and run on the PC |
| No ESP-IDF | APP and SRV compile without ESP-IDF headers. That is the point of the layering rules. |
| Mocks | Dependencies come from [mocks](../mocks/README.md) |

> 💡 Build output goes to ignored folders. See `.gitignore`.
