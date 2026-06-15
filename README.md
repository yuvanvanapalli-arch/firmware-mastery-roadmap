# Firmware Engineering — Mastery Roadmap

> A broad roadmap to become an excellent firmware engineer.
> Author: Yuvan Vanapalli · Context: currently a firmware intern on a BLE wearable (nRF52840 / Zephyr RTOS), but this plan is **platform-agnostic** — the goal is mastery of firmware as a discipline, not one codebase.

---

## How to use this repo

This is your personal learning operating system. The pieces:

1. **`README.md`** (this file) — the big picture, mindset, and the phase plan.
2. **`01`–`07` domain files** — the core areas every strong firmware engineer owns. Each has *what to learn*, *why it matters*, *exercises*, and *"done when you can…"* checks.
3. **`progress-tracker.md`** — your weekly log. Update it every Friday.
4. **`questions-log.md`** — every "I don't understand X" goes here, with the answer once you find it. This becomes your personal wiki.
5. **`wins.md`** — every shipped change, bug fixed, concept truly understood. Fuel for reviews and your resume.

Rule: **touch this repo every working day.** Even one line. The compounding is the point.

---

## Where you're starting from (it's a real head start)

You already have foundations most people take years to build:

- Embedded instincts — microcontrollers, interrupts, timers, watchdog, PWM, encoders (STM32 + Arduino)
- Bus-level fluency — I2C, SPI, UART, and debugging them with a scope and logic analyzer
- Sensor integration across many real parts (accelerometers, IMUs, temperature, camera)
- Hardware/PCB co-design — you understand the *physical* device, not just the code
- Middleware exposure — Micro-ROS / DDS, real-time control on real robots

**What turns a strong student into a strong firmware engineer:**

- An RTOS as a *production* platform (scheduling, concurrency, determinism) — not just `loop()`
- Connectivity done properly (a wireless or wired stack end-to-end, with security and power)
- Signal processing & algorithms on-device (turning raw sensor data into meaning)
- Memory, storage, and filesystems under tight constraints
- Power engineering — the skill that separates "works on the bench" from "ships in a product"
- Testing, debugging, and automation discipline — so changes are safe at scale
- Production craft — releases, OTA, observability, working in a multi-engineer codebase

---

## The mindset that makes great firmware engineers

1. **Every byte and every millisecond and every microamp has a cost.** Backend thinking is "scale up." Firmware thinking is "what does this cost on a constrained device?"
2. **Measure, don't guess.** Current draw, CPU cycles, stack high-water marks, throughput, flash wear. Numbers win arguments.
3. **Read the datasheet.** The answer is almost always in the reference manual or the part datasheet. Learn to read them fast.
4. **The hardware can lie, and so can you.** Reproduce, isolate, instrument. Trust the scope over your assumptions.
5. **Determinism > cleverness.** Real-time systems reward simple, predictable code over clever code.
6. **Leave a paper trail.** Commit messages, debugging journals, design notes. Senior engineers respect this more than raw output.
7. **Own a domain.** Generalists are forgettable. Be *the* person who knows one area cold, while being competent everywhere.

---

## The phase plan (~6 months, adjust freely)

This starts from the absolute fundamentals (C + CS basics) and builds up to production firmware. Phases overlap — your day job will pull you across all of them — but learn them roughly in this order.

| Phase | Focus | File |
|-------|-------|------|
| 0 | Orient — set up tools, build/flash, trace one full data path | this README |
| 1 | Programming & CS foundations (C language + core CS + tooling) | `01` |
| 2 | Embedded systems & MCU fundamentals (bare-metal, peripherals) | `02` |
| 3 | RTOS & concurrency | `03` |
| 4 | Communication & connectivity (buses + a wireless stack) | `04` |
| 5 | Sensors, signal processing & on-device algorithms | `05` |
| 6 | Memory, storage & filesystems | `06` |
| 7 | Power management & low-power design | `07` |
| 8 | Testing, debugging, emulation & CI | `08` |
| 9 | Production craft & career | `09` |

For each phase, set **one learning goal** and **one delivery goal** per week. Don't wait to "finish" Phase 1 before touching real work — learn the fundamentals in parallel with your day-to-day tasks.

---

## Weekly cadence (the engine)

| Day | Habit |
|-----|-------|
| Mon | Pick 1 learning goal + 1 delivery goal. Write them in `progress-tracker.md`. |
| Daily | Log questions in `questions-log.md`. Read 30 min of code or one datasheet section. |
| Wed | Mid-week check: stuck? If >2h on anything, ask for help — that's the professional move. |
| Fri | Update tracker: what I learned, what I shipped, what's next. Add to `wins.md`. |

---

## What "mastery" looks like (your north star)

- [ ] You can take a feature from datasheet → driver → integration → test → release.
- [ ] You debug hardware problems end-to-end without hand-holding.
- [ ] You understand the power budget and have saved measurable current.
- [ ] You write code that is safe under concurrency and real-time constraints.
- [ ] Your tests/tools catch bugs before hardware does.
- [ ] Other engineers ask *you* questions about your domain.

Start with `01-programming-and-cs-foundations.md`.
