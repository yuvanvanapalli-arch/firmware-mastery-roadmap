# 02 — Embedded Systems & MCU Fundamentals

> The "bare-metal" layer: how a microcontroller actually talks to the world. You have a real head start here from STM32/Arduino — this phase makes that knowledge *rigorous* and datasheet-driven.

## Why it matters
Before any RTOS or BLE stack, firmware is just a CPU poking registers to control pins, timers, and buses. Engineers who deeply understand this layer debug the problems nobody else can.

---

## A. The microcontroller itself
- ARM Cortex-M (or your core): pipeline, registers, modes, the exception/interrupt model (NVIC).
- The **memory map**: where flash, RAM, and peripheral registers live.
- Boot/reset flow: reset vector → startup code → `.data`/`.bss` init → `main()`.
- Clock tree: oscillators, PLLs, clock gating (clocks = power, you'll revisit in Phase 7).
- Reading the **reference manual** and **datasheet** — the skill that pays forever.

## B. Peripherals & registers (bare-metal)
- **GPIO:** input/output, pull-ups/downs, drive strength, alternate functions.
- **Memory-mapped registers:** reading/writing peripheral registers directly via pointers.
- **Interrupts/GPIOTE:** edge/level triggers, debouncing, ISR design (short, defer work).
- **Timers/counters:** periodic interrupts, input capture, output compare, **PWM**.
- **DMA:** moving data without the CPU — essential for efficient sensor/comms pipelines.
- **ADC/DAC:** sampling analog signals, resolution, reference voltage, sampling rate.
- **RTC & low-power timers:** timekeeping and wakeups.
- **Watchdog:** fail-safe recovery (you've used IWDG — formalize it).

> **Exercise:** configure a timer to generate a precise periodic interrupt and toggle a pin; verify the frequency on a scope/logic analyzer.

## C. Hardware abstraction approaches
- Register-level access vs vendor HAL vs an RTOS device-driver model.
- How a portable driver model separates "what the device does" from "which pins/bus it's on."
- **Devicetree / board description** (your platform uses this): describing hardware in data, not code, so one driver serves many boards.
- Configuration systems (feature flags / Kconfig-style) to turn capabilities on and off.

> **Exercise:** find where a sensor is described in your board's devicetree/overlay and trace how the driver gets its bus handle.

## D. Reading schematics & working with hardware (your strength — lean in)
- Schematic → firmware: which MCU pin connects to which peripheral, pull-ups, interrupt lines.
- Power rails, level shifting, decoupling — context for why firmware does what it does.
- Lab tools: multimeter, **oscilloscope**, **logic analyzer**, bench supply, debug probe (J-Link/ST-Link).
- Measuring signals you control in firmware to confirm reality matches intent.

## E. The debug toolchain
- SWD/JTAG, the debug probe, flashing, halting, breakpoints, watchpoints.
- Reading CPU registers, memory, and the call stack at a halt.
- **Fault handling:** HardFault/UsageFault/MemManage — how to decode a crash (fault registers, stacked PC).
- RTT logging over the probe (no UART pins needed).

> **Exercise:** plant a null-pointer write, catch the resulting fault in the debugger, and read the faulting address from the fault status registers.

## Concrete exercises
1. Bare-metal blink by writing GPIO registers directly (no library), then redo it via the HAL/driver model — compare.
2. Read an analog sensor via ADC + DMA into a buffer at a fixed rate.
3. Generate PWM and vary duty cycle; observe on a scope.
4. Trigger and recover from a watchdog reset deliberately.

## Resources
- Your MCU's **reference manual** + **datasheet** (primary source, always).
- ARM Cortex-M Generic User Guide.
- *Making Embedded Systems* — Elecia White (peripherals & drivers chapters).
- Nordic DevAcademy hardware/peripheral lessons (matches your platform).

## Done when you can…
- [ ] Configure GPIO, a timer/PWM, an interrupt, and an ADC from the reference manual alone.
- [ ] Explain the boot sequence from reset vector to `main()`.
- [ ] Use a scope/logic analyzer to verify firmware behavior on real pins.
- [ ] Decode a HardFault into the line of code that caused it.
- [ ] Trace a peripheral from schematic → board description → driver.
