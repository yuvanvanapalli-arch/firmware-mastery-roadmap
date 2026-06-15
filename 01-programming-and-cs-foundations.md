# 01 — Programming & CS Foundations

> Start here, even if it feels basic. Firmware bugs almost always trace back to a shaky fundamental: a pointer, an integer overflow, an alignment issue, a misunderstanding of how memory is laid out. Master these and you'll debug in minutes what others chase for days.

## Why it matters
In firmware there's no garbage collector, no exceptions safety net, and often no OS. C gives you raw access to memory and hardware — which means raw access to footguns. Strong fundamentals are *the* differentiator. Spend real time here.

---

## A. C language — deep, not surface

### Core language
- Types, `stdint.h` fixed-width types (`uint8_t`, `int32_t`), `size_t`, signedness, integer promotion rules.
- Operators, precedence, the comma operator, short-circuit evaluation.
- Control flow, functions, recursion vs iteration (and why recursion is risky on small stacks).
- `const`, `static`, `extern`, `volatile`, `register`, storage duration & linkage.
- The preprocessor: `#define`, macros (and their dangers), `#if`/`#ifdef`, include guards, `inline`.

### Pointers & memory (the heart of C)
- Pointers, pointer arithmetic, arrays vs pointers, `void*`, function pointers.
- Pass-by-value vs pass-by-reference (pointers), `const` correctness on pointers.
- Strings as char arrays, null termination, the classic buffer-overrun bugs.
- Dynamic memory: `malloc`/`free`, leaks, double-free, use-after-free, dangling pointers.
- **Memory layout:** stack vs heap vs `.data`/`.bss`/`.text`, what the linker does.

### Data representation (firmware lives here)
- Binary, hex, two's complement, signed/unsigned overflow behavior.
- Bit manipulation: masks, shifts, set/clear/toggle/test a bit, building register values.
- Bitfields, `struct` packing, padding, alignment, `__attribute__((packed))`.
- **Endianness** — big vs little, and why it bites you in protocols and storage.
- Floating point vs fixed point, IEEE-754 basics, when floats are too expensive.

### Structs, unions, enums
- `struct`, nested structs, arrays of structs.
- `union` (overlaying memory — common for register/packet decoding).
- `enum`, typed flags, `typedef` usage and abuse.

### Undefined behavior & safety
- The big UB list: signed overflow, uninitialized reads, OOB access, aliasing, etc.
- Defensive patterns: validate inputs, bound everything, fail safe.
- Compiler warnings as errors (`-Wall -Wextra -Werror`) — treat them as truth.

> **Exercises:** implement a ring buffer; decode a packed byte protocol into a struct; write `set_bit/clear_bit/toggle_bit` macros; reverse the bits in a byte; detect endianness at runtime.

---

## B. Data structures & algorithms (the embedded-relevant subset)
- Arrays, **ring/circular buffers** (used everywhere in firmware), stacks, queues.
- Linked lists (and why intrusive lists are common in RTOSes).
- Hash maps / lookup tables, state tables.
- Fixed-size pools and static allocation strategies.
- Big-O intuition — but weighted toward *memory* and *worst-case latency*, not just speed.
- Finite State Machines — you'll use these constantly for device behavior.

> **Exercise:** implement a fixed-capacity queue with no dynamic allocation, safe for one-producer/one-consumer.

---

## C. Computer architecture & how things actually run
- CPU fetch/decode/execute, registers, the program counter, the stack pointer.
- RISC vs CISC, word size, alignment requirements.
- Memory hierarchy: registers → cache → RAM → flash (and what exists on an MCU).
- How a C program becomes machine code: compile → assemble → link → load.
- Reading a little assembly (ARM Thumb) — enough to follow a disassembly when debugging.
- The **linker script** and memory regions (you'll meet this again in Phase 2/6).

---

## D. Operating systems concepts (foundation for RTOS later)
- Processes vs threads, context switching, scheduling basics.
- Concurrency: race conditions, mutual exclusion, deadlock (conceptually now, hands-on in Phase 3).
- Memory management & virtual memory (and why tiny MCUs *don't* have it).
- System calls vs direct function calls.

---

## E. Tooling & environment (non-negotiable for a pro)
- **Linux/CLI fluency:** shell, files/permissions, pipes, `grep`, `find`, `ssh`, env vars. (Your resume already shows Linux edge work — sharpen it.)
- **Git, properly:** branching, rebase vs merge, interactive rebase, bisect (a debugging superpower), good commit messages, PR workflow, code review etiquette.
- **Build tools:** Make/CMake basics, cross-compilation, what a toolchain is.
- **Editor mastery:** fast navigation, jump-to-definition, find-references in a large codebase.
- A reproducible dev environment (containers/SDK installs) so "works on my machine" stops being a thing.

---

## Concrete exercises (do these in plain C on your laptop first)
1. Ring buffer library + unit tests.
2. Parse a binary packet (header + payload + checksum) into a struct; handle endianness.
3. Implement a small FSM (e.g., a traffic light or a button debouncer) as a state table.
4. Use `git bisect` to find which commit introduced a deliberately planted bug.
5. Compile with `-Wall -Wextra -Werror -O2` and fix every warning.

## Resources
- *The C Programming Language* — Kernighan & Ritchie (still the reference).
- *Modern C* — Jens Gustedt (free PDF; modern, rigorous).
- *Computer Systems: A Programmer's Perspective* (CS:APP) — for the architecture/memory chapters.
- *Pro Git* (free online) for Git.
- Beej's Guide to C Programming (free, friendly).

## Done when you can…
- [ ] Explain exactly where each variable lives in memory and its lifetime.
- [ ] Write bit/struct manipulation for a hardware register from a datasheet table.
- [ ] Spot UB and buffer-safety issues in a code review.
- [ ] Implement core data structures (ring buffer, FSM) from scratch with no heap.
- [ ] Navigate, build, and bisect a large C codebase comfortably from the CLI.
