## Recording

| Item | Value |
|---|---|
| Source file | `RAW-20261116-173756.sub` (22.5 MB, MD5 `c83ed1256acfcd2065c91becf26766d5`) |
| Frequency | 315.000 MHz |
| Preset | OOK, 650 kHz bandwidth (`FuriHalSubGhzPresetOok650Async`) |
| Length | 85.1 min |
| Stopped | ~17:31 |
| Started | ~16:06 (stop time minus length) |

Clock times below are estimates (start time ± ~1 min). Recording offsets are exact.
The file name's timestamp (17:37:56) is not the start time — don't use it.

## Signals found

| # | Recording offset | Clock (approx.) | File | Duration | Strength | Notes |
|---|---|---|---|---|---|---|
| 1 | 0:42.555 | 16:06:42 | `01_t42.555s_full_3frames.sub` | 0.241 s | Strong | **Mine (own device).** Full transmission: long preamble + data, then 2 repeats. Clear "ping" when played. |
| 1a | 0:42.555 | 16:06:42 | `01a_t42.555s_frame1.sub` | 0.179 s | Strong | **Mine (own device).** First frame only: ~135 ms preamble (≈2 kHz "ping") + data. |
| 1b | 0:42.726 | 16:06:42 | `01b_t42.726s_frame2.sub` | 0.039 s | Strong | Repeat 2 — short preamble + same data. |
| 1c | 0:42.757 | 16:06:42 | `01c_t42.757s_frame3.sub` | 0.039 s | Strong | Repeat 3 — short preamble + same data. |
| 4 | 6:28.77 | 16:12:28 | `04_t6m28s.sub` | 0.565 s | Weak | Same preamble pattern as #1; code repeats inside. |
| 2 | 59:46.03 | 17:05:46 | `02_t59m46s_held_2.6s.sub` | 2.643 s | Strong | **Likely target.** Repeating bursts, like a held button. Different timing from #1 (pulses ~350–370 µs) — a different device. |
| 3 | 60:37.08 | 17:06:37 | `03_t60m37s_weak.sub` | 0.333 s | Weak | **Possible target** (~5 pm), but only a faint match to #1's preamble pattern — could be own device. |
| 5 | 84:54.04 | 17:30:54 | `05_t84m54s.sub` | 0.180 s | Weak | Same preamble pattern as #1; just before recording stopped. |

No transmissions found 16:13–17:05 or 17:07–17:30.

## Target vs. own device

- **Own device:** #1 (16:06:42, own test). #4 and #5 share #1's preamble pattern, so probably also own device.
- **Likely target:** #2 (17:05:46) — the only strong signal with a different timing pattern. #3 (17:06:37) is possible but uncertain.

## Signal #1 fingerprint (own device)

- Preamble: alternating ~277 µs on / ~216 µs off (≈2 kHz tone — the "ping")
- Data: two pulse widths, ~150 µs and ~300 µs
- Structure: frame 1 has a long ~135 ms preamble; repeats have a short one; ~32 ms silence after the burst

## File locations

- Mac: `~/Downloads/flipper-backup/extracted/`
- Flipper: `/ext/subghz/extracted/` (Sub-GHz → Saved → extracted) — all 8 files copied and MD5-verified
- Google Drive: `https://drive.google.com/drive/folders/1imviaWfk4_cd1HIK9oDksBZkDVaNUNQZ`
