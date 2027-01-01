# Louder-ESP32 Mini hardware changelog

Changes before rev B1 (42mm) and rev C2 (55mm) were not recorded. Rev C1 is included as the starting point for rev C2.

| Revision | Size | Power input | Based on | Files |
|---|---|---|---|---|
| B1 | 42mm | USB-C, 5V | rev B | [rev-b1-42mm](rev-b1-42mm/) |
| C1 | 55mm | USB-C PD, up to 15V (see below) | rev C | [rev-c1-55mm](rev-c1-55mm/) |
| C2 | 55mm | USB-C PD, up to 20V | rev C1 | [rev-c2-55mm](rev-c2-55mm/) |

## 2026-12: rev B1 (42mm) and rev C2 (55mm)

### Both boards

| Change | Parts | Why |
|---|---|---|
| Amplifier address resistor 10k → 15k | R1 | 10k is not one of the values TI lists. 15k selects I2C address 0x2D, the default in the firmware |
| ESD protection on the USB data lines | D2 (USBLC6-2SC6), new | D+ and D- ran unprotected from the connector to the ESP32 |
| 22Ω series resistors on the USB data lines | R35, R36, new | Recommended by Espressif |
| Copper areas for USB power at the connector | - | The connector's power pins were fed by 12 mil tracks |
| Reset capacitor 100nF → 1uF | C26 | Longer reset delay (about 10 ms), so 3.3V settles before the ESP32 starts |
| Extra 100nF on the ESP32 supply | C41, new | Decoupling next to C3 |

### Rev B1 (42mm), compared with rev B

| Front | Back |
|---|---|
| ![Rev B1 front](renders/louder-esp32-mini-b1-front.png) | ![Rev B1 back](renders/louder-esp32-mini-b1-back.png) |

**Antenna**

- ANT1 is added as a BOM-only part, as on rev C1. It is a loose part with a u.FL cable that plugs into the ESP32 module, so it has no copper or silkscreen.

**Power**

- The 3.3V regulator is now a TLV62569 buck converter (U7, L3, R37, R38) instead of the AMS1117. It runs cooler and is specified for ceramic output capacitors. Its input limit is 5.5V.
- The input tantalums are now four 100uF 10V polymer capacitors (C17, C19, C22, C31: KEMET T520B107M010ATE070) instead of six rated 6.3V. C15 and C16 are removed.
- D2 also clamps the 5V line.

**Test pads (bottom side)**

- Every unused GPIO has a pad labelled with its number: 1, 2, 4, 5, 6, 7, 10, 11, 12, 13, 18, 21, 38, 39, 40, 41, 42, 43 (TXD0), 44 (RXD0), 47, 48.
- Not brought out: 35, 36 and 37 (PSRAM), and 3, 45 and 46 (bootstrap).
- Three more ground pads. All ground pads are now square.

### Rev C2 (55mm), compared with rev C1

| Front | Back |
|---|---|
| ![Rev C2 front](renders/louder-esp32-mini-c2-front.png) | ![Rev C2 back](renders/louder-esp32-mini-c2-back.png) |

- The bulk capacitors are now 470uF 25V (C27, C34: RST470UF25V032) instead of 16V, for USB-PD at up to 20V.
- D2's supply pin is left open, because VUSB can be well above 5V.
- The ground fill was redrawn. The amplifier, PD chip, 3.3V regulator, ESP32 and USB connector grounds connect to it solidly.

### Rev C1 (55mm)

| Front | Back |
|---|---|
| ![Rev C1 front](renders/louder-esp32-mini-c1-front.png) | ![Rev C1 back](renders/louder-esp32-mini-c1-back.png) |

- Compared with rev C, the BOM adds the antenna (ANT1), GPIO test pads and solder jumpers JP1-JP3. Other changes were not recorded.
- **The bulk capacitors (C27, C34) are rated 16V, so firmware must not request more than 15V.** Rev C2 fixes this.
- The amplifier address resistor (R1) is still 10k. Rev C2 changes it to 15k for address 0x2D.

### USB-PD on rev C1 and rev C2

Rev C2 supports power adapters going up to 20V. The PD chip (HUSB238A-BB001) stays in I2C mode, with JP1-JP3 bridged. Firmware has to request any voltage above 5V.

## Ordering notes

- Gerbers are set up as a 2x5 V-cut panel. As in earlier releases, they contain the copper of one board and only the outlines of the other nine.
- Pick-and-place files list all 10 boards of the panel. Earlier releases listed a single board, so check the placement preview before ordering.
- BOM quantities are for one board.
- ANT1 is in the BOM and in the pick-and-place file, but it is a loose part and is not soldered.
- Test pads and solder jumpers listed in the BOM have no part number. Nothing is fitted there.
- Check pin 1 of D2 (B1 and C2) and U7 (B1) in the assembly preview.
