# 🖥️ Dashboard

[⬅️ Back to main README](../README.md)

MQTT dashboard for the DC Energy Monitor.

> ⚠️ **Status:** Planned. No code exists yet. This README describes the intended scope.

---

## 📑 Table of Contents

- [Purpose](#-purpose)
- [Planned Views](#-planned-views)
- [Input](#-input)
- [Demo Data Rule](#-demo-data-rule)
- [Options](#-options)
- [Open Decisions](#-open-decisions)

---

## 🎯 Purpose

Show live and recent measurements from one or more nodes, display alerts, and allow a small set of commands.

---

## 🧩 Planned Views

| View | Content |
|---|---|
| Live | Voltage, current, power, energy, charge |
| Trend | Recent history of voltage, current, and power |
| Alerts | Active alerts and recent alert events |
| Device | Online or offline, firmware, Wi-Fi signal, sensor health |
| Controls | Reset energy, acknowledge alert, change thresholds |

---

## 📥 Input

MQTT topics and payloads defined in [MQTT Topics](../docs/mqtt-topics.md).

---

## 🏷️ Demo Data Rule

Any value shown in a demo that does not come from a real measurement must be labeled **demo data** on screen. Accuracy and performance statements are made only after the measurements in the [Testing Plan](../docs/testing-plan.md).

---

## 🔀 Options

| Option | Notes |
|---|---|
| Node-RED | Fast to build, flows are visual |
| Grafana with a time-series database | Strong trends and history |
| Custom web page (MQTT over WebSockets) | Full control, more work |

---

## ❓ Open Decisions

| Question | Notes |
|---|---|
| Technology | Pick one of the options above |
| Alignment | Reuse of the existing Smart Energy Management dashboard |
| History | Whether data is stored, and for how long |
| Access control | Who may send commands |
