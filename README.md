# ![DitNode Hardware](docs/assets/title.svg)

**A Modular CW Communications and Training Platform — Hardware Designs**

_Source-available hardware | Open-source firmware in the companion repository_

**Developed by Robby Wideman (KJ6GCS)**

![Build | Experiment | Transmit | Share](docs/assets/tagline.svg)

---

## ![About DitNode Hardware](docs/assets/about.svg)

This is the hardware design repository for DitNode, an experimental Morse code practice and communications platform. It documents the physical assemblies, wiring, parts and hardware validation history. Firmware is maintained separately in the companion `ditnode-firmware` repository.

## ![Current Hardware Revision](docs/assets/current.svg)

**Rev 0.1 — soldered prototype | November 25, 2026**

Compatible tested firmware: `v0.5.0-alpha`, `DitNode_Integrated_Hardware_Test`, Diagnostic Revision 2.

| Component | Current selection                        |
| --------- | ---------------------------------------- |
| MCU       | 30-pin ESP32-WROOM-32 development board  |
| Board     | Full-size ElectroCookie A–J / 1–63       |
| Ethernet  | HW-243 W5500 SPI module                  |
| Audio     | Adafruit TLV320DAC3100 breakout (6309)   |
| Display   | ELEGOO SSD1306 128 × 64 I2C OLED         |
| CW input  | 3.5 mm TRS jack, straight key or paddles |

- [Complete assembly documentation and pin assignments](revisions/rev-0.1/README.md)
- [Bill of materials](revisions/rev-0.1/BOM.md)
- [Hardware validation record](revisions/rev-0.1/VALIDATION.md)

## ![Wiring and Assembly Layout](docs/assets/layout.svg)

[![Rev 0.1 wiring diagram](revisions/rev-0.1/wiring-layout.png)](revisions/rev-0.1/wiring-layout.png)

[PNG](revisions/rev-0.1/wiring-layout.png) · [Scalable SVG](revisions/rev-0.1/wiring-layout.svg)

Component-side coordinate reference, not a PCB fabrication drawing. Follow the assembly tables and verify continuity with power disconnected. Optional expansion headers are proposed, not validated.

## ![Validation Status](docs/assets/validation.svg)

Local hardware integration passed on the first soldered unit: CW inputs, wired sidetone, OLED, DAC and Ethernet DHCP/UDP startup. A second soldered unit and integrated two-node CW exchange are pending. No automatic iambic keyer or public internet CW channels have been validated in this baseline.

## ![Hardware Roadmap](docs/assets/roadmap.svg)

- [x] Rev 0.1 soldered prototype and local hardware validation.
- [ ] Assemble and validate a second unit.
- [ ] Evaluate expansion controls, power budget and enclosure.
- [ ] Develop dedicated PCB and fabrication outputs.
- [ ] Explore portable configurations and DIY kits.

These are development goals, not committed release dates. This prototype is not a finished product or RF transmitter.

## ![Licensing and Project Links](docs/assets/license.svg)

Copyright © 2026 Robby Wideman (KJ6GCS).

Original hardware design materials in `revisions/`, including assembly drawings, wiring diagrams and associated design documentation, are expressly released under the [DitNode Community Hardware License (DCHL) v1.0](LICENSE). Personal, educational and permitted community builds are allowed; commercial uses outside the license permissions require separate authorization. This is source-available hardware, not unrestricted open-source hardware. Third-party materials retain their respective licenses. Firmware licensing is separate. Project branding remains reserved; no trademark rights are granted.

- Companion firmware repository: `ditnode-firmware` (same project owner; add its verified URL when publishing).
- [Project website](https://www.kj6gcs.com)
- [YouTube](https://www.youtube.com/@kj6gcs)
- [QRZ](https://www.qrz.com/db/KJ6GCS)

Experimental hardware; no warranty. See the license for full terms. Verify electrical safety and compatibility before assembly.

**73 de KJ6GCS**
