# 06 — Memory, Storage & Filesystems

> Where data lives on a device with kilobytes of RAM and limited, wear-prone flash. Getting this wrong corrupts user data and bricks devices; getting it right is invisible and reliable.

## Why it matters
Wearables and IoT devices log data, store config, and survive power loss — all on flash that wears out and RAM that's tiny. Storage bugs are some of the nastiest (intermittent, corruption-on-power-loss, field-only). Mastering this earns deep trust.

---

## A. Memory management on constrained devices
- The map again: stack, heap, `.data`, `.bss`, static pools — and the RAM budget.
- Static allocation as the default; bounded memory pools/slabs for dynamic needs.
- Fragmentation, and why long-running devices avoid the general heap.
- Measuring usage: stack high-water marks, heap watermarks, `.map` file analysis.
- Memory protection (MPU) to catch stack overflows and bad writes.

## B. Flash memory fundamentals
- **NOR vs NAND**, internal flash vs external (QSPI/SPI) flash.
- The flash rules: read freely, **erase in blocks/sectors**, write in pages, limited erase cycles.
- **Wear leveling** and why you never rewrite the same sector repeatedly.
- Write amplification, bad-block handling (NAND), ECC.
- Power-loss safety: a write interrupted mid-way must not corrupt everything.

## C. Storage abstractions & filesystems
- Flash translation / storage layers (e.g., Zephyr's NVS, **FCB** flash circular buffer, settings subsystem).
- Embedded filesystems: **LittleFS** (power-loss resilient, wear-leveling) and FAT (interchange).
- Key-value config storage vs append-only logs vs files — pick the right model.
- **Journaling / append-only logs** for crash-safe data capture.
- Partitioning: how flash is carved into bootloader / app / storage / config regions.

> **Exercise:** store a config value through a settings/NVS layer, power-cycle, and confirm it persists. Then corrupt a write deliberately (reset mid-write) and observe recovery behavior.

## D. Data pipelines & buffering
- Producer/consumer buffering between sensor capture and storage/radio.
- Compression for logs/raw data to save flash and bandwidth.
- Backpressure: what happens when storage or the link can't keep up.
- Metadata and record framing so partial/corrupt records are detectable.

## E. Reliability & recovery
- CRC/checksums on stored records.
- Atomic updates (write-new-then-switch) for config and firmware images.
- Detecting and recovering from corruption on boot.
- Designing for "power can die at any instant."

## Concrete exercises
1. Use an embedded filesystem (LittleFS or equivalent) on external flash: create, write, read, list, delete files.
2. Implement an append-only, CRC-checked log on flash with a read-back validator.
3. Stress-test power-loss: reset repeatedly during writes and verify no corruption.
4. Analyze your firmware's `.map` and partition layout; document the memory budget.

## Resources
- LittleFS design doc (excellent on power-loss resilience and wear leveling).
- Your RTOS storage subsystem docs (NVS / settings / flash map).
- Flash datasheets (erase/write timing, endurance, sector sizes).
- *Making Embedded Systems* (memory chapter).

## Done when you can…
- [ ] Explain the read/erase/write rules and erase-cycle limits of flash.
- [ ] Choose the right storage model (KV config vs log vs filesystem) for a need.
- [ ] Build crash-safe, CRC-protected persistence and prove it survives power loss.
- [ ] Read the partition map and account for every byte of RAM and flash.
