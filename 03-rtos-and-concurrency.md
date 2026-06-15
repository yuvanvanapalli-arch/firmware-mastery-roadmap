# 03 — RTOS & Concurrency

> The jump from "one big `loop()`" to a system of cooperating threads under timing constraints. This is the biggest *new* concept versus hobby/Arduino embedded, and it's central to production firmware.

## Why it matters
Real products do many things at once — sense, process, communicate, manage power — with deadlines. An RTOS gives you threads, scheduling, and synchronization so this stays correct and predictable instead of a tangle of flags and `delay()`s.

> Your platform is **Zephyr**, but learn the *concepts*. They transfer directly to FreeRTOS, ThreadX, Zephyr, RTIC, etc. The API names differ; the ideas don't.

---

## A. Tasks/threads & scheduling
- Threads, priorities, the ready queue, the idle thread.
- **Cooperative vs preemptive** scheduling; time slicing.
- Context switching — what's saved/restored, and its cost.
- Real-time concepts: deadlines, latency, jitter, determinism, WCET (worst-case execution time).
- Thread lifecycle: create, start, sleep, yield, suspend, abort.

## B. Synchronization & communication
- **Mutexes** (ownership, priority inheritance) vs **semaphores** (signaling/counting).
- **Message queues / mailboxes / FIFOs** — the safe way threads share data.
- Events/flags, condition signaling, `poll`-style waiting on multiple sources.
- Atomic operations and when you still need them.
- **Critical sections** and disabling interrupts — use sparingly, understand the cost.

## C. The classic concurrency bugs (know them cold)
- **Race conditions** — unsynchronized shared state.
- **Deadlock** — circular waits; lock ordering as the cure.
- **Priority inversion** — and how priority inheritance fixes it.
- **Starvation** — low-priority threads never running.
- **Stack overflow** — per-thread stacks are small; measure high-water marks.

## D. ISR ↔ thread interaction
- ISRs must be short: set a flag, post to a queue, give a semaphore, then return.
- **Deferred work / work queues** — the standard pattern to move effort out of the ISR.
- What you may and may not call from ISR context (no blocking!).

> **Exercise:** an interrupt posts a sensor sample to a queue; a worker thread drains and processes it. Prove no samples are lost under load.

## E. Time & timers
- System tick, monotonic time, sleeping vs busy-waiting.
- One-shot and periodic software timers; delayed/deferred work.
- Timeouts on blocking calls (always bound your waits).

## F. RTOS-provided services (platform vocabulary)
- Kernel objects (threads, mutexes, semaphores, queues, timers, events).
- Memory: per-thread stacks, memory slabs/pools, the kernel heap (and avoiding it).
- Device driver model, subsystems, and how the application sits on top.
- Logging, shell, and power-management hooks the RTOS provides.

## Concrete exercises
1. Build a producer → processor → consumer pipeline across three threads + a queue; reason about priorities.
2. Deliberately create a deadlock with two mutexes, then fix it with lock ordering.
3. Demonstrate priority inversion, then enable priority inheritance and show the fix.
4. Right-size each thread's stack from measured high-water marks.
5. Replace a `delay()`-style polling loop with an event/queue-driven design.

## Resources
- *Making Embedded Systems* — Elecia White (tasks & scheduling).
- Your RTOS's official docs (Kernel Services / Concepts) — read them, don't just skim.
- Nordic DevAcademy **nRF Connect SDK Fundamentals** (Zephyr kernel lessons, matches your stack).
- *The Art of Multiprocessor Programming* (concept depth, optional/advanced).

## Done when you can…
- [ ] Explain preemptive scheduling, priority inversion, and priority inheritance with examples.
- [ ] Choose correctly between mutex / semaphore / queue / event for a given problem.
- [ ] Write ISR + deferred-work code that's safe under load.
- [ ] Diagnose a deadlock or race from symptoms.
- [ ] Right-size stacks from measurements, not guesses.
