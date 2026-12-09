# 🧭 Design Decisions

[⬅️ Back to main README](../README.md)

This document records the main decisions, why they were made, and what is still open.

---

## 📑 Table of Contents

- [Decisions](#-decisions)
- [Design Risks](#-design-risks)
- [Open Questions](#-open-questions)

---

## ✅ Decisions

| ID | Decision | Rationale | Status |
|---|---|---|---|
| D-01 | ESP-IDF in C | Matches Gestell's firmware stack and gives full control | Agreed |
| D-02 | Layered components with `REQUIRES` | Build-time enforcement of dependency rules | Agreed |
| D-03 | `main → APP → HAL → MCAL → ESP-IDF` direction, APP free of ESP-IDF | Testable on a PC | Agreed |
| D-04 | Pins only in the `config` component | One place to change hardware mapping | Agreed |
| D-05 | Unit tests on the PC with Unity and mocks | Fast feedback without hardware | Agreed |
| D-06 | Low-voltage DC only for the first demo | Safety. No AC mains in a demo. | Agreed |
| D-07 | Include a Service (SRV) layer: `srv_connectivity`, `srv_persist` | Wi-Fi, MQTT, and persistence have state and policy that do not belong in HAL or APP | Proposed |
| D-08 | INA226 is the primary sensor. INA219 later behind the same HAL interface | INA226 has 16-bit resolution and an ALERT pin | Proposed |
| D-09 | Power is calculated in firmware as V × I | Finer resolution than the sensor's power register. The register can be used as a cross-check. | Proposed |
| D-10 | Energy accumulated in a wide type, in watt-seconds | Avoids precision loss over long runs | Proposed |
| D-11 | Energy persisted periodically, not on every sample | Limits flash wear. A power loss can lose up to one interval. | Proposed |
| D-12 | Hardware ALERT pin for overcurrent, software check for overvoltage | The sensor's alert pin watches one function at a time | Proposed |
| D-13 | Monitoring only. The node never disconnects a load. | Keeps safety scope clear | Agreed |
| D-14 | JSON payloads over MQTT in SI units | Easy to consume from dashboards | Proposed |
| D-15 | Credentials in `secrets.h`, never committed | Basic secret hygiene | Agreed |

---

## ⚠️ Design Risks

| Risk | Detail | Mitigation |
|---|---|---|
| Shunt and range mismatch | Common breakout boards use a 0.1 Ω shunt, which limits current to below about 1 A | Document the limit, choose the shunt for the application, validate on the bench |
| Accuracy unknown | Offset, gain error, shunt tolerance, and temperature all matter | Calibrate against a reference and report measured error only |
| Energy lost on power loss | Counters are saved periodically | Document the interval. Consider a different storage policy later. |
| Unsecured MQTT | Plain MQTT on a bench is not safe on an open network | Credentials, local broker for the first demo, TLS in the roadmap |
| Remote commands | Commands can change thresholds or reset energy | Authentication, validation, and range checks. Document before use outside the bench. |
| Solar panel open-circuit voltage | Open-circuit voltage can exceed the sensor's input limit | Check limits before any panel connection. See [Electrical Safety](electrical-safety.md). |

---

## ❓ Open Questions

| # | Question |
|---|---|
| 1 | Align topic names and payloads with the existing Smart Energy Management platform? |
| 2 | Exact OLED controller and size (for example SSD1306 128×64)? |
| 3 | Dashboard technology: Node-RED, Grafana, or a custom web page? |
| 4 | Default sample and publish periods? |
| 5 | Which shunt value and current range for the first customer-facing demo? |
| 6 | Is an undervoltage alert needed for battery use cases? |
| 7 | Pin ESP-IDF to a specific v5.x release after the first bring-up? |
