# 🎛️ main

[⬅️ Back to main README](../../../README.md)

The composition root of the firmware.

---

## 🎯 Responsibilities

| Responsibility | Description |
|---|---|
| Initialization | Initialize HAL, SRV, and APP in the correct order with settings from `config` and `secrets.h` |
| Wiring | Connect HAL callbacks to queues and APP processing |
| OS primitives | Create and own tasks, queues, and timers (APP and SRV never touch them) |
| Orchestration | Run the sampling, display, network, and persistence flows |

---

## 📐 Rules

| Rule | Description |
|---|---|
| No business logic | Logic belongs in APP and SRV |
| No direct driver access | Use HAL, not MCAL or ESP-IDF drivers, for peripherals |
| Settings injection | Passes configuration values and credentials to lower layers through init parameters |
| Non-blocking sampling | Sampling never waits on network or storage |

> ⚠️ Currently an empty entry point. Real content arrives in Phase 1.

Flow description: [Architecture](../../../docs/architecture.md)
