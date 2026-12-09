# 🧰 HAL

[⬅️ Back to main README](../../../../README.md)

Hardware Abstraction Layer: device-level interfaces used by SRV, APP, and `main`.

---

## 🧩 Components

| Component | Purpose |
|---|---|
| `hal_power_sensor` | INA226 driver (INA219 later): init, calibration from `config`, read voltage and current in physical units, alert limit setup |
| `hal_display` | OLED driver: text and simple graphics |
| `hal_alert_io` | ALERT pin event and alert indicator output |
| `hal_storage` | Key-value storage interface |
| `hal_net` | Wi-Fi and MQTT transport interface |
| `hal_clock` | Uptime and time base |

---

## 📐 Rules

| Rule | Description |
|---|---|
| Depends on MCAL only | Never on SRV, APP, or `main` |
| Public headers | Free of ESP-IDF includes |
| Types | Sensor sample and device status types are defined here |
| Notifications | Callbacks or queues, never direct calls upward |
| Sensor swap | INA219 support must not change the interface used by APP |

> 💡 Mocks of these interfaces live in [Test/mocks](../../../Test/mocks/README.md).
