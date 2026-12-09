# 🔬 Bench

[⬅️ Back to main README](../../../README.md)

Bench procedures for validating the node against a reference instrument.

> ⚠️ **Status:** Planned. No results exist yet.

---

## 🎯 Purpose

| Purpose | Description |
|---|---|
| Accuracy | Compare voltage, current, and power with a reference |
| Energy | Compare accumulated energy with a reference calculation |
| Alerts | Check thresholds, hysteresis, and timing |

---

## 🧰 Needed

| Item | Notes |
|---|---|
| Current-limited low-voltage supply | See [Electrical Safety](../../../docs/electrical-safety.md) |
| Resistive loads | Several values, power rating well above dissipation |
| Calibrated multimeters | Voltage and current reference |
| Local MQTT broker | For message checks |

---

## 🗂️ Procedures

Each procedure is written before it is run, with the accuracy target defined first. Procedures follow the cases in the [Testing Plan](../../../docs/testing-plan.md), and results are recorded there or in a linked report.
