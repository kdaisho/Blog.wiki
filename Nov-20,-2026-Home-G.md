## Recommended settings for garage doors
### Modulation AM650
This is wider, more forgiving of being slightly off the exact frequency. it'll still catch a signal that's a few hundred kHz off-center.
The cost is that it lets in more background noise, which is exactly why these RAW files are full of random pulses.
Narrower (270 kHz) gives a cleaner capture with less noise and better sensitivity to a weak signal, but you have to be tuned more precisely — a signal offset by more than ~135 kHz starts falling outside the passband.

### What are typical garage door frequencies in Canada/North America?

In North America (and Canada follows the same ISED/FCC allocations), garage and gate remotes cluster in the 300–400 MHz range — not the 433.92 MHz that's standard in Europe. The common ones:
┌────────────┬───────────────────────────────────────────────────┐
│ Frequency  │ Typical users                                     │
├────────────┼───────────────────────────────────────────────────┤
│ 300 MHz    │ Older Linear, some Stanley                        │
├────────────┼───────────────────────────────────────────────────┤
│ 310 MHz    │ LiftMaster/Chamberlain, Genie (modern)            │
├────────────┼───────────────────────────────────────────────────┤
│ 315 MHz    │ Very common — LiftMaster/Chamberlain, Genie, many │
│            │ gates, general remotes                            │
├────────────┼───────────────────────────────────────────────────┤
│ 318 MHz    │ Older Linear, Multi-Code, Stanley                 │
├────────────┼───────────────────────────────────────────────────┤
│ 390 MHz    │ LiftMaster/Chamberlain (classic) — this is your   │
│            │ 2025 capture                                      │
├────────────┼───────────────────────────────────────────────────┤
│ 433.92 MHz │ Less common in NA; some imported/European-design  │
│            │ units and newer systems                           │
└────────────┴───────────────────────────────────────────────────┘

A few practical notes:
- LiftMaster/Chamberlain is the big player and historically used 390 MHz, later 315 MHz. Modern Security+ 2.0 units are tri-band--they transmit on 310, 315, and 390 MHz together (and use FSK, as we discussed). So if you're capturing a newer LiftMaster, you may see it on any of those three.
- Genie commonly uses 315 MHz (and 390 MHz on older models).
- 433.92 MHz does show up in North America on some newer or imported openers, so it's worth a check if 300–400 MHz comes up empty — but it's the exception here, not the rule.

### Glossary
- **OOK**: **On-Off Keying**--keying by turning the carrier **on/off**. Common for garage, even for some car fobs (my Subaru is OOK)
- **FSK**: **Frequency-Shift Keying**--keying by **shifting the frequency** between two values

## Tested frequencies (Nov 20, 2026)

- 434.775 MHz--nothing was captured--this is not the one for the garage
- 303.875 MHz--nothing was captured--this is not the one for the garage

## Non tested frequencies
- 433.419 MHz
- 317.999 MHz (Probablly, a car fob)
