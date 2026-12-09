# 📐 Measurement and Energy

[⬅️ Back to main README](../README.md)

This document explains how the node measures voltage and current, and how power and energy are derived.

> ⚠️ Figures marked "per datasheet" must be checked against the datasheet revision of the part on your module. No accuracy figure for this project is claimed until it is measured.

---

## 📑 Table of Contents

- [Sensing Principle](#-sensing-principle)
- [INA226 Key Figures](#-ina226-key-figures)
- [INA219 Differences](#-ina219-differences)
- [Shunt Selection](#-shunt-selection)
- [Calibration Register](#-calibration-register)
- [Power](#-power)
- [Energy and Charge](#-energy-and-charge)
- [Sign Convention](#-sign-convention)
- [Accuracy Considerations](#-accuracy-considerations)
- [Calibration Against a Reference](#-calibration-against-a-reference)

---

## 🔬 Sensing Principle

The node uses high-side current sensing: a small shunt resistor sits in the positive line between the supply and the load. The power monitor measures the voltage across the shunt and the bus voltage.

$$I = \frac{V_{shunt}}{R_{shunt}}$$

---

## 📋 INA226 Key Figures

Per datasheet:

| Item | Value |
|---|---|
| ADC resolution | 16 bit |
| Bus voltage range | 0 to 36 V |
| Bus voltage step | 1.25 mV |
| Shunt voltage full scale | ±81.92 mV |
| Shunt voltage step | 2.5 µV |
| Supply voltage | 2.7 to 5.5 V |
| Interface | I2C, 16 selectable addresses (default 0x40) |
| Alert pin | Open-drain, limit-based |
| Averaging and conversion time | Configurable |

---

## 🔁 INA219 Differences

The INA219 can be supported later behind the same HAL interface.

| Aspect | INA219 compared to INA226 |
|---|---|
| Resolution | Lower |
| ALERT pin | None, so alerts are software only |
| Bus voltage range | Lower. Check the datasheet. |
| Shunt range | Selectable gain settings |

---

## 🧲 Shunt Selection

The maximum measurable current is set by the shunt voltage full scale and the shunt value:

$$I_{max} = \frac{V_{shunt,FS}}{R_{shunt}}$$

Illustrative values using ±81.92 mV:

| Shunt | Approximate maximum current | Shunt dissipation at that current |
|---|---|---|
| 0.1 Ω | 0.82 A | about 67 mW |
| 0.01 Ω | 8.19 A | about 670 mW |
| 0.002 Ω | 40.96 A | about 3.4 W |

| Trade-off | Effect |
|---|---|
| Larger shunt | Better resolution at low current, more voltage drop and heat |
| Smaller shunt | Higher current range, coarser resolution at low current |

> 💡 Module markings such as R100 (0.1 Ω) or R010 (0.01 Ω) show the shunt value. Confirm it with the module documentation.

> ⚠️ Choose the shunt for the real current range, and check its power rating and wiring.

---

## 🎚️ Calibration Register

The INA226 computes current and power from a calibration value that depends on the chosen current step and the shunt value:

$$CAL = \frac{0.00512}{I_{LSB} \times R_{shunt}}$$

$$P_{LSB} = 25 \times I_{LSB}$$

Illustrative worked example (not a measurement): a 0.1 Ω shunt and a current step of 25 µA give CAL = 2048 and a power step of 625 µW.

| Rule | Description |
|---|---|
| Current step | Choose near the maximum expected current divided by 2^15, then round to a convenient value |
| CAL range | Must fit the 16-bit register |
| Where | Computed in HAL from `config` values (shunt, maximum current), never hard-coded in APP |

---

## ⚡ Power

$$P = V \times I$$

| Item | Note |
|---|---|
| Where | `app_measure` computes it in firmware from voltage and current |
| Sensor power register | Can be read as a cross-check |
| Units | Watts |

---

## 🔋 Energy and Charge

Energy is the time integral of power. The firmware sums it sample by sample:

$$E_k = E_{k-1} + P_k \cdot \Delta t_k$$

Charge is computed the same way from current:

$$Q_k = Q_{k-1} + I_k \cdot \Delta t_k$$

| Item | Rule |
|---|---|
| Δt | Measured from timestamps, not assumed from the nominal period |
| Internal unit | Watt-seconds and ampere-seconds |
| Reported unit | Wh and Ah |
| Accumulator type | Wide integer or double precision. Single-precision float loses small increments over long runs. |
| Gap handling | If the gap exceeds a configured limit, the sample is flagged. The integration policy for gaps is fixed before Phase 2. |
| Persistence | Saved periodically through `srv_persist`. A power loss can lose up to one interval. |
| Reset | By command or local acknowledgment, with the reset time recorded |

---

## ➕ Sign Convention

| Current direction | Sign |
|---|---|
| From the supply side through the shunt to the load side | Positive |
| Reverse (for example battery charging, depending on wiring) | Negative |

> 💡 The first version reports net energy. Separate charge and discharge counters are on the [Roadmap](roadmap.md).

---

## 🎯 Accuracy Considerations

| Source | Effect |
|---|---|
| Offset and gain error of the sensor | Systematic error |
| Shunt tolerance and temperature coefficient | Gain error that changes with heating |
| Wiring and connector resistance in the sense path | Extra voltage drop and error |
| Noise and averaging setting | Trade-off between noise and response time |
| Sampling interval | Affects integration error when the load changes quickly |
| Reference instrument | Limits what can be verified |

> ⚠️ No accuracy figure is published until it is measured against a reference.

---

## 🧪 Calibration Against a Reference

| Step | Description |
|---|---|
| 1 | Measure the zero-load offset |
| 2 | Compare voltage readings with a reference meter at several set points |
| 3 | Compare current readings with a reference meter at several loads |
| 4 | Record the error at each point |
| 5 | Decide whether a per-device gain and offset correction is needed |

Test cases: [Testing Plan](testing-plan.md).
