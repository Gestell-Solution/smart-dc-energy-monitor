# 🧾 Bill of Materials

[⬅️ Back to main README](../README.md)

Bench setup for the first demo. Part choices marked *to confirm* are still open.

---

## 📋 Items

| # | Item | Qty | Notes | Status |
|---|---|---|---|---|
| 1 | ESP32 development board | 1 | Exact board *to confirm* | To confirm |
| 2 | INA226 breakout module | 1 | Check the shunt value (for example 0.1 Ω) and the VBUS connection | To confirm |
| 3 | OLED display, I2C | 1 | Controller and size *to confirm* (for example SSD1306, 128×64) | To confirm |
| 4 | Current-limited DC bench supply | 1 | Low voltage. Proposed ceiling 12 V for the first demo. | To confirm |
| 5 | Resistive load | 1 | Power rating well above the dissipated power. See the sizing note below. | To confirm |
| 6 | Inline fuse and holder | 1 | Sized for the circuit | To confirm |
| 7 | Wires rated for the current | 1 set | Sense and power wiring | To confirm |
| 8 | Breadboard and jumper wires | 1 set | Logic wiring | To confirm |
| 9 | USB cable | 1 | Power and flashing | To confirm |
| 10 | Laptop | 1 | Flashing, broker, dashboard | Available |

---

## 🔍 Optional

| Item | Use |
|---|---|
| Calibrated multimeters (voltage and current) | Reference for validation |
| LED or buzzer with driver | Alert indicator output |
| Push button | Page change and alert acknowledgment |
| Terminal blocks | Safer connections for the power path |
| Raspberry Pi or a PC | MQTT broker host |

---

## 📐 Load Sizing Note

Dissipated power is voltage squared divided by resistance. Illustrative calculation, not a measurement: 5 V across 10 Ω is 0.5 A and 2.5 W. Choose a resistor rated well above the result, because it gets hot.

---

> 💡 Prices and suppliers are intentionally not listed. Add them when the parts are purchased.
