# 📦 Src

[⬅️ Back to main README](../../README.md)

Source tree of the firmware.

---

## 🧩 Components and Dependencies

| Component | Layer | REQUIRES (project components) |
|---|---|---|
| `main` | main | all APP, SRV, HAL components, `config` |
| `app_measure` | APP | `hal_power_sensor` (types only) |
| `app_energy` | APP | `app_measure` |
| `app_alarm` | APP | `app_measure` |
| `app_ui` | APP | `app_measure`, `app_energy`, `app_alarm`, `hal_display` |
| `app_mqtt_api` | APP | `app_measure`, `app_energy`, `app_alarm`, `srv_connectivity` |
| `srv_connectivity` | SRV | `hal_net`, `hal_clock` |
| `srv_persist` | SRV | `hal_storage` |
| `hal_power_sensor` | HAL | `mcal_i2c`, `config` |
| `hal_display` | HAL | `mcal_i2c`, `config` |
| `hal_alert_io` | HAL | `mcal_gpio`, `config` |
| `hal_storage` | HAL | `mcal_nvs` |
| `hal_net` | HAL | `mcal_wifi`, `mcal_mqtt`, `config` |
| `hal_clock` | HAL | `mcal_timer` |
| `mcal_i2c` | MCAL | ESP-IDF driver components |
| `mcal_gpio` | MCAL | ESP-IDF driver components |
| `mcal_timer` | MCAL | ESP-IDF timer component |
| `mcal_nvs` | MCAL | ESP-IDF NVS component |
| `mcal_wifi` | MCAL | ESP-IDF Wi-Fi, netif, event components |
| `mcal_mqtt` | MCAL | ESP-IDF MQTT component |
| `config` | config | none |

> 💡 Dependencies inside APP are allowed but must stay acyclic.

---

## 🔗 Navigation

| Folder | README |
|---|---|
| main | [main/README.md](main/README.md) |
| config | [components/config/README.md](components/config/README.md) |
| MCAL | [components/mcal/README.md](components/mcal/README.md) |
| HAL | [components/hal/README.md](components/hal/README.md) |
| SRV | [components/srv/README.md](components/srv/README.md) |
| APP | [components/app/README.md](components/app/README.md) |
