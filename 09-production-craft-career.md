# 09 — Production Craft & Career

> The difference between writing code that compiles and shipping firmware that lives in thousands of devices in the field. Plus how to turn this internship into a great career move.

## Why it matters
Hobby firmware runs once on your desk. Production firmware ships, updates over the air, runs for years on hardware you can't physically reach, across multiple hardware revisions, with users depending on it. These practices are what make that possible — and what employers actually pay for.

---

## A. Firmware updates & bootloaders (OTA/DFU)
- Why a **bootloader** exists; the boot flow (bootloader → validate → app).
- **MCUboot** and image slots, swap vs overwrite, rollback on bad images.
- Signing and verifying images (secure boot); encrypted updates.
- **DFU/OTA** over BLE/serial; resumable, power-loss-safe updates.
- Versioning images and refusing incompatible/downgrade updates.

> **Exercise:** flash an app via a bootloader, perform a DFU update, and force a rollback to confirm recovery.

## B. Security
- Threat model: what an attacker can do with physical/radio access.
- Secure boot, signed firmware, anti-rollback.
- Pairing/bonding and key storage; secrets at rest (and where NOT to put them).
- Debug port lockout (APPROTECT) for production parts.
- Don't log secrets; review for credentials in code/config.

## C. Working in a real, multi-engineer codebase
- Branching strategy, PRs, code review (giving and receiving), small focused commits.
- Reading code you didn't write; tracing a feature end-to-end before changing it.
- Coding standards, formatters, and *matching the existing style* rather than imposing yours.
- Design docs and RFCs before big changes; writing clear commit messages and PR descriptions.
- Backward compatibility and API/protocol contracts with other teams (app, cloud, data science).

## D. Hardware revisions & configurability
- Supporting multiple hardware versions/generations from one codebase (board configs, feature flags).
- Build-time vs runtime configuration; factory/calibration data.
- Manufacturing/factory test firmware and bring-up of new boards.

## E. Observability in the field
- Metrics, event logs, and health telemetry from devices.
- Remote crash/fault reporting (coredumps, Memfault-style).
- Defining the few numbers that tell you a fleet is healthy.

## F. Releases & process
- Versioning (semver-ish), changelogs, release notes, tagging.
- Release branches, nightly vs stable, hotfix flow.
- Reproducible builds and traceability (which commit is on which device).

---

## Career: making this internship count

### Become indispensable
- **Own a domain.** Pick one of `04`–`08` and become *the* person for it. Emulation/testing is a fast one to own.
- Reduce other people's uncertainty: tools, tests, and docs that help the whole team scale.
- Ship things that reach a release. Track them in `wins.md`.

### Build your evidence trail
- Keep `wins.md` current: every merged PR, bug fixed, measurement improved, doc written.
- Keep the `questions-log.md` → it shows your growth and becomes onboarding gold for the next person.
- Quantify impact: "reduced sleep current by X µA," "cut build+test cycle from Y to Z," "added N automated tests."

### Communicate like a senior
- Daily updates that are crisp: done / doing / blocked.
- Ask good questions: what you tried, what you expected, what happened.
- When stuck >~2h, escalate — that's professionalism, not weakness.

### Beyond the internship
- Convert wins into resume bullets (impact + numbers + tech).
- Contribute a small fix upstream to your RTOS/SDK — public proof of skill.
- Aim for: a return offer, a strong reference, and a domain you can speak about for an hour.

## Resources
- MCUboot docs; your SDK's DFU/OTA guide.
- *The Pragmatic Programmer* (engineering craft).
- Interrupt blog (Memfault) — outstanding production-firmware writing.
- Your team's own release and onboarding docs — read and improve them.

## Done when you can…
- [ ] Explain the secure boot + OTA update flow and demonstrate a rollback.
- [ ] Take a feature from issue → design → PR → review → merge → release.
- [ ] Support multiple hardware revisions from one build.
- [ ] Point to shipped work, with measured impact, in `wins.md`.
- [ ] Articulate your owned domain clearly to anyone who asks.
