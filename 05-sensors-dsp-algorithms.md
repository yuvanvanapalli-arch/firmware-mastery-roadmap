# 05 — Sensors, Signal Processing & On-Device Algorithms

> Turning raw, noisy sensor data into meaningful information — on a tiny CPU, in real time. This is where firmware meets the physical world and where a lot of product value lives.

## Why it matters
Sensors lie: they're noisy, biased, drift with temperature, and saturate. The firmware engineer who understands the *signal* — not just the bytes — is the one who ships features that actually work on real bodies/devices, not just in a lab.

---

## A. Sensors & data acquisition
- Sensor types: IMU (accelerometer/gyro/mag), optical (PPG), temperature, pressure, microphones.
- Datasheet literacy: ranges, resolution, ODR (output data rate), noise density, offset/gain error.
- Configuration: FIFOs, interrupts (data-ready/threshold), self-test, calibration registers.
- **Sampling theory:** Nyquist, aliasing, choosing an ODR, anti-alias filtering.
- Calibration: offset/scale, temperature compensation, factory vs runtime calibration.
- Robust acquisition: FIFO + DMA + interrupts to never miss samples; timestamping.

> **Exercise:** configure a sensor FIFO + data-ready interrupt and capture a continuous, timestamped stream with zero dropped samples.

## B. Digital signal processing (the core toolkit)
- Time vs frequency domain; the **FFT** and what it tells you.
- **Filters:** moving average, IIR (low/high/band-pass), FIR; Savitzky-Golay smoothing.
- Filter design tradeoffs: cutoff, order, phase delay, group delay, stability.
- Peak detection, envelope/instantaneous phase, zero-crossing, thresholds with hysteresis.
- Windowing, decimation, resampling.
- **Fixed-point vs floating-point:** Q-format, scaling, overflow — when you can't afford floats.
- SNR, baseline wander, motion artifacts, and how to reject them.

> **Exercise:** take a noisy signal (synthetic or recorded), apply a band-pass IIR filter, detect peaks, and compare against ground truth.

## C. From algorithm to firmware (a real production workflow)
Many products develop algorithms in Python/MATLAB (a data-science team) and then **port them to C** for the device. This is a hugely valuable skill — and one you'll likely do directly.
- Read a reference implementation (Python/NumPy/MATLAB) and understand the math.
- Re-implement in C within memory/CPU/latency budgets.
- **Bit-exact / tolerance validation:** run the same input through Python and firmware, compare outputs.
- Streaming vs batch: algorithms must run incrementally on live data, not on a whole array.
- Numerical pitfalls porting float math to fixed point.

> **Exercise:** port one small algorithm (e.g., a step counter or a smoothing+peak pipeline) from a Python reference to C and validate outputs against the reference on the same input data.

## D. Estimation & sensor fusion (next level)
- Complementary filters, basics of Kalman filtering.
- Combining accel+gyro for orientation; combining sensors to reject artifacts.
- Confidence/quality metrics so downstream consumers know when to trust a value.

## E. Real-time constraints
- Budgeting CPU per sample at a given ODR; staying ahead of the data.
- Memory for buffers and FFT scratch space.
- Where to compute: ISR vs worker thread vs deferred batch.

## Concrete exercises
1. Stream IMU data and compute orientation with a complementary filter.
2. Implement an FFT-based feature (e.g., dominant frequency / cadence) on a live stream.
3. Build a configurable IIR filter library with unit tests against known responses.
4. Port a data-science reference algorithm to C and prove it matches within tolerance.

## Resources
- *The Scientist and Engineer's Guide to Digital Signal Processing* — Steven Smith (free online, classic).
- *Understanding Digital Signal Processing* — Richard Lyons.
- CMSIS-DSP library docs (optimized DSP for ARM Cortex-M).
- Datasheets + application notes for your specific sensors.

## Done when you can…
- [ ] Configure a sensor's FIFO/interrupts and capture a clean, timestamped stream.
- [ ] Choose and implement the right filter for a signal, and justify it.
- [ ] Explain aliasing and pick a correct sampling rate.
- [ ] Port a Python/MATLAB algorithm to C and validate it numerically.
- [ ] Reason about fixed-point scaling and avoid overflow.
