# 🔩 MCAL

[⬅️ Back to main README](../../../../README.md)

Microcontroller Abstraction Layer: thin wrappers over ESP-IDF drivers and stacks.

---

## 🧩 Components

| Component | Wraps | Purpose |
|---|---|---|
| `mcal_i2c` | I2C master driver | Register read and write for the sensor and display |
| `mcal_gpio` | GPIO driver | Inputs with interrupts (ALERT, button), outputs (indicator, LED) |
| `mcal_timer` | High-resolution timer | Microsecond monotonic time |
| `mcal_nvs` | NVS | Persistent key-value storage |
| `mcal_wifi` | Wi-Fi station and network interface | Connect, disconnect, link events |
| `mcal_mqtt` | MQTT client | Connect, publish, subscribe, events |

---

## 📐 Rules

| Rule | Description |
|---|---|
| ESP-IDF access | Only MCAL includes ESP-IDF headers, and only in source files |
| Public headers | Free of ESP-IDF includes |
| No logic | No application decisions. Configure, transfer, report. |
| Upward reporting | Through callbacks or queues, never by calling higher layers |
