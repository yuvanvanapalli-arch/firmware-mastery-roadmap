# 07 — Power Management & Low-Power Design

> The skill that separates "works on the bench" from "ships in a product." For any battery device, microamps are currency. This is the highest-leverage, most-respected firmware specialty.

## Why it matters
A small battery must last days. The difference between a 5-day and a 1-day battery is often *firmware*, not hardware. Engineers who can read a current trace and shave microamps are remembered and promoted. Make this your standout strength.

---

## A. Understand the power budget
- Battery basics: capacity (mAh), voltage curve, discharge characteristics, temperature effects.
- Average current → battery life math; duty cycling.
- Where the energy goes: CPU active, radio TX/RX, sensors, LEDs, leakage.
- **Power profiling tools:** Nordic Power Profiler Kit (PPK2), source-meter (SMU), the current trace as your primary instrument.
- Building an energy budget spreadsheet per subsystem.

> **Exercise:** measure average current in idle vs active vs transmitting, and back-calculate battery life. Find the single biggest consumer.

## B. MCU low-power modes
- Sleep / idle / deep sleep / system-off; what's retained vs lost in each.
- Wake sources: RTC, GPIO, sensor interrupts, radio events.
- Tickless idle — letting the RTOS sleep the CPU between events.
- Clock gating and running peripherals only when needed.
- The cost of waking up (latency + energy) vs staying awake.

## C. Peripheral & subsystem power
- Sensors: low-power modes, FIFO + interrupt instead of polling (sleep between batches).
- Radio: connection parameters drive power (longer intervals/latency = less radio time).
- External flash: deep-power-down (DPD) modes between accesses.
- Turning off rails/LEDs; pin states that minimize leakage in sleep.

## D. System-level power architecture
- A **power state machine**: device states (active, idle, sleep, charging, shipping/storage) and transitions.
- Coordinating subsystems so the whole device can reach its lowest state (one awake peripheral keeps everything up).
- Event-driven design: do work in bursts, then return to deep sleep.
- Charging: charge state detection, charger IC control, battery gauging, thermal limits.
- Race conditions in power transitions (a classic source of "won't sleep" bugs).

> **Exercise:** find why a device won't enter its deepest sleep state (something keeps a clock or peripheral on), fix it, and show the current drop on a trace.

## E. Measure → optimize → verify loop
- Always measure before and after. Never claim a saving you didn't see on a meter.
- Regression-guard power: automated current checks so a new feature can't silently wreck battery life.
- Document power numbers per state so the team can reason about the budget.

## Concrete exercises
1. Profile current across all device states; build the energy budget.
2. Convert a polling sensor loop to interrupt + sleep; measure the savings.
3. Tune a wireless connection interval and chart current vs latency.
4. Track down and fix one "device won't sleep" issue; document the before/after trace.

## Resources
- Nordic **Power Profiler Kit II** docs + DevAcademy low-power lessons (matches your stack).
- Your MCU reference manual: power modes, RAM retention, wake sources.
- Battery and PMIC/charger datasheets.
- App notes on low-power BLE design.

## Done when you can…
- [ ] Read a current trace and identify each consumer.
- [ ] Convert average current into expected battery life.
- [ ] Drive the MCU and peripherals into their lowest valid states with correct wakeups.
- [ ] Diagnose and fix a "won't reach deep sleep" bug with before/after measurements.
- [ ] Set up an automated guard against power regressions.
