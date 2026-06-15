# 04 — Communication & Connectivity

> How devices talk — to their own sensors (wired buses) and to the outside world (wireless/wired links). You already know the buses; this phase makes you fluent and adds a full connectivity stack.

## Why it matters
Almost every firmware bug eventually involves communication: a misread sensor, a dropped packet, a connection that won't establish, a protocol mismatch with the app team. Owning this makes you the person who untangles integration problems.

---

## A. On-board buses (you have a strong base — go deeper)
- **I2C:** addressing, ACK/NACK, clock stretching, repeated start, multi-device buses, common lock-ups.
- **SPI:** modes (CPOL/CPHA), chip-select discipline, full-duplex framing, high-speed pitfalls.
- **UART:** framing, baud/parity, flow control, where it's still used (logs, modems).
- **Others to know:** I2S/PDM (audio/mic), CAN (automotive/industrial), USB basics.
- **DMA + bus** for efficient, low-CPU transfers.
- **Debugging buses:** logic analyzer decoding, ACK failures, bus contention, pull-up sizing.

> **Exercise:** bring up a sensor over I2C or SPI from scratch using only its datasheet — read the WHO_AM_I/ID register, then stream data.

## B. Protocol design (the layer above the bus)
- Framing, headers, length, **checksums/CRC**, sequence numbers, ACK/retry.
- Packed structs vs serialization formats; versioning a protocol so old/new devices interoperate.
- Endianness and alignment across a wire.
- State machines for connection/session lifecycle.
- Schema/IDL approaches (e.g., Protocol Buffers) for contracts between firmware and apps.

> **Exercise:** design a tiny framed protocol (header + payload + CRC) and write encoder/decoder + tests.

## C. Wireless connectivity — pick one stack and learn it end-to-end
Your current platform is **Bluetooth Low Energy (BLE)**, an excellent choice to master. The structure of "learn one wireless stack deeply" transfers to Wi-Fi, Thread/Matter, LoRa, cellular, etc.

**BLE essentials:**
- The roles: **Central** vs **Peripheral**; advertiser vs scanner.
- **GAP** (discovery, connection, connection parameters) vs **GATT** (services, characteristics, attributes).
- The connection lifecycle: advertise → scan → connect → discover → subscribe → exchange.
- **Connection parameters:** interval, latency, supervision timeout — and their huge effect on throughput *and* power.
- **MTU**, data length extension, notifications vs indications vs read/write.
- **Security:** pairing, bonding, encryption, key storage, the threat model.
- **Coexistence & PHY:** 1M/2M/coded PHY tradeoffs (range vs speed vs power).
- The host/controller split and how the SoftDevice/controller fits in.

> **Exercise:** define a custom GATT service with a notify characteristic, connect from a phone/central, and stream values. Then change the connection interval and **measure** the effect on throughput and current.

## D. Connectivity + the rest of the system
- Buffering and backpressure between the data producer and the radio.
- Throughput vs latency vs power — you can't max all three.
- Reconnection, link loss, and graceful degradation.
- Time sync between device and host.

## Concrete exercises
1. Bring up one sensor over I2C and one over SPI; decode both on a logic analyzer.
2. Implement a CRC-checked framed protocol over UART between two boards.
3. Build a custom BLE peripheral service and a simple central that connects and reads it.
4. Tune BLE connection parameters and chart throughput & current for 3 settings.

## Resources
- Datasheets for the parts you talk to (the real protocol truth).
- *Getting Started with Bluetooth Low Energy* — Townsend et al.
- Nordic DevAcademy **Bluetooth Low Energy Fundamentals** (free, matches your stack exactly).
- The Bluetooth Core Spec (reference, not a read-through) + nRF Connect mobile app for inspection.

## Done when you can…
- [ ] Bring up any I2C/SPI sensor from its datasheet and debug it on a logic analyzer.
- [ ] Design a versioned, CRC-protected wire protocol.
- [ ] Explain GAP vs GATT and the full BLE connection lifecycle.
- [ ] Tune connection parameters and justify the throughput/power tradeoff with measurements.
- [ ] Reason about pairing/bonding/encryption and where keys live.
