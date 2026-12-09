# 🛎️ SRV

[⬅️ Back to main README](../../../../README.md)

Service layer: stateful services with policy, sitting between HAL and APP.

---

## 🧩 Components

| Component | Purpose |
|---|---|
| `srv_connectivity` | Connection session: reconnect with backoff, last will, publish and subscribe API, connection state reporting |
| `srv_persist` | Persistence policy: what to save, how often, and restore on boot, with wear awareness |

---

## 📐 Rules

| Rule | Description |
|---|---|
| Depends on HAL only | Never on MCAL or ESP-IDF directly |
| No ESP-IDF includes | Public or private |
| No OS primitives | Timing comes from `hal_clock`. Tasks belong to `main`. |
| Non-blocking | Calls return quickly. Slow work is queued. |

> 💡 The reason for this layer is documented in [Design Decisions](../../../../docs/design-decisions.md).
