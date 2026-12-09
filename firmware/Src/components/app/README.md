# 🧮 APP

[⬅️ Back to main README](../../../../README.md)

Application layer: the logic of the DC Energy Monitor. It is portable and testable on a PC.

---

## 🧩 Components

| Component | Purpose |
|---|---|
| `app_measure` | Sample handling, validity, power calculation |
| `app_energy` | Energy and charge integration, reset |
| `app_alarm` | Overvoltage and overcurrent evaluation, hysteresis, debounce, latch, acknowledgment |
| `app_ui` | Content of the display pages |
| `app_mqtt_api` | Telemetry, status, alert, and config messages. Command parsing and validation. |

---

## 📐 Rules

| Rule | Description |
|---|---|
| No ESP-IDF includes | This includes FreeRTOS |
| No OS primitives | Tasks and queues belong to `main` |
| Hardware access | Only through HAL and SRV interfaces |
| Settings | Received as init parameters from `main` |
| Formulas | Documented in [Measurement and Energy](../../../../docs/measurement-and-energy.md) |
| Testing | Covered by PC unit tests in [Test/unit](../../../Test/unit/README.md) |
