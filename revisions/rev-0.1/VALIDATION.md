# Rev 0.1 — Hardware validation record

**Date:** November 25, 2026  
**Baseline:** v0.5.0-alpha / Diagnostic Revision 2  
**Scope:** First soldered integrated unit

This is a summary of the archived hardware validation record, not a raw serial capture or new test.

| Test | Result |
| --- | --- |
| I2C device detection | Pass: DAC 0x18, OLED 0x3C |
| DAC configuration and I2S initialization | Pass |
| Headphone sidetone | Clean local tone reported; 600 Hz configured, not independently measured |
| Straight key, dit, dah, simultaneous paddles | Pass, raw key-state behavior |
| Input idle levels | Both HIGH |
| OLED status display | Pass |
| Ethernet link, DHCP and UDP listener | Pass, UDP port 7373 |
| Second integrated soldered unit | Pending |
| Integrated peer discovery and two-node CW exchange | Pending |
| Automatic iambic timing | Not implemented in baseline |
| Long-duration stability and measured latency | Not formally tested |

## Corrections made during bring-up

- DAC reset moved from J5 to B5 (GPIO4).
- DIN, WSEL and BCK moved to B58, B59 and B60 respectively, across the board's isolated center divider from their mistaken locations.
- Continuity verified with power disconnected before retesting.

See [assembly documentation](README.md) for exact endpoints, checklist, firmware parameters and representative serial excerpt. Preserve the exact successful firmware and full serial capture separately when available; neither is reproduced here.
