# ⚙️ config

[⬅️ Back to main README](../../../../README.md)

Single place for hardware mapping and tunable values.

---

## 📋 Planned Contents

| Item | Description |
|---|---|
| I2C pins and speed | Proposed defaults in [Wiring](../../../../hardware/wiring.md) |
| ALERT, indicator, button, LED pins | Board dependent |
| Sensor and OLED I2C addresses | INA226 default 0x40 per datasheet |
| Shunt value and maximum current | Used to compute the sensor calibration |
| Sample and publish periods | Tuned during bench testing |
| Default alert thresholds | Threshold, hysteresis, debounce, latch mode |
| Persistence interval | Energy save interval |
| MQTT topic prefix | `gestell/dcmonitor` |
| Wi-Fi and MQTT credentials | **Not here.** They live in `secrets.h`. |

---

## 🔐 Secrets

| File | Purpose |
|---|---|
| `secrets.example.h` | Template with placeholders. Committed. |
| `secrets.h` | Your real credentials. Created locally. Ignored by Git. |

---

## 📐 Rules

| Rule | Description |
|---|---|
| Pins only here | No other component defines a pin number |
| No credentials committed | Only the example file is tracked |
| APP and SRV access | They do not include this component. `main` passes values in. |
