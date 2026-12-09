# 🧪 Test

[⬅️ Back to main README](../../README.md)

Test structure of the firmware.

---

## 📑 Contents

| Folder | Purpose | README |
|---|---|---|
| `unit/` | PC tests for APP and SRV logic using Unity | [unit](unit/README.md) |
| `mocks/` | Mocks of HAL and SRV interfaces | [mocks](mocks/README.md) |
| `on_target/` | Tests running on the ESP32 | [on_target](on_target/README.md) |
| `bench/` | Bench procedures with a reference instrument | [bench](bench/README.md) |

---

## 📐 Strategy

| Level | Runs on | Needs hardware |
|---|---|---|
| Unit | PC | No |
| On-target | ESP32 | ESP32 and sensor |
| Bench | Full setup | Supply, load, reference meter |

> ⚠️ All test results must be recorded before any accuracy or performance claim is made. See the [Testing Plan](../../docs/testing-plan.md).
