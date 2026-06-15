# 08 — Testing, Debugging, Emulation & CI

> How you make firmware changes *safe* — and how you find problems fast. This is where you can shine early: good tooling and emulation help the whole team, and it's a domain you can own quickly.

## Why it matters
Firmware is hard to test (real hardware, timing, the physical world) and hard to debug (no `printf` to a console you trust, intermittent faults). Engineers who build solid testing/debugging infrastructure punch far above their weight — a test that catches a bug before it reaches hardware is worth more than a feature.

---

## A. Debugging like a pro
- **The method:** reproduce → isolate → instrument → hypothesize → test → fix → verify. Don't guess-and-poke.
- Source-level debugging: breakpoints, watchpoints, stepping, inspecting memory/registers/call stack.
- **Fault decoding:** HardFault/UsageFault/MemManage — read fault registers, find the faulting instruction.
- Logging strategy: levels, modules, RTT over the debug probe, timestamps; logging without changing timing (Heisenbugs).
- Hardware debugging: scope/logic analyzer to confirm the firmware matches reality (your strength).
- Tracing & profiling: where cycles go, thread timelines, latency/jitter.
- Crash capture in the field: coredumps / fault reports (e.g., Memfault-style remote monitoring).

> **Exercise:** keep a "bug journal" — for each non-trivial bug, write symptom → diagnosis → root cause → fix. This becomes priceless.

## B. Testing strategy (the pyramid, embedded-flavored)
- **Unit tests** for pure logic (DSP, parsers, state machines) on the host — fast, no hardware (e.g., Ztest, Unity, CppUTest).
- **Integration tests** for subsystems with mocked drivers/buses.
- **On-target tests** that run on the device or DK.
- **Hardware-in-the-loop (HIL):** automated rigs that drive real devices and check outputs.
- Test runners/frameworks (e.g., Zephyr's **Twister**) to run suites across boards.
- Coverage, and knowing what *not* to test.

> **Exercise:** write host-side unit tests for one pure module (a filter, a parser, an FSM) and get them running in one command.

## C. Emulation & simulation (high leverage, own this)
- Why emulate: test without scarce hardware, run in CI, reproduce exact conditions, fault injection.
- Instruction/peripheral emulators (e.g., **Renode**, QEMU) that run real firmware images.
- Simulating sensors by feeding recorded/synthetic data (e.g., CSV-driven inputs) and asserting outputs.
- Emulating buses, flash (file-backed persistence), and even a second device for a comms link.
- Building **automated pass/fail scenarios** so behavior is verified on every commit.
- Limits of emulation — what it can and can't catch (timing, analog, RF).

> **Exercise:** run your firmware in an emulator, feed it a scripted sensor input, and assert the expected output automatically. Then wire it into CI.

## D. Continuous Integration for firmware
- Building all targets/configurations on every push; failing fast on warnings.
- Running unit + emulator tests in CI; artifact (firmware image) generation.
- Static analysis (clang-tidy, cppcheck), formatting (clang-format), and linting gates.
- Size/power regression checks (flash/RAM/current must not silently grow).
- Reproducible builds and pinned toolchains.

## Concrete exercises
1. Set up host unit tests for 2–3 pure modules and run them locally + in CI.
2. Reproduce a real firmware behavior in an emulator with a scripted input and an automatic assertion.
3. Add a CI job that builds every target and runs the emulator tests.
4. Add a static-analysis + format check gate to a branch.

## Resources
- Renode docs (emulation, robot-framework test integration).
- Your RTOS test framework docs (Ztest + Twister for Zephyr).
- *Test-Driven Development for Embedded C* — James Grenning.
- Memfault / remote-monitoring blogs for field debugging patterns.

## Done when you can…
- [ ] Debug a fault from crash → faulting line without flailing.
- [ ] Write fast host-side unit tests for pure logic.
- [ ] Run firmware in an emulator with automated, scripted pass/fail tests.
- [ ] Stand up (or extend) a CI pipeline that builds all targets and runs tests.
- [ ] Add a regression guard (size/power/behavior) that protects the team.
