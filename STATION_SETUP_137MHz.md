# MeteorRX — 137 MHz Station Setup & Troubleshooting

**If MeteorRX decodes nothing, decodes only sometimes, or gives weak/noisy images, the cause is almost always the RF chain in front of the dongle — not the software.** MeteorRX decodes whatever reaches it; this note explains how to make sure a clean signal gets there, and how to read the clues the program already gives you.

---

## The 30‑second self‑test

Watch the **Viterbi BER** and **SNR** that MeteorRX reports, over a few passes of different elevations:

- A healthy station decodes at **BER ≈ 0.12**, with strong passes below **0.10**. Sitting at **0.16–0.17** means you are locking *right at the threshold*.
- **Compare a high overhead pass with a low one.** On a good station the overhead pass is clearly cleaner. **If elevation makes no difference** — a 90° pass is no better than a 30° pass — the limit is your own RF chain (antenna, LNA, feedline, local noise), not the satellite or the decoder. Fix the chain, not the settings.

---

## 1. Antenna

- Use a **right‑hand circularly polarised** antenna tuned for 137 MHz — a **QFH** (quadrifilar helix) or a turnstile. Wrong polarisation alone costs several dB.
- Give it a **clear view of the sky** (satellites spend most of a pass at low‑to‑medium elevation). Keep it away from metal masses and roof clutter.

## 2. LNA — the single biggest improvement

- Fit a **mast‑head 137 MHz LNA**, powered through the coax (bias‑tee), **at the antenna**, before the feedline.
- An RTL dongle has a **high noise figure** and is unforgiving without a good front‑end LNA. This is the one change that most often turns marginal passes into solid ones.
- Power it from the receiver: set `rtl_bias_tee = yes` (or the equivalent for your SDR) in `meteorrx.ini` **only if your LNA is bias‑tee powered** — never into a DC‑grounded antenna.

## 3. Feedline & filtering

- Keep the coax **short and low‑loss**; a long or lossy run throws away the signal an LNA just recovered.
- Near FM broadcast or pager transmitters, add a **137 MHz SAW / band‑pass filter** (after the LNA) to stop out‑of‑band overload. SDRplay users can also enable `sdrplay_fm_notch = yes`.

## 4. Receiver settings (`meteorrx.ini`)

- **Calibrate the frequency reference.** A generic dongle can be several kHz off at 137 MHz. If the log shows carrier offsets of **±5–15 kHz** or frequent false triggers, measure your error and set `ppm` — do not leave it at `0.0` on an uncalibrated dongle.
- **Set the gain manually** (e.g. `rtl_gain_db = 40…49`); avoid auto‑gain, which often desenses the front‑end.
- **Keep the sample rate adequate**: `rtl_sample_rate = 1200000` or higher (2.048 MS/s if the CPU allows). Lowering it to ~1.0 MS/s narrows the margin on a weak chain.
- Leave `center_mhz = 137.500` to cover both 137.100 and 137.900 in one capture.

## 5. Local noise (QRM)

- Move the dongle **away from the PC, USB3 ports, SMPS chargers and LED lighting**; use a short **USB extension** so the receiver is not pressed against a noisy laptop.
- Clip a **ferrite** on the USB and coax cables.
- A log full of `SNR −30 dB` just after a carrier is detected, or `false trigger` stops, usually points to a **noisy local environment** rather than a real pass.

## 6. Operating

- **Let an armed pass run to LOS.** A weak or low pass can take **20–30 s to lock** — MeteorRX says so in the log. Stopping early (`Stopped by user`) throws away passes that were about to lock.
- Trust the scheduler: it arms at AOS and follows Doppler automatically. Manual restarts rarely help a signal that is simply weak.

---

## Reading the signs (symptom → likely cause)

| What you see | Most likely cause | Action |
| --- | --- | --- |
| High BER (0.16–0.17) even on overhead passes | Too little C/N at the dongle | **Add an LNA**; check antenna/polarisation |
| Carrier offsets of ±5–15 kHz; many false triggers | Uncalibrated / drifting reference | Calibrate and set `ppm` |
| `SNR −30 dB` after carrier; `false trigger` stops | Local QRM / spurs | Noise hygiene; filter; relocate dongle |
| Images decode but look noisy / many bad frames | Marginal signal | LNA + filtering + gain tuning |
| Image upside‑down **and** map overlay over the wrong hemisphere | Wrong PC clock / time zone, or stale TLEs | Fix Windows clock & time zone; confirm fresh TLE download in the log; check latitude sign |
| No passes caught at all | Wrong time/scheduler, or no signal reaching the SDR | Check clock, antenna, cabling, gain |

---

## What MeteorRX gives you to diagnose

Every reception is logged and saved with the evidence you need: the **log** records carrier offset, SNR, lock hints and false triggers; each pass folder keeps the decoded images, the **`_info.json`** sidecar (Viterbi BER, frame counts, Costas offset) and the raw **`.cadu`** stream. If you are unsure, send those along with your `meteorrx.ini` and the `meteorrx.log` — they are enough to pinpoint the problem.

---

*MeteorRX — Meteor‑M LRPT receiver. Station notes for 137 MHz reception.*
