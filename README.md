# ESP32 Audio Docks and Louder ESP

<a href="https://lectronz.com/stores/sonocotta" alt="I sell on Lectronz"><img src="https://lectronz-images.b-cdn.net/static/badges/i-sell-on-lectronz-medium.png" /></a><a href="https://www.tindie.com/stores/sonocotta/?ref=offsite_badges&utm_source=sellers_andrey-malyshenko&utm_medium=badges&utm_campaign=badge_medium"><img src="https://static.tindie.com/badges/tindie-mediums.png" alt="I sell on Tindie" width="150" height="78"></a><a class="logo" href="https://www.elecrow.com/store/Sonocotta" title="I sell at Elecrow"><img src="https://www.elecrow.com/media/logo/stores/1/ELECROW_LOGO.png" alt="elecrow logo" height="78" style="max-width: none;"></a>

[![Dev Chat](https://img.shields.io/discord/1233306441469657140?logo=discord&label=discord&style=flat-square)](https://discord.gg/PtnaAaQMpS)

ESP32 Audio Docks is a range of development boards (earlier docks) that allow you to develop Audio solutions based on ESP32 chips. These were created to make Audio development entry as easy and inexpensive as possible. 

<details>
  <summary>First generation docks</summary>
  
![image](https://user-images.githubusercontent.com/5459747/225271619-35ba0f99-fdd1-496b-b305-26e397df4460.png)

</details>

| **HiFi-ESP32** | **HiFi-ESP32-Plus** |
|---|---|
| <img width="1378" height="887" alt="image" src="https://github.com/user-attachments/assets/aa11ab7f-bea6-4eb4-bd88-5acc506fdeae" /> | <img width="1300" height="874" alt="image" src="https://github.com/user-attachments/assets/85233e6e-3fd1-41f3-a849-2aab72f074fa" /> |
| **Loud-ESP32** | **Loud-ESP32-Plus**
|  <img width="1144" height="865" alt="image" src="https://github.com/user-attachments/assets/aa1b6f87-355b-4cab-ac37-16149af80012" /> | <img width="1168" height="849" alt="image" src="https://github.com/user-attachments/assets/e3be3e40-4989-4310-842f-8709e21af504" />
| **Louder-ESP32** | **Louder-ESP32-Plus** |
| <img width="1247" height="886" alt="image" src="https://github.com/user-attachments/assets/95c3c09d-e223-4a48-a39f-49aef12fbac7" /> | <img width="1249" height="842" alt="image" src="https://github.com/user-attachments/assets/06745d0b-ee1d-48fb-9883-347d742ff5f1" />
| **Louder-ESP32-mini** | **Louder-ESP32-Pro** |
| <img width="1422" height="998" alt="image" src="https://github.com/user-attachments/assets/bf0bdc60-7698-44f8-8f30-2a007b1d85d6" /> | <img width="1629" height="1049" alt="image" src="https://github.com/user-attachments/assets/7366dac2-5ac5-4e68-a655-c06f550b26c5" /> |
| **Amped-ESP32** | **Amped-ESP32-Plus** | 
| <img width="1300" height="903" alt="image" src="https://github.com/user-attachments/assets/625801a1-a66e-4ef8-ab90-5508d6f662cd" /> | <img width="1097" height="794" alt="image" src="https://github.com/user-attachments/assets/2c334973-66e3-47f7-860d-f835607408c0" />
| **HiFi-ESP32-Input** (prototype) | |
| <img width="1178" height="842" alt="image" src="https://github.com/user-attachments/assets/ef581224-92eb-4534-8835-e34357522360" /> | |

⚠️ _Looking for Esparagus boards? Check out sister repository: [Esapragus Media Center](https://github.com/sonocotta/esparagus-media-center/)_

## Table of Contents

- [ESP32 Audio Docks and Louder ESP](#esp32-audio-docks-and-louder-esp)
  - [Table of Contents](#table-of-contents)
  - [Motivation](#motivation)
  - [HiFi-ESP32 and Hifi-ESP32-Plus](#hifi-esp32-and-hifi-esp32-plus)
  - [HiFi-ESP32-Input](#hifi-esp32-input)
  - [Loud-ESP32 and Loud-ESP32-Plus](#loud-esp32-and-loud-esp32-plus)
  - [Louder-ESP32 and Louder-ESP32 Plus](#louder-esp32-and-louder-esp32-plus)
  - [Louder-ESP32 Mini](#louder-esp32-mini)
  - [Louder-ESP32 Pro](#louder-esp32-pro)
    - [Recommended power adapter](#recommended-power-adapter)
    - [New revision (rev F): USB-PD voltage control](#new-revision-rev-f-usb-pd-voltage-control)
  - [Amped-ESP32 and Amped-ESP32-Plus](#amped-esp32-and-amped-esp32-plus)
    - [TPA3110 vs TAP3118 designs](#tpa3110-vs-tap3118-designs)
  - [Features](#features)
    - [Onboard PSRAM](#onboard-psram)
  - [Which chip: ESP32 or ESP32-S3?](#which-chip-esp32-or-esp32-s3)
  - [Boards Pinout](#boards-pinout)
    - [Legacy boards](#legacy-boards)
    - [HiFi-ESP32 and Amped-ESP32](#hifi-esp32-and-amped-esp32)
    - [Amped-ESP32-Plus](#amped-esp32-plus)
    - [HiFi-ESP32 Plus and Amped-ESP32 Plus](#hifi-esp32-plus-and-amped-esp32-plus)
    - [HiFi-ESP32-Input](#hifi-esp32-input-1)
    - [Loud-ESP32](#loud-esp32)
    - [Loud-ESP32-Plus](#loud-esp32-plus)
    - [Louder-ESP32 and Louder-ESP32-Plus](#louder-esp32-and-louder-esp32-plus-1)
    - [Ethernet (all boards)](#ethernet-all-boards)
    - [Optional peripheral (all boards)](#optional-peripheral-all-boards)
    - [Fan (optional on Louder-ESP32-Pro boards)](#fan-optional-on-louder-esp32-pro-boards)
    - [Mic header](#mic-header)
    - [TFT and Fan header (Louder-ESP32 Pro boards)](#tft-and-fan-header-louder-esp32-pro-boards)
  - [Which software is right for me](#which-software-is-right-for-me)
  - [Software samples](#software-samples)
    - [Platformio IDE](#platformio-ide)
    - [Arduino IDE](#arduino-ide)
  - [Using ESP32 Audio Boards with the Home Assistant](#using-esp32-audio-boards-with-the-home-assistant)
    - [Configuring Home Assistant](#configuring-home-assistant)
    - [Home Assistant: LMS or Airplay](#home-assistant-lms-or-airplay)
      - [Native HA integration](#native-ha-integration)
      - [Integrate into Music Assistant directly](#integrate-into-music-assistant-directly)
    - [Home Assistant: ESPHome way](#home-assistant-esphome-way)
      - [Install steps](#install-steps)
    - [PCM5122 DSP capabilities (HiFi-ESP32 Plus \& Amped-ESP32 Plus)](#pcm5122-dsp-capabilities-hifi-esp32-plus--amped-esp32-plus)
    - [Home Assistant: Snapcast](#home-assistant-snapcast)
    - [Home Assistant: HiFi-ESP32-Input as a Sendspin source](#home-assistant-hifi-esp32-input-as-a-sendspin-source)
      - [Setup](#setup)
  - [Squeezelite-ESP32](#squeezelite-esp32)
    - [How to flash and configure](#how-to-flash-and-configure)
    - [Ethernet configuration](#ethernet-configuration)
    - [Squeezelite-esp32 reboots and connection drops](#squeezelite-esp32-reboots-and-connection-drops)
  - [AirPlay 1 & 2](#airplay-1--2)
    - [TAS58xx DSP: full parametric EQ and crossover control](#tas58xx-dsp-full-parametric-eq-and-crossover-control)
    - [How to Get Started](#how-to-get-started)
  - [Other smart home options](#other-smart-home-options)
    - [Building Tasmota with I2S support](#building-tasmota-with-i2s-support)
    - [Connect to the MQTT broker](#connect-to-the-mqtt-broker)
    - [Connect Louder-ESP32 to the MQTT broker](#connect-louder-esp32-to-the-mqtt-broker)
    - [Testing audio playback with MQTT controls](#testing-audio-playback-with-mqtt-controls)
  - [Standalone Snapclient](#standalone-snapclient)
    - [Snapclient benefits](#snapclient-benefits)
  - [Flashing ESP32-S3](#flashing-esp32-s3)
  - [Hardware](#hardware)
    - [ESP Audio Solo](#esp-audio-solo)
    - [ESP Audio Duo](#esp-audio-duo)
    - [HiFi-ESP](#hifi-esp)
    - [Louder ESP](#louder-esp)
    - [HiFi-ESP32](#hifi-esp32)
    - [Loud-ESP32](#loud-esp32-1)
    - [Amped-ESP32](#amped-esp32)
    - [Amped-ESP32 with TPA3118/TPA3128 amp](#amped-esp32-with-tpa3118tpa3128-amp)
    - [Louder-ESP32](#louder-esp32)
    - [Optional SPI Ethernet module](#optional-spi-ethernet-module)
    - [BTL and PBTL mode (Louder and Amped boards)](#btl-and-pbtl-mode-louder-and-amped-boards)
      - [Power figures (comparison of BTL and PBTL modes)](#power-figures-comparison-of-btl-and-pbtl-modes)
      - [Louder-ESP32 and Louder-ESP32-Plus (recent revisions)](#louder-esp32-and-louder-esp32-plus-recent-revisions)
      - [Amped TPA3110 Amp](#amped-tpa3110-amp)
      - [Amped TPA3128 Amp](#amped-tpa3128-amp)
      - [Louder TAS5805M DAC](#louder-tas5805m-dac)
    - [TAS5805M DSP capabilities](#tas5805m-dsp-capabilities)
    - [Louder-ESP32 and Amped-ESP32 power considerations](#louder-esp32-and-amped-esp32-power-considerations)
      - [Connector specs](#connector-specs)
      - [Recommended models](#recommended-models)
      - [Efficiency](#efficiency)
    - [Speakers selection](#speakers-selection)
    - [OLED screen](#oled-screen)
      - [OLED models](#oled-models)
      - [Software side](#software-side)
    - [TFT screen](#tft-screen)
    - [Case](#case)
    - [Parametric OpenSCAD desktop case](#parametric-openscad-desktop-case)
    - [Louder-ESP32 Pro case](#louder-esp32-pro-case)
    - [Louder-ESP32 Mini shell](#louder-esp32-mini-shell)
    - [Louder-ESP32 Mini Speakers Compatibility](#louder-esp32-mini-speakers-compatibility)
    - [Louder-ESP32 Mini USB-PD note](#louder-esp32-mini-usb-pd-note)
  - [Community projects](#community-projects)
  - [Where to buy](#where-to-buy)
  - [Errata](#errata)

## Motivation

I spent the last few years developing different solutions based on ESP devices. It all started with ESP8266, where CPU power is not really sufficient to do real-time decoding, so you're limited to a rather simple ding-dong business. Then ESP32 came, bringing two much more capable cores, so you have a powerhouse to handle communication and decoding at the same time. Perhaps most importantly, it also came with SPIRAM, so you can do decent buffering (essential for streamed content). Now, new ESP32 C-Series and S-Series chips are entering the market, and their potential is mostly unrealized as of today.

I created those docks and subsequently development boards to be able to quickly prototype for the whole range of ESP8266 and ESP32 chips, starting with the simplest finger-sized toys and going all the way up to full-sized speakers.

## HiFi-ESP32 and Hifi-ESP32-Plus

The **HiFi-ESP32** is a first-in-line product that uses the legendary PCM5100 series DAC with supreme audio quality. It exposes line-level output that you can plug into a stereo amplifier. Analog power comes through an Ultra-low-noise LDO, making sure no interference from the MCU comes through to your speakers. Spend as much as you need on the external amp to deliver the sound you like (personally, I prefer late 80's audio gear).

| **HiFi-ESP32** | **HiFi-ESP32-Plus** |
|---|---|
| <img width="3644" height="2461" alt="image" src="https://github.com/user-attachments/assets/d082c6e7-688b-4f92-97a0-f747006fbccd" /> | <img width="3003" height="2144" alt="image" src="https://github.com/user-attachments/assets/64a7b96f-d0c1-4572-9fd7-8407753628cf" />

The **HiFi-ESP32 Plus** represents the next evolution of the board, featuring the advanced PCM5122 DAC with built-in DSP capabilities. This board maintains the same audio quality as the original HiFi-ESP32 while adding powerful digital signal processing features, including parametric EQ (6 BQs per channel), DRC, and crossover functionality (with output to downstream DAC). The PCM5122's flexible DSP engine can be configured for various audio enhancement scenarios, making it ideal for projects requiring sound tuning (why would you not)

**Key Features:**

- [PCM5122](https://www.ti.com/lit/ds/symlink/pcm5122.pdf) DAC with integrated DSP
- Parametric EQ and crossover capabilities (for cascading DACs)
- Digital volume control (avoids loss of resolution compared to software volume)
- Advanced audio processing features (DRC)
- Same form factor and connectivity as HiFi-ESP32

**Where to buy:**

- HiFi-ESP32 at [Lectronz](https://lectronz.com/products/hifi-esp32), [Elecrow](https://www.elecrow.com/hifi-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32/)
- HiFi-ESP32-Plus at [Lectronz](https://lectronz.com/products/hifi-esp32-plus), [Elecrow](https://www.elecrow.com/hifi-esp32-plus.html), and [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32-plus/)

## HiFi-ESP32-Input

> ⚠️ **First prototype.** This board is experimental. It has been bench-tested
> end to end, but expect rough edges: the pinout, the firmware packages and the
> name itself may still change. The first run is listed on
> [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32-input/) for beta testers, and
> these boards ship without the IR receiver that production boards carry.

Every other board in this range turns a network stream into sound. **HiFi-ESP32-Input**
goes the other way: it turns sound into a network stream. It is the HiFi-ESP32-Plus
design with the [PCM5122](https://www.ti.com/product/PCM5122) DAC swapped for a
[PCM1863](https://www.ti.com/product/PCM1863) stereo ADC, so instead of feeding an
amplifier it feeds Music Assistant.

That makes the analog things you already own — a turntable, a CD player, a tape deck,
the headphone jack on a TV — into sources the rest of your multi-room system can play.
The board shows up in Music Assistant as an input, and you route it to whichever player
or group should play it.

| **HiFi-ESP32-Input** |
|---|
| <img width="1178" height="842" alt="image" src="https://github.com/user-attachments/assets/b5e91464-fe7e-41a1-b7a0-c67eace2cbea" /> |

**What is different from HiFi-ESP32-Plus:**

- [PCM1863](https://www.ti.com/product/PCM1863) stereo ADC in place of the PCM5122 DAC —
  the I2C and I2S wiring is the same, but the data line runs the other way
- Two coax sockets (left and right) carrying one analog stereo pair, alongside the
  3.5 mm minijack. These are line-level analog inputs, not S/PDIF. Either pair can be
  selected while the board is running.
- ESP32-S3 only (no classic ESP32 variant)

**Key Features:**

- 110 dB SNR (A-weighted, differential), the higher-performance half of the PCM186x family
- 2.1 V RMS full scale on the single-ended inputs this board uses
- 24-bit stereo capture; the firmware runs it at 48 kHz in 32-bit I2S slots
- Analog input mux switched from the device page — no reflash to change socket
- Programmable gain amplifier, −12 dB to +40 dB in 0.5 dB steps
- Same form factor and the same headers as the rest of the HiFi-ESP32 line: a 30-pin FPC
  connector for an OLED display, a header for a W5500 Ethernet module, a 3-pin connector for
  an RGB LED and a footprint for the IR receiver. The RGB LED is a connector only — no LED is
  fitted on the board — and the IR receiver, standard on production boards, is left off the
  beta run to keep the prototype batch cheap.
- Ships as a [Sendspin](#sendspin) *source*, so it appears in Music Assistant next to
  the players

**Firmware:** [`firmware/esphome/11-hifi-esp32-input/`](/firmware/esphome/11-hifi-esp32-input/),
or flash it from the browser on the [web installer](https://sonocotta.github.io/esp32-audio-dock/).
Needs ESPHome 2026.11.0 or later for the Sendspin source role — a release that is still in beta at
the time of writing, so builds use the ESPHome beta channel. The `pcm1863` driver is not in a release
either; it is under review as
[esphome/esphome#22794](https://github.com/esphome/esphome/pull/22794) (with documentation in
[esphome/esphome.io#8145](https://github.com/esphome/esphome.io/pull/8145)), and the firmware pulls it
straight from that pull request until it ships.

**Hardware:** [`hardware/11-hifi-esp32-input/`](/hardware/11-hifi-esp32-input/) — rev A
schematic, PCB, BOM, gerbers and 3D model.

**Planned next (subject to change):** a digital input — S/PDIF over coaxial. Note that the two coax
sockets on the board today are *analog* line inputs; a digital one is a different thing entirely and
needs its own receiver front end rather than the PCM1863's analog mux, so it may well end up as a
separate board instead of a revision of this one.

> 💬 **Would you use a digital-input variant?** That decision is still open, and feedback is what will
> settle it. Tell me what you would plug into it — a CD transport, a TV, a streamer — and whether
> coaxial alone is enough or optical matters too. Open an [issue](https://github.com/sonocotta/esp32-audio-dock/issues)
> or say so on [Discord](https://discord.gg/PtnaAaQMpS).

**Availability:** the first run is on [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32-input/).
These boards are going to beta testers to gather feedback before the next batch is made, so the
design can still change in response to what comes back.

## Loud-ESP32 and Loud-ESP32-Plus

The **Loud-ESP32** uses a dual MAX98357 HiFi DAC with a built-in highly efficient D-class amp to deliver 3 to 5W of music power directly to your speakers. It is not too loud, but also very simple to use and fun to play with. When DAC is not in use, it goes into shutdown mode, making sure no hissing will keep you up at night. It powers from a standard USB-C power source, like a phone charger, etc.

| **Loud-ESP32** | **Loud-ESP32-Plus** |
|---|---|
| <img width="1443" height="1010" alt="image" src="https://github.com/user-attachments/assets/b6f2c2b7-c261-475a-8f22-c3fec4cec834" /> | <img width="1558" height="1154" alt="image" src="https://github.com/user-attachments/assets/4db9c620-bad8-4b72-b07a-69f18b183cc1" />

The **Loud-ESP32-Plus** model hires a much more powerful [Infineon MA12070P](https://www.infineon.com/part/MA12070P) DAC with up to 60W per channel. Due to the D-class amp, they are highly efficient yet high-quality audio streamers. It lacks DSP features, but has the most raw horsepower across the line. It is in beta testing, and I'm still trying to fix minor issues with the DAC driver.

**Where to buy:**

- Loud-ESP32 at [Lectronz](https://lectronz.com/products/loud-esp32), [Elecrow](https://www.elecrow.com/loud-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/loud-esp32/)
- Loud-ESP32-Plus at [Lectronz](https://lectronz.com/products/loud-esp32-plus), Elecrow (coming soon), and [Tindie](https://www.tindie.com/products/sonocotta/loud-esp32-plus/)

## Louder-ESP32 and Louder-ESP32 Plus

The **Louder-ESP32** is a top-of-the-range model that uses a modern, highly capable TAS5805M DAC and is aimed at being paired with medium-to-large speaker systems. With 25W per channel stereo output, it packs a punch and can easily enliven living quarters or dorm rooms. It is highly efficient, but much more demanding for power when cranked; therefore, it also uses an external power adapter using a standard  jack. This DAC has a built-in DSP, so you can have a lot of fun with complex EQ, soft-clipping, DRC compression, and AGL tools, among other things.

| **Louder-ESP32** | **Louder-ESP32-Plus** |
|---|---|
| <img width="2801" height="2105" alt="image" src="https://github.com/user-attachments/assets/4cfc5cd6-07bc-472d-95d2-36777389efe5" /> | <img width="1860" height="1191" alt="image" src="https://github.com/user-attachments/assets/e2ce7558-e090-4ede-96b5-b187af0bfad4" />

The **Louder-ESP32-Plus** upgrades the DAC to the TAS5825M model, which is more efficient (and therefore more powerful) and more capable. It introduces advanced DSP features that are not available on the base model, as it has a much more powerful DSP processor.

- TAS5825M DAC with integrated DSP
- Digital volume control (avoids loss of resolution compared to software volume)
- Gain digital control
- Parametric EQ (15xBQ), 128-tap FIR, 3-band DRC, AGL
- Advanced DSP: Smart Excursion, Smart Thermal, Smart Bass, SmartEQ

**Where to buy:**

- Louder-ESP32 at [Lectronz](https://lectronz.com/products/louder-esp32), [Elecrow](https://www.elecrow.com/louder-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32/)
- Louder-ESP32-Plus at [Lectronz](https://lectronz.com/products/louder-esp32-plus), [Elecrow](https://www.elecrow.com/louder-esp32-plus.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32-plus/)

## Louder-ESP32 Mini

**Louder-ESP32-mini** is a compact and stripped-down version of the Louder-ESP32, which would replace the standard speaker terminal on your old speakers, turning them into a Hi-Fi audio solution for your smart home.

It comes in two sizes that are most common among off-the-shelf speakers: 42x42mm (small speakers typically) and 52x52mm (for larger models).

Louder-ESP32-mini is equipped with a high-quality TAS5805M DAC with powerful DSP features, allowing audio tuning to turn small speakers into high-quality audio streamers. Onboard ESP32-S3 with 8MB PSRAM is there to ensure enough horsepower for solid streaming capabilities.

It is designed to be as affordable as it can be, so more speakers can avoid landfills and be an integral part of smart homes instead. It uses minimal (if any) extra peripherals, and it requires no soldering to operate. The part choice was carefully done to make it production-friendly and affordable for everyone

| Front | Back |
|---|---|
| <img width="1202" height="880" alt="image" src="https://github.com/user-attachments/assets/e8b126eb-b302-4bbc-b08b-134d6727ec22" /> | <img width="1155" height="920" alt="image" src="https://github.com/user-attachments/assets/34120e2b-6f47-4bf4-aa47-cffb0ad6e706" />

**Where to buy:**

- Louder-ESP32-Mini at [Lectronz](https://lectronz.com/products/louder-esp32-mini), [Elecrow](https://www.elecrow.com/louder-esp32-mini.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32-mini/)

## Louder-ESP32 Pro

On the other side of the scale, Louder-ESP32-Pro is a feature-packed version of the Louder-ESP32-Plus, which hosts most of the optional extras as standard, adds support for color TFT screens, and, perhaps most importantly, adds an industrial-grade heat release solution for reliable heavy-duty operation.

It comes in Raspberry Pi 5 shape with the most important component placed to follow the original heat release pattern. This allows the use of Raspberry Pi aluminum radiators, including those with soft-controlled fan connectors, that can be driven through Louder-ESP32-Pro software when operating in hot conditions.

Louder-ESP32-Pro is equipped with a high-quality TAS5825M DAC with powerful DSP features, allowing audio tuning to turn your speakers into high-quality audio streamers, big or small likewise. Onboard ESP32-S3 with 8MB PSRAM is there to ensure enough horsepower for solid streaming capabilities.

<img width="1316" height="1171" alt="image" src="https://github.com/user-attachments/assets/e610f382-cf8a-4cfd-a7d8-97774dcc7654" />

**Where to buy:**

- Louder-ESP32-Pro at [Lectronz](https://lectronz.com/products/louder-esp32-pro), [Elecrow](https://www.elecrow.com/louder-esp32-pro.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32-pro/)

### Recommended power adapter

Louder-ESP32-Pro is designed to be powered from a USB-C power source, so powering it is as easy as plugging in a standard laptop power charger. It can accept a wide range of voltages, but for maximum performance, a 20V 3.25A 65W power adapter is recommended. This will ensure that the board can deliver its full audio output capabilities without power limitations.

|  Model | Image |
|---|---|
| [20V 3.25A 65W AC Laptop Power adapter Charger](https://pl.aliexpress.com/item/1005007070762655.html) | <img width="960" height="960" alt="image" src="https://github.com/user-attachments/assets/5eb26e50-d68c-425d-b89a-2ebeef7f8cf7" />

It will also work from Quick-charge power adapters (9V, 12V) that support USB-PD protocol, and even bare USB-C power sources, but the maximum output will be limited to the power adapter's capabilities.

### New revision (rev F): USB-PD voltage control

> 🧪 **Rev F is being tested now and is not available to buy yet.** Once it passes all tests, all new stock will be rev F only.

Rev F replaces the CH224K USB-PD trigger chip with the CH224Q, which is also connected to the ESP32-S3 over I2C. The board still requests 20V on its own at power-on, as before. What's new is that the firmware can talk to the chip, so from Home Assistant you can:

- see which voltages and currents your power adapter offers
- see the voltage in use and the maximum current available at that voltage
- choose the supply voltage: 5V, 9V, 12V, 15V or 20V. Your choice is saved and requested again after a power cycle

If the adapter does not offer the voltage you choose, the chip uses the next lower one that it does offer.

**Firmware:** the [ESPHome configs](/firmware/esphome/10-louder-esp32-pro/) are the same for all revisions and need ESPHome 2026.12.0 or later. Rev E and earlier have no I2C connection to the USB-PD chip, so the USB-PD entities stay empty there and everything else works as usual. The `ch224q` driver is not in an ESPHome release yet. It is under review as [esphome/esphome#25209](https://github.com/esphome/esphome/pull/25209), and the configs pull it straight from that pull request until it ships.

**Hardware:** [`hardware/10-louder-esp32-pro/rev-f/`](/hardware/10-louder-esp32-pro/rev-f/) — schematic, PCB, BOM, gerbers and 3D model.

## Amped-ESP32 and Amped-ESP32-Plus

The PCM5100 HiFi DAC is combined with a highly efficient TPA31-series D-class amplifier. It brings all the best from the HiFi model and adds an onboard amp to form a complete solution that can be paired with speakers. Compared to the Louder models, it has similar power capabilities, but it is much simpler to use since it only needs a valid I2S signal to operate, so a simple book example code will do it. It adds line-out, so you have a chance to switch betwwen built-in amp and external, if you need to. 

| **Amped-ESP32** | **Amped-ESP32-Plus** |
|---|---|
| <img width="1983" height="1286" alt="image" src="https://github.com/user-attachments/assets/c041834a-6996-4180-b355-14eb599ecf69" /> | <img width="1686" height="1133" alt="image" src="https://github.com/user-attachments/assets/5d8d0b55-e65c-4329-b8ea-e371ff88d784" />


Building upon the success of the Amped-ESP32, the **Amped-ESP32 Plus** combines the powerful PCM5122 DAC with the same TPA31-series amplifier. This board offers the same DSP capabilities as the HiFi-ESP32-Plus while providing built-in amplification for direct speaker connection. The PCM5122's DSP features will enable advanced audio processing, including speaker correction, room EQ, and other enhancements.

**Features:**

- [PCM5122](https://www.ti.com/lit/ds/symlink/pcm5122.pdf) DAC with integrated DSP + TPA3110/TPA3118 D-class amplifier
- Digital EQ and dynamic range processing
- Same power output as Amped-ESP32 with enhanced audio quality

⚠️ A batch of rev D0/E0 boards with the TPA3118 amp, shipped in Oct 2026, was assembled with the wrong DAC output filter capacitors, which causes muffled sound. See [errata: Amped-ESP32-Plus muffled sound caused by wrong DAC output filter capacitors](/errata/amped-esp32-plus-dac-filter-caps.md) for how to check your board and fix it.

**Where to buy:**

- Amped-ESP32 at [Lectronz](https://lectronz.com/products/amped-esp32), [Elecrow](https://www.elecrow.com/amped-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/amped-esp32/)
- Amped-ESP32-Plus at [Lectronz](https://lectronz.com/products/amped-esp32-plus), [Elecrow](https://www.elecrow.com/amped-esp32-plus.html), and [Tindie](https://www.tindie.com/products/sonocotta/amped-esp32-plus/)

### TPA3110 vs TAP3118 designs

Recently, all Amped boards were migrated to use the new [TPA3118](https://www.ti.com/product/TPA3118D2) amp. Benefits that the new TPA3118 amp brings:

- It is more efficient (about half the heat with the same output power, compared to TPA3110), so the board can sustain higher power for longer
- It has a true MUTE pin that can be connected to the GPIO and shut down the output driver when no audio is playing
- It can be powered from a 5V source, so if you're not looking for maximum power, you can use a USB-C power adapter alone
- Being a newer design, it has better audio quality. I can't hear it, but people say it sounds better

## Features

<details>
  <summary>First generation docks</summary>

| ESP Audio Solo | ESP Audio Duo | Hifi ESP | Louder ESP |
|---|---|---|---|
| ![image](https://user-images.githubusercontent.com/5459747/225271839-3844b043-f3f4-4cb1-8a11-72c4f02aedce.png) | ![image](https://user-images.githubusercontent.com/5459747/225271977-fd333283-66f0-448f-b748-e0ac94e25680.png) | ![image](https://user-images.githubusercontent.com/5459747/225272052-c36d5b87-1b9a-439c-be69-94077135e72a.png) | ![image](https://user-images.githubusercontent.com/5459747/225272110-9433ff86-8912-47c5-a9f2-12bd7a0fe5a0.png) |
| ESP8266, ESP32C3, ESP32S2 Mini modules | ESP32 Mini Module | ESP32 Mini Module | ESP32 Mini Module |
| Single I2S DAC ([MAX98357](https://www.analog.com/en/products/max98357a.html)) with built in D-Class amp | Dual I2S DAC ([MAX98357](https://www.analog.com/en/products/max98357a.html)) with built in D-Class amp | [PCM5100A](https://www.ti.com/product/PCM5100A) 32bit Stereo DAC  -100 dB typical noise level | Stereo I2S DAC ([TAS5805M](https://www.ti.com/product/TAS5805M)) with   built in D-Class amp |
| 3W | 2x 3W | Non-amplified stereo output | 2x 32W (4Ω, 1% THD+N) |
| 1.5W | 2x 1.5W | Non-amplified stereo output | 2x 22W (8Ω, 1% THD+N) |
|  | 8MB PSRAM (4MB usable) | 8MB PSRAM (4MB usable) | 8MB PSRAM (4MB usable) |
| WiFi (ESP8266, ESP32S2)  WiFi + BT5.0 (ESP32C3) | WiFi + BT4.2 + BLE | WiFi + BT4.2 + BLE | WiFi + BT4.2 + BLE  Ethernet |

</details>

|  | HiFi-ESP32 | HiFi-ESP32 Plus | Loud-ESP32 | Loud-ESP32-Plus | Louder-ESP32 | Louder-ESP32 Mini | Louder-ESP32 Plus | Louder-ESP32 Pro | Amped-ESP32 | Amped-ESP32 Plus |
|---|---|---|---|---|---|---|---|---|---|---|
| Image (ESP32) | <img width="1271" height="854" alt="image" src="https://github.com/user-attachments/assets/fa57efc4-1d78-4dc3-b021-2f66f417f138" /> | <img width="3003" height="2144" alt="image" src="https://github.com/user-attachments/assets/cc046fcf-fbb1-49d1-90b3-b66f86775c52" /> | <img width="1226" height="866" alt="image" src="https://github.com/user-attachments/assets/c778a9f8-0bf0-46a7-b0a1-5f5581574f59" /> | <img width="1558" height="1154" alt="image" src="https://github.com/user-attachments/assets/b1525874-319c-41d9-a354-8419b3df76ec" /> | <img width="1560" height="1093" alt="image" src="https://github.com/user-attachments/assets/44809566-6eaf-4567-ae04-70904f7ea173" /> | n/a | <img width="1555" height="1045" alt="image" src="https://github.com/user-attachments/assets/ee5ed334-b355-4fd9-ad94-a2edeaef927a" /> | n/a | ![DSC_0003](https://github.com/user-attachments/assets/447a628c-9225-4beb-b8cc-054cc1d1a20d) | <img width="1580" height="1141" alt="image" src="https://github.com/user-attachments/assets/7335b7cb-ccfe-45f8-bd14-0b8db077ff10" /> |
| MCU | ESP32-WROVER-N8R8 | ESP32-WROVER-N8R8 | ESP32-WROVER-N8R8 | ESP32-WROVER-N8R8 | ESP32-WROVER-N8R8 | n/a | ESP32-WROVER-N8R8 | n/a | ESP32-WROVER-N8R8 | ESP32-WROVER-N8R8 |
| Image (ESP32-S3) | <img width="1162" height="852" alt="image" src="https://github.com/user-attachments/assets/d8c9cdaa-5c0d-4332-a307-e107e4a424d3" /> | <img width="1673" height="1058" alt="image" src="https://github.com/user-attachments/assets/207c30e0-2939-432d-a8f9-7d008f5f428a" /> | <img width="1151" height="812" alt="image" src="https://github.com/user-attachments/assets/a25fb486-a561-4c0a-833e-e8f722f76c41" /> | <img width="1558" height="1154" alt="image" src="https://github.com/user-attachments/assets/e3c2ce90-012e-4d28-aa31-56833b886665" /> | <img width="1739" height="1275" alt="image" src="https://github.com/user-attachments/assets/0b143999-959b-4a2a-af37-deddfa07670d" /> | <img width="1422" height="998" alt="image" src="https://github.com/user-attachments/assets/bf0bdc60-7698-44f8-8f30-2a007b1d85d6" /> | <img width="1703" height="1096" alt="image" src="https://github.com/user-attachments/assets/44d83f5a-3dd6-4cf4-bb3f-6a065066ba3d" /> | <img width="1629" height="1049" alt="image" src="https://github.com/user-attachments/assets/7366dac2-5ac5-4e68-a655-c06f550b26c5" /> | <img width="3415" height="2500" alt="image" src="https://github.com/user-attachments/assets/72a99b07-283e-4d83-9f4a-e61bcd9a1a28" />  | <img width="1686" height="1133" alt="image" src="https://github.com/user-attachments/assets/7d5691e6-dfee-45a0-b282-39dca36276b8" /> |
| MCU (S3) | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 | ESP32-S3-WROOM-N8R8 |
| DAC | [PCM5100A](https://www.ti.com/product/PCM5100A) 32bit Stereo DAC (-100 dB typical noise level) | [PCM5122](https://www.ti.com/product/PCM5122) 32bit Stereo DAC with integrated DSP (-112 dB typical noise level) | Dual I2S DAC ([MAX98357](https://www.analog.com/en/products/max98357a.html)) with built in D-Class amp | [Infineon MA12070P](https://www.infineon.com/part/MA12070P)<br> with built-in D-Class amp | Stereo I2S DAC ([TAS5805M](https://www.ti.com/product/TAS5805M)) with built in D-Class amplifier and powerful DSP | Stereo I2S DAC (<br>[TAS5805M](https://www.ti.com/product/TAS5805M)<br>) with built in D-Class amplifier and powerful DSP | Stereo I2S DAC (<br>[TAS5825M](https://www.ti.com/product/TAS5825M)<br>) with built in D-Class amplifier and powerful DSP | Stereo I2S DAC (<br>[TAS5825M](https://www.ti.com/product/TAS5825M)<br>) with built in D-Class amplifier and powerful DSP | [PCM5100A](https://www.ti.com/product/PCM5100A) 32bit Stereo DAC working with <br> [TPA3110D2](https://www.ti.com/product/TPA3110D2) D-Class amp <br> [TPA3128D2](https://www.ti.com/product/TPA3128D2) amp starting from Rev H | [PCM5122](https://www.ti.com/product/PCM5122) 32bit Stereo DAC with DSP + [TPA3110D2](https://www.ti.com/product/TPA3110D2) or [TPA3118D2](https://www.ti.com/product/TPA3118D2) amp |
| Line-out (possibility to connect external amplifier) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Output (4Ω, 1% THD) | ❌ | ❌ | 2x 5W | 2x 60W | 2x 32W,<br>1x 45W (bridged) | 1x 5W | 2x 45W,<br>1x 53W (bridged) | 2x 45W,<br>1x 53W (bridged) | (TPA3110)<br>2x 25W<br>1x 40W (bridged)<br>(TPA3128)<br>2x 25W<br>1x 60W (bridged) | (TPA3110)<br>2x 25W<br>1x 40W (bridged)<br>(TPA3118)<br>2x 25W<br>1x 60W (bridged) |
| Output (8Ω, 1% THD) | ❌ | ❌ | 2x 3W | 2x 35W | 2x 22W | 1x 3W | 2x 30W | 2x 30W | 2x 25W | 2x 25W |
| Flash | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB |
| PSRAM | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB | 8MB |
| Power | 5V over USB-C | 5V over USB-C | 5V (up to 2.5A) from USB-C | 5..26V from external PSU | 5..26V from external PSU | 5V (up to 2A) from USB-C | 5..26V from external PSU | USB-PD enabled power adapter (up to 65W) | (TPA3110) 9..26V <br>(TPA3128) 5..26V<br>from external PSU | (TPA3110) 9..26V <br>(TPA3118) 5..26V<br>from external PSU |
| Connectivity | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BLE | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BLE + Ethernet | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) | WiFi + BT4.2 (except S3) + BLE <br> Ethernet (optional module) |
| Built-in DSP (Digital Signal Processor) | ❌ | Basic (6-band EQ, DRC) | ❌ | ❌ | Advanced (15-band EQ, DRC, AGL, FIR, etc.) | Advanced (15-band EQ, DRC, AGL, FIR, etc.) | Advanced+ (15-band EQ, DRC, AGL, FIR, Smart features.) | Advanced+ (15-band EQ, DRC, AGL, FIR, Smart features.) | ❌ | Basic (6-band EQ, DRC) |
| Built-in mic (voice assist) | optional | optional | optional | optional | optional | ❌ | optional | ✅ | optional | optional |
| Built-in IR reader | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Software support** |  |  |  |  |  |  |  |  |  |  |
| [Squeezelite-ESP32](https://github.com/sle118/squeezelite-esp32)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Snapclient](https://github.com/CarlosDerSeher/snapclient)*** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [ESPHome](https://esphome.io/) (Media player) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [ESPHome](https://esphome.io/) (Sendspin player)**** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [ESPHome](https://esphome.io/) (Snapclient player)***** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [AirPlay 1 & 2](https://github.com/rbouteiller/airplay-esp32)****** | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

** Squeezelite-ESP32 support for the ESP32-S3 is an experimental feature and is not fully stable; for styable operation, 'classic' ESP32 is recommended. Please refer to the [original repo](https://github.com/sle118/squeezelite-esp32) for up-to-date support information

*** Snapclient support for the ESP32-S3 is in beta and not fully stable as well. For best results, 'classic' ESP32 is recommended.

**** [Sendspin](https://www.sendspin-audio.com/) player is a beta feature and in active development; currently, ESP32-S3 works considerably better than classic ESP32, but it is still in development, and the situation will improve over time.

***** [Snapclient component](https://github.com/c-MM/esphome-snapclient/) in ESPHome is a beta feature, developed by the community. Please check the current development status for up-to-date support information.

****** See [AirPlay 1 & 2](#airplay-1--2) below. Every board except Loud-ESP32-Plus has a ready-to-flash image in the [web-installer](https://rbouteiller.github.io/airplay-esp32/getting-started/flashing/). The Plus builds target the current board revisions only (rev J1+ on ESP32, rev H1+ on ESP32-S3). Loud-ESP32-Plus (MA12070P) is not supported: the project has no driver for this DAC.

[HiFi-ESP32-Input](#hifi-esp32-input) is deliberately left out of the table above: it is a
capture board rather than a player, so most of these rows do not apply to it. See its own
section for what it does and does not share with the rest of the range.

### Onboard PSRAM

Audio streaming requires proper buffering to work; even with the ESP32's 500K of RAM, it is a challenging task. For that reason, most of the projects will require WROVER modules that have onboard PSRAM chips.  All ESP32 Audio boards have an 8MB PSRAM chip onboard, connected via a high-speed interface. Any code using PSRAM just works out of the box.

## Which chip: ESP32 or ESP32-S3?

Most boards in this line are sold with either the 'classic' ESP32 or the newer ESP32-S3. They are not interchangeable for every use case, and picking the wrong one is the single most common support question — here's the short version:

- **ESP32-S3 is the newer, more capable chip** — more RAM headroom, a faster CPU, and native USB — but it has **no Bluetooth Classic radio**, so Bluetooth A2DP only works on the original ESP32.
- **Squeezelite-ESP32 and standalone Snapclient**: pick the **classic ESP32**. Neither firmware is fine-tuned for the S3 yet, and current S3 support is noticeably laggier.
- **ESPHome / Home Assistant media player**: pick **ESP32-S3**. The new Sendspin renderer runs much better on the S3's extra headroom.
- **Voice assistant (wake word) in Home Assistant**: **ESP32-S3 is mandatory** — the classic ESP32 doesn't have the RAM/CPU headroom to run it.
- **AirPlay 1 & 2** ([rbouteiller/airplay-esp32](https://github.com/rbouteiller/airplay-esp32)): both chips are fully supported on every board except Loud-ESP32-Plus; ESP32-S3 is preferred for its extra performance headroom.

| Your use case | Pick |
|---|---|
| Bluetooth A2DP from a phone/laptop | **ESP32** |
| Squeezelite-ESP32 or standalone Snapclient | **ESP32** |
| ESPHome media player / Sendspin | **ESP32-S3** |
| Home Assistant voice assistant | **ESP32-S3** |
| AirPlay 1 & 2 | Either — **ESP32-S3** for more headroom |

If none of that applies to you and you just want the safe default, pick **ESP32-S3** — it's the newer chip. Only choose classic ESP32 if you specifically need Bluetooth A2DP, or plan to run Squeezelite-ESP32/Snapclient today.

Note that **Louder-ESP32-mini** and **Louder-ESP32-Pro** are ESP32-S3-only designs — there is no chip choice to make on those two.

## Boards Pinout

### Legacy boards

<details>
  <summary>First generation docks</summary>

**ESP Audio Solo**

|         | I2S CLK | I2S DATA | I2S WS |
|---------|---------|----------|--------|
| ESP8266 | 15      | 3        | 2      |
| ESP32-C3 | 5       | 20       | 6      |
| ESP32-S2 | 12      | 37       | 16     |

**ESP Audio Duo**

|       | I2S CLK | I2S DATA | I2S WS | PSRAM CE | PSRAM CLK |
|-------|---------|----------|--------|----------|-----------|
| ESP32 | 26      | 22       | 25     | 16       | 17        |

**HiFi-ESP**

|       | I2S CLK | I2S DATA | I2S WS | PSRAM CE | PSRAM CLK |
|-------|---------|----------|--------|----------|-----------|
| ESP32 | 26      | 22       | 25     | 16       | 17        |

**Louder ESP**

|          | I2S CLK | I2S DATA | I2S WS | PSRAM CE | PSRAM CLK | TAS5805 SDA | TAS5805 SCL | TAS5805 PWDN | TAS5805 FAULT |
|----------|---------|----------|--------|----------|-----------|-------------|-------------|--------------|---------------|
| ESP32    | 26      | 22       | 25     | 16       | 17        | 21          | 27          | 33           | 34            |
| ESP32-S3 | 14      | 16       | 15     | -        | -         | 8           | 9           | 17           | 18            |

</details>

### HiFi-ESP32 and Amped-ESP32

|          | I2S CLK | I2S DATA | I2S WS | PSRAM RESERVED | AMP EN      | 
|----------|---------|----------|--------|----------------|-------------|
| ESP32    | 26      | 22       | 25     | 16, 17         | 13 (rev H+)
| ESP32-S3 | 14      | 16       | 15     | 35, 36, 37     | 17 (rev J+)   

### Amped-ESP32-Plus

|          | I2C CLK | I2C DATA | PSRAM RESERVED | AMP EN      | 
|----------|---------|----------|----------------|-------------|
| ESP32    | 27      | 21       | 16, 17         | 13          | 
| ESP32-S3 | 08      | 18       | 35, 36, 37     | 17          |   

### HiFi-ESP32 Plus and Amped-ESP32 Plus

|               | I2S CLK | I2S DATA | I2S WS | I2S MCLK (optional) | PSRAM RESERVED | DAC/AMP EN | I2C SDA | I2C CLK. |
|---------------|---------|----------|--------|---------------------|----------------|------------|---------|----------|
| ESP32 (J)     | 26      | 22       | 25     | 0                   | 16, 17         | 13         |  27     |    21    |
| ESP32-S3 (H)  | 14      | 16       | 15     | 0                   | 35, 36, 37     | 4          |  41     |    42    |
| ESP32 (J1+)   | 26      | 22       | 25     | 0                   | 16, 17         | 13         |  21     |    27    |
| ESP32-S3 (H1+)| 14      | 16       | 15     | 0                   | 35, 36, 37     | 4          |  42     |    41    |

### HiFi-ESP32-Input

Same pins as HiFi-ESP32-S3-Plus, with one difference that matters: the I2S data
line is an **input** here. The ESP32 listens on it while the PCM1863 drives it.

|               | I2S CLK | I2S DATA (in) | I2S WS | PSRAM RESERVED | I2C SDA | I2C CLK |
|---------------|---------|---------------|--------|----------------|---------|---------|
| ESP32-S3      | 14      | 16            | 15     | 35, 36, 37     |  42     |    41   |

The PCM1863 answers at I2C address **0x4A** (the PCM5122 on the Plus boards sits at
0x4D). Analog inputs: `VIN2` is the minijack, `VIN1` is the coax pair. Both are
single-ended line-level inputs; the chip's differential and `VIN3`/`VIN4` modes are not
wired on this board.

### Loud-ESP32

|          | I2S CLK | I2S DATA | I2S WS | DAC EN | PSRAM RESERVED | 
|----------|---------|----------|--------|----------|--------------|
| ESP32    | 26      | 22       | 25     |    13    |   16, 17     |
| ESP32-S3 | 14      | 16       | 15     |     8    |   35, 36, 37 | 


### Loud-ESP32-Plus

|          | I2S CLK | I2S DATA | I2S WS | DAC ENABLE| DAC MUTE    | SDA  |  SCL | PSRAM RESERVED | 
|----------|---------|----------|--------|----------|--------------|------|------|----------------|
| ESP32    | 26      | 22       | 25     |    13    |   33         | 21   | 27   | 16, 17         |
| ESP32-S3 | 14      | 16       | 15     |    17    |   18         | 9    | 8    |     35, 36, 37 | 

### Louder-ESP32 and Louder-ESP32-Plus

|          | I2S CLK | I2S DATA | I2S WS | PSRAM RESERVED |  I2C SDA     |    I2C SCL  | TAS58XX PWDN | TAS58XX FAULT |
|----------|---------|----------|--------|----------------|--------------|-------------|--------------|---------------|
| ESP32    | 26      | 22       | 25     | 16, 1          | 21           | 27          | 33           | 34            |
| ESP32-S3 | 14      | 16       | 15     | 35, 36, 37     | 8            | 9           | 17           | 18            |

### Ethernet (all boards)

|          | SPI CLK | SPI MOSI | SPI MISO | SPI CS | SPI HOST/SPEED | ETH INT     | ETH RST     |  
|----------|---------|----------|--------|----------|----------------|-------------|-------------|
| ESP32    | 18      | 23       | 19     | 05       | 2/20MHz        | 35          | 14          | 
| ESP32-S3 | 12      | 11       | 13     | 10       | SPI2/20MHz     | 6           | 5           |  

### Optional peripheral (all boards)

|                          |  IR IN  | RGB OUT  | OLED SPI HOST/SPEED | OLED SPI CLK | OLED SPI MOSI | OLED SPI MISO | OLED SPI CS | OLED SPI DC | OLED RST | 
|--------------------------|---------|----------|---------------------|--------------|---------------|---------------|-------------|-------------|-------------|
| ESP32                    | 39      | 12       | 2/20MHz             | 18           | 23            | 19            | 15          | 4           | 32          |
| ESP32-S3                 | 7       | 9        | SPI2/20MHz          | 12           | 11            | 13            | 39          | (37)        | 38          |
| ESP32-S3 (Rev J3+)       | 7       | 9        | SPI2/20MHz          | 12           | 11            | 13            | 47          | 38          | 48          |
| HIFI-ESP32-S3 (Rev G2+)  | 7       | 9        | SPI2/20MHz          | 12           | 11            | 13            | 39          | 40          | 38          |

### Fan (optional on Louder-ESP32-Pro boards)

Louder-ESP32-Pro have a 4-pin fan connector, with a size and pinout borrowed from the Raspberry Pi 5 specification. It can be used to connect a 5V fan, which can be controlled by the onboard ESP32-S3. The fan speed can be set in software, and the actual speed can be read back from the fan's tachometer output.

|          | IN (RPM read) | OUT (speed set) 
|----------|---------|----------|
| ESP32-S3 | 1      | 2       | 

### Mic header

Both versions of the Louder-ESP32 boards (ESP32 Rev. H6+, ESP32-S3 Rev. K0+) and HiFi-ESP32 (ESP32 Rev. F3+, ESP32-S3 Rev. G2+) have an unsoldered header for external I2S mic: left and right channels. ESP32 uses the same I2S bus with an extra DATA IN pin due to the pin limitations, while S3 uses a dedicated I2S bus. It can be used for wake word functionality in the Home Assistant or for custom firmware.

|                         | I2S CLK | I2S WS | I2S DATA |
|-------------------------|---------|--------|----------|
| ESP32                   | 26      | 25     | 13       |
| ESP32-S3                | 41      | 40     | 39       |
| HIFI-ESP32-S3 (Rev G2+) | 17      | 18     | 8        |

The mic model that I used for testing and validation is the INMP441 MEMS microphone; the pinout is created for this model. Other models might be available.
<img width="356" height="301" alt="image" src="https://github.com/user-attachments/assets/d7f3dbff-4d94-45f1-9305-beaac4166c8f" />

### TFT and Fan header (Louder-ESP32 Pro boards)

|                          |  FAN PWM| FAN SPD  | TFT SPI HOST/SPEED | TFT SPI CLK | TFT SPI MOSI | TFT SPI MISO | TFT SPI CS | TFT SPI DC | TFT RST | TFT BACKLIGHT |
|--------------------------|---------|----------|--------------------|-------------|--------------|--------------|------------|------------|---------|---------------|
| ESP32-S3                 | 2       | 1        | SPI2/20MHz         | 12          | 11           | 13           | 47         | 38         | 48      |   42          | 

## Which software is right for me

<img width="1062" height="852" alt="image" src="https://github.com/user-attachments/assets/77612aca-5ca4-4052-b1b4-3467b012ad30" />

## Software samples

In the [software](/firmware) section, two firmware examples are provided.

- [esp32-i2s-bare](/firmware/esp32-i2s-bare/) is base I2S implementation based on ESP-IDF implementation directly.
- [esp32-i2s-esp8266audio](/firmware/esp32-i2s-esp8266audio/) is based on excellent [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) library (it works with the whole ESP range, don't get fooled by the name), providing minimum code implementation. 
- [esp32-i2s-web-radio](/firmware/esp32-i2s-web-radio/) is based on the [same library](https://github.com/earlephilhower/ESP8266Audio), providing minimum web-readio stream player. It expects a playlist as input in the 'data' folder.
- [Squeezelite-ESP32](https://github.com/sle118/squeezelite-esp32) - see more details [below](#Squeezelite-ESP32)

### Platformio IDE
 
All samples are provided as [Plarformio IDE](https://platformio.org/platformio-ide) projects. After installing it, open the sample project. Select the proper environment based on your dock. Run the `Build` and `Upload` commands to install necessary tools and libraries, and build and upload the project to the board. Communication and proper upload method selection will be handled by IDE automatically. 

### Arduino IDE

Follow the [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) library guide. Default settings will work out of the box with ESP8266 and ESP32 boards. For the ESP32C3 and ESP32S2 board, please adjust the pinout according to the above section

## Using ESP32 Audio Boards with the Home Assistant

There are several ways ESP32 Audio Boards can be integrated into the Home Assistant setup. Each of them gives a unique feature, losing some other in return. As usual, there is no perfect solution for everyone, but perhaps there is one for you. Below is the summary table of the methods known to me and tested by me.

| Integration type                                                                                                          | Tested  | Description                                                                                                                      | Pros                                                                                                                   | Cons                                                                                                    |
|---------------------------------------------------------------------------------------------------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [LMS/Airplay](https://github.com/sle118/squeezelite-esp32)                                                                 | Yes     | Connect to Music Assistant as external protocol device. Can play your media library and internet radio                           | Still can use squeezelite, i.e. use Spotify Connect and Apple Airplay when HA is not using the device                  | No native integration into HA, only works with Music Assistant                                          |
| [ESPHome way](https://www.espthings.io/index.php/2024/04/07/louder-esp32-a-hi-fi-class-d-audio-amplifier-running-esphome/) | Yes     | Connect as HA media device. Can be used with any HA integration, including Music Assistant, Text-to-Speech announcements, alarms, etc | More integrations with HA, more flexibility in use case                                                                | No longer works as Spotify, Airplay, etc.                                                                |
| [Snapcast way](https://github.com/CarlosDerSeher/snapclient/issues/70#issuecomment-2034700037)                             | Yes | Connect to Music Assistant as snapcast protocol device. Can play your media library and internet radio.                          | Perfect for multiroom sync (Sonos-like, perhaps even better). Can be used with other Snapcast servers around the house | No longer works with Spotify, AirPlay, etc. No native integration into HA only works with Music Assistant |

Below are specific steps that you need to follow to spin up ESP32 Audio Boards in the Home Assistant

### Configuring Home Assistant

I prefer to use HA with the Music Assistant. This way, you can integrate both your media library and internet radio and have a nice UI/UX at the same time (including mobile).

Generally, you need to have a supported HA (native) installation and follow [these steps](https://music-assistant.io/integration/installation/). I will place here a short version to have a reminder for future self

<details>
  <summary>Install instructions</summary>

| Step | Screenshot |
|------|------------|
| **Add SSH Addon** <br/> <br/> Navigate to Settings > Addons > Add Addon <br/> Search for SSH and install it. <br/> Enable `Show in sidebar` switch while you there | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/867a74db-7c50-472d-93da-d0e044818211)
| **Start SSH Addon** <br/> <br/> SSH addon won't start until you add at least one SSH public key to it. So navigate to SSH Addon Settings and add a key (or password) to the config <br/> It should be able to start now | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/962e6a8d-7f7f-41ba-8545-ac747099940f)
| **[Install Community Store](https://hacs.xyz/docs/setup/download/)** <br/> <br/> Run this command in the Terminal session <br> <code>wget -O - https://get.hacs.xyz &#124; bash -</code> <br/> You need to restart your HA after that | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/95eb9454-c7bf-43d2-b166-2a3dfd178479)
| **[Add HACS](https://hacs.xyz/docs/configuration/basic)** <br/> <br/> Navigate to Settings > Devices as Services > Integrations > Add Integration, search for HACS, and add it to the HA </br> You'll need to authorize your extension to your GitHub account | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/5ac72cee-a2f8-413f-9e26-b77f269c172c)
| **[Install Music Assistant via HACS](https://music-assistant.io/integration/installation/)** <br/> <br/> From the HACS menu, search for Music Assistant and press the Download button <br/> You need to restart HA again <br/> In the Settings > Addons, you should be able to see MA and enable sidebar navigation for it. | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/770c7087-fa02-4a08-9987-4b29eb8c06bd)
| **Configure Music Assistant** <br/> <br/> Before you enable Integration (that will in turn add speaker devices), you need to enable MA providers <br/> Go to MA > Settings > Providers and enable both Music providers and Player providers that interest you. If you're not sure, enable all of them; you can disable them later on. | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/562a5619-4925-4daa-9af4-1eb766f93ea0)
| **Add Music Assistant Integration** <br /> <br/> Navigate to HA Settings > Devices & services > Integrations. Click the big + ADD INTEGRATION button, look for Music Assistant, and click to add it. <br/> It should discover and add media devices based on the providers you're enabled in the previous step | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/3c2a0f95-5fdd-4513-b36d-3c662fc0f6fd)
| **Add Music Devices discovered by MA** <br/> <br/> You should be able to add and use discovered devices. More details in below sections | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/bbf91ed0-3c91-4555-8119-fa9b45deb0af) 

</details>
  
### Home Assistant: LMS or Airplay

[gh://sle118/squeezelite-esp32](https://github.com/sle118/squeezelite-esp32)

When you have squeezelite-esp32 installed on your ESP32 Audio Board (either stock or manually going through [steps](#squeezelite-esp32)), it will announce itself by multiple protocols in the network:

- Bluetooth
- LMS or slimproto - auto-discovered by HA
- Apple AirPlay - auto-discovered by HA
- Spotify Connect

The power of this method is that you can use all four ways outside of HA, for example, using your smartphone and Spotify app, and still have it integrated into HA at the same time.

<details>
  <summary>Install instructions</summary>
  
#### Native HA integration

Make sure your MA Slimproto provider is disabled; it will conflict with the native HA integration 

| Step | Screenshot |
|------|------------|
| **Add SlimProto Integration** <br/> <br/> Navigate to HA Settings > Devices & services > Integrations. Click the big + ADD INTEGRATION button, look for  SlimProto, and install it. | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/67c0efec-6774-404b-b63d-e13151025147)
| **Add HA MediaPlayers provider to MA** | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/f652a565-05a1-4143-9e78-60ba3830ba5c)

#### Integrate into Music Assistant directly 

Disable SlimProto integration in the HA if you want to go the MA way. If you enabled SlimProto and AirPlay providers in the MA, you should find your device as both a Slimproto device and an AirPlay device. It is up to you which protocol to use; generally, they both work perfectly well.

</details>

### Home Assistant: ESPHome way

[Louder-ESP32 running ESPHome](https://www.espthings.io/index.php/2024/04/07/louder-esp32-a-hi-fi-class-d-audio-amplifier-running-esphome/)

All ESPHome configurations are in the [firmware/esphome/](firmware/esphome/) folder. See the **[ESPHome README](firmware/esphome/README.md)** for full details on supported hardware variants, configuration options, the package system, and build instructions.

All configs use the ESP-IDF framework (preferred for audio — lighter, faster, and more stable than Arduino). Each board directory contains up to four firmware variants:

| Variant | Files | Description |
|---|---|---|
| Standard media player | `*-idf.yaml` | Native HA media player with mixer, resampler, TTS and announcement ducking |
| Snapclient | `*-snapclient.yaml` | Snapcast multi-room client with 18-band software EQ (experimental) |
| Sendspin | `*-sendspin.yaml` | ESPHome-native multi-room playback via [Sendspin protocol](https://www.music-assistant.io/player-support/sendspin/) (experimental, 2026.2.0+) |
| Voice Assistant | `*-voice-assist.yaml` | Wake-word voice assistant with HA Voice integration (S3 boards only) |

Both ESP32 and ESP32-S3 variants are covered for each board. S3 variants carry `-s3-` in the filename.

Sendspin references:

- [Music assistant discussion](https://github.com/orgs/music-assistant/discussions/4200#discussioncomment-15345580)
- [XDA Developers post](https://www.xda-developers.com/sendspin-esphome-multi-room-audio/)
- [ESPHome PR](https://github.com/esphome/esphome/pull/12284)

**Pairing with Music Assistant:** Music Assistant 2.11 and newer can pair with a Sendspin player and may ask for a pairing code. The code appears in Home Assistant as the device's **Sendspin Pairing Code** sensor. Pairing is optional: unpaired (guest) playback keeps working as before. See [Pairing with Music Assistant](/firmware/esphome/README.md#pairing-with-music-assistant) for the steps.

#### Install steps

<details>
  <summary>Install instructions</summary>

| Step | Screenshot |
|------|------------|
| **Add ESPHome Addon** <br/> <br/> Navigate to HA Settings > Addons > Add Addon <br/> Search for SSH and install it.  <br/> Enable `Show in sidebar` switch while you there | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/9d9d0a44-ba2a-491f-bff8-e1c08b8754e0)
| **Prepare ESP32 Audio Board for ESPHome onboarding** <br/> <br/> Use [Web Flasher](https://web.esphome.io/?dashboard_wizard) to flash stock ESPHome into device | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/8ad222e8-d992-4a75-9a93-596d67ac8cb0)
| **Onboard ESP32 Audio Board ESPHome device into HA** <br/> <br/> Go to the HA ESPHome page and you should be able to find a new device. You need to onboard it with the below config (feel free to change names) <br/> This will take a moment or two | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/32b0c26a-3be1-4e15-b749-1176d46ff011)
| **Validate device in the ESPHome** | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/92df6029-c777-47ce-8ff9-debec70f7e05)
| **Add ESPHome Integration** <br /> <br/> Navigate to HA Settings > Devices & services > Integrations. Click the big + ADD INTEGRATION button, look for ESPHome, and click to add it. <br/> It should discover and add ESPHome media devices based on the previous step | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/c5d3bb12-8b07-4c49-a9e9-cdf2e6cad8ba)
| **Use your media device in the HA** | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/40067959-04ad-498c-a64d-4353e3f96228)
| **Use your media device in the MA** <br/> <br/> Add Music Assistant HA MediaPlayers provider to discover new Media device | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/6d19a972-83cf-4997-868c-1af0e4175c9b)

</details>

The latest changes in the ESPHome (deprecation of the custom components) triggered a work to implement an external [TAS5805M DAC ESPHome component](https://github.com/mrtoy-me/esphome-tas5805m). It took some time, but this driver implements a few very important features of the TAS5805M DAC that can not only be used in the device configuration, but also in various automations and complex logic. Worth noting:

- Possibility to configure Analog Gain (depending on the power supply you have, more details [here](https://github.com/sonocotta/esp32-tas5805m-dac/#digital-volume-and-analog-gain)) | 
- Advanced digital volume configuration (set minimum, maximum, and step value)
- <img width="252" height="324" alt="image" src="https://github.com/user-attachments/assets/ea81f985-ef8d-48c7-8a52-b3d22d1eea2b" />
- Automatic powersave modes based on playback state
- DAC mode: 2 channel, or 1 channel bridged mode (more details [here](https://github.com/sonocotta/esp32-tas5805m-dac/#setting-and-getting-dac-mode))
- Mixer mode: MONO, STEREO, INVERTED, LEFT, RIGHT (more details [here](https://github.com/sonocotta/esp32-tas5805m-dac/#mixer-controls))
- My favorite: 15 band equalizer with [-15 dB .. +15 dB] range, which is an absolute treat to configure your speakers to your audio taste
- <img width="252" height="619" alt="image" src="https://github.com/user-attachments/assets/9400f057-3e42-441e-aa96-14f551bb9c3e" />
- For the first time: read and reset fault states, no need to reboot the device. Not only reports them back to HA, but also example of automatic correction is provided (slowly reduce volume on overheat)
- <img width="252" height="515" alt="image" src="https://github.com/user-attachments/assets/6863d353-dac2-40b3-8782-4747f04e729d" />

We have some plans for further development of the ESPHome driver, implementing subwoofer and satellite profiles (for 2.1 and bi-amp configs), enabling soft-clipping, and perhaps even unleashing the power of all BQ-parameters (to enable speaker-specific compensation of the DAC). Stay tuned!

### PCM5122 DSP capabilities (HiFi-ESP32 Plus & Amped-ESP32 Plus)

The PCM5122 DAC featured in the new Plus models brings advanced DSP capabilities that were previously unavailable in the PCM5100-based lineup. This powerful 32-bit DAC includes a flexible DSP engine that enables low-latency sophisticated audio processing directly on the chip, reducing CPU load and providing professional-grade audio enhancement features.

**Key DSP Features:**

- **Parametric EQ**: ^BQs per channel of parametric equalization for precise frequency response shaping
- **Dynamic Range Control (DRC)**: Automatic volume management and dynamic compression
- **Crossover Networks**: Digital crossover filters for bi-amp and multi-way speaker systems
- **Bass/Treble Enhancement**: Dedicated low and high frequency boost/cut controls
- **Volume Control**: High-resolution digital volume with soft mute functionality
- **Sample Rate Conversion**: Automatic handling of different input sample rates

**Planned Implementation:**

- Integration with ESPHome for Home Assistant control of DSP parameters
- Real-time EQ adjustment through UI
- Preset management for different listening environments
- Advanced crossover configurations for 2.1 setups

The PCM5122's DSP features will be gradually unlocked through firmware updates, starting with basic EQ and volume control, and expanding to include advanced crossover and room correction features. This positions the HiFi-ESP32 Plus and Amped-ESP32 Plus as professional-grade audio development platforms suitable for high-end audio applications.

**Development Status:**

- [X] - Hardware design completed (HiFi-ESP32 Plus)
- [X] - Basic I2C driver [implementation](https://github.com/tommag/PCM51xx_Arduino)
- [X] - ESPHome component development
- [x] - Advanced DSP feature implementation
- [X] - Hardware design (Amped-ESP32 Plus)
- [x] - Web interface for DSP control

### Home Assistant: Snapcast

Snapcast is a multi-room audio player that synchronizes playback across multiple devices, ensuring that audio streams play simultaneously in perfect sync. It consists of a server, which distributes audio streams, and clients, which receive and play the audio. There is a [snapcast](https://github.com/sonocotta/esparagus-snapclient) fork that was created to implement ESP32 Audio Board-specific configuration on top of the ESP32 Snapcast client. This allows us to build flexible and extendable setups connected to various sources, like Mopidy, MPD, or Home Assistant. 

<details>
  <summary>Install instructions</summary>

| Step | Screenshot |
|------|------------|
| **[Flash Snapcast to the ESP32 Audio Boards](https://sonocotta.github.io/esparagus-snapclient/)** using web-flashing tool <br/> |  ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/47600e5e-16bf-4f4e-b4a5-e5ea531b64fb)
| **Enable Snapcast in the MA** <br/> <br /> Got to the Ma and enable Snapcast provider. Your speaker will be discovered automatically, as long as it is running | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/ef87f8cf-3318-47c9-98b1-1a88ef4647b0)
| **Use your media device in the MA** <br/> <br/> Play your audio into new device | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/9bc81bee-c412-4e00-a8dd-f63f4a412bf0)
| **Use a group of speakers for multi-room setup** <br/><br/> In the MA settings > Players create a new group player and add as many Eparagus players as you need. Use that group speaker to get a synced audio | ![image](https://github.com/sonocotta/esparagus-media-center/assets/5459747/b371fb08-c900-451f-a1c9-35e25c8ae73b)

</details>

As of mid-2025 work is ongoing ([1](https://github.com/c-MM/esphome-snapclient/), [2](https://github.com/esphome/esphome/pull/8350)) to add snapcast component to ESPHome. This is based on the [original implementation](https://github.com/CarlosDerSeher/snapclient) done by CarlosDerSeher. This has the benefit of enabling all the DAC features implemented by the ESPHome driver. At the moment of writing, there are quite a few issues to be solved in the code before it can be merged, but having tested this myself on a few S3-based boards as long as Louder-Esparagus and Louder-ESP32 boards, I can say it is stable and works really well. Also
- This is the only implementation that works with ESP32-S3 (exciting!)
- This implementation allows using advanced TAS5805M DAC features available in the Esphome driver, like bridge mode and 15-band EQ. If you have Home Assistant already, that's no brainer

### Home Assistant: HiFi-ESP32-Input as a Sendspin source

Everything above turns a Home Assistant stream into sound. [HiFi-ESP32-Input](#hifi-esp32-input) does the
opposite: it hands Music Assistant a line input, so the analog gear you already own becomes something the rest
of your multi-room system can play.

The firmware uses Sendspin's **source** role, the mirror image of the Sendspin player role the other boards use.
Instead of receiving audio and playing it, the board captures its analog input and offers that stream to the
server. Music Assistant then treats it as a source you can route to any player or group — the same place you
would pick a radio station or a playlist.

Typical reasons to want this:

- A turntable, CD player or tape deck that should be audible on speakers in other rooms
- A TV's headphone output, so the living room sound follows you around the house
- Any line-level source you would rather not re-cable every time you move it

What makes this board different from a plain capture dongle is the input multiplexer. The minijack and the two
coax sockets are all wired to the ADC at once, and the **Line Input** select switches between them while the
device is running. One board, three sources, no reflash and no re-cabling.

#### Setup

The device onboards exactly like any other ESPHome board here — see
[Home Assistant: ESPHome way](#home-assistant-esphome-way) for the ESPHome addon and integration steps. Flash it
from the [web installer](https://sonocotta.github.io/esp32-audio-dock/), let the ESPHome integration discover it,
and the entities below appear on its device page.

| Entity | What it does |
|---|---|
| **Line Input** (select) | Picks the analog socket: `VIN2` is the minijack, `VIN1` the coax pair, `NONE` disconnects the mux. The remaining options are inputs the chip supports but this board does not wire. |
| **Line In Signal** (switch) | Tells the server whether anything is plugged in and playing. Nothing on the board measures the analog level, so this is a manual hint — or one you drive from an automation. |
| **Sendspin Pairing Code** (sensor) | Shows the code when Music Assistant asks this source to pair. Empty the rest of the time. |
| **Unpaired Access** (switch) | On by default, so a fresh board shows up without any ceremony. Turn it off once the server you want has paired. |

| Home Assistant device page |
|---|
| <img width="2602" height="1742" alt="image" src="https://github.com/user-attachments/assets/287c666f-da47-4e41-b5cf-77cfaf965bb4" /> |

On the Music Assistant side the board appears once it has connected, and pairing works exactly as it does for a
player: if asked for a code, read the **Sendspin Pairing Code** sensor on the device page and type it in. See
[Pairing with Music Assistant](/firmware/esphome/README.md#pairing-with-music-assistant) for the full flow.
Then pick the input as the source on whichever player or group should play it.

| Playing the input from Music Assistant |
|---|
| <img width="674" height="863" alt="image" src="https://github.com/user-attachments/assets/61e16510-8248-494e-b78a-f8b023f8263e" /> |

> [!NOTE]
> This needs ESPHome 2026.11.0 or later, which is the release that introduces the Sendspin source role.
> It has not shipped yet — 2026.10.2 is current — so for now the configs build against the ESPHome beta
> channel. You also need a Music Assistant build whose Sendspin support covers sources as well as players.
> Both the board and the source role are new, so treat the combination as experimental.

A few things worth knowing before you wire it up:

- **The stream takes the ADC's sample rate.** The source cannot resample, so the microphone's rate is what goes
  on the wire. The shipped config captures at 48 kHz and sends 16-bit, which keeps LAN traffic modest without
  anyone hearing the difference.
- **Levels are set in the analog domain.** The PCM1863's gain runs from −12 dB to +40 dB in 0.5 dB steps. A
  turntable through a phono preamp and a TV headphone output sit at very different levels, so expect to set this
  per source rather than once.
- **There is no silence detection.** The board streams whatever the selected input carries, including the noise
  floor of an unplugged socket. `NONE` is the quietest way to mute the capture side.

## Squeezelite-ESP32

Squeezelite-ESP32 is a multimedia software suite that started as a renderer (or player) of LMS (Logitech Media Server). Now it is extended with 
- **Spotify** over-the-air player using SpotifyConnect (thanks to cspot)
- **AirPlay** controller (iPhone, iTunes ...) and enjoy multi-room synchronization as well (although it's AirPlay 1 only)
- Traditional **Bluetooth** device (iPhone, Android)

And LMS itself
- Streams your local music and connects to all major online music providers (Spotify, Deezer, Tidal, Qobuz) using Logitech Media Server - a.k.a LMS with **multi-room** audio synchronization.
- LMS can be extended by numerous plugins and can be controlled using a Web browser or dedicated applications (iPhone, Android).
- It can also send audio to UPnP, Sonos, Chromecast, and AirPlay speakers/devices.

All ESP32-based boards are tested with [Squeezelite-ESP32](https://github.com/sle118/squeezelite-esp32) software, which can be flashed using nothing but a web browser. You can use [Squeezelite-ESP32 installer](https://sonocotta.github.io/esp32-audio-dock/) for that purpose.

Note that the squeezelite team only supports officially 'classic' ESP32 boards. The ESP32-S3 build is done based on the latest code and S3-specific SDKCONFIG provided by the team, but according to them, "It is not yet part of official releases, but it compiles & runs. The S3 does not have Bluetooth audio. Note that CPU performance is greatly enhanced". It is not running stably at all times, but it might depend on the configuration also. 

### How to flash and configure

Use [Installer for ESP Audio Dock](https://sonocotta.github.io/esp32-audio-dock/) to flash the firmware first. It has been preconfigured to work with ESP Audio boards and will configure all hardware automatically.

<details>
  <summary>Install instructions</summary>
  
|   |   |
|---|---|
| Select the correct device first	 | ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/47626d0a-c47a-4df7-80c1-e5aa82c9ab16)
| Connect the device to the USB port and select it from the list | ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/def64924-7a93-41d1-a5e8-49f33285b31a)
| Press `Flash` and wait around 2 minutes  | ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/ccdb0813-b5bc-43b1-b516-20e52849c5c4)
| (Optional) You may enter the serial console to get more information | ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/89832ed4-4314-486f-b6a3-66efb46d3587)
| Device is in recovery mode. Connect to `squeezelite-299fac` wifi network with `squeezelite` password (your network name suffix will be different) | ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/2763663c-dbc9-4c71-af12-0a6fb9c2d94d) |
| When redirected to the captive portal let the device scan wifi network and provide valid credentials | <img src="https://github.com/sonocotta/esp32-audio-dock/assets/5459747/d2540ffb-d1d1-4441-a2b1-bbd6b8ad608f" width="30%" /> <img src="https://github.com/sonocotta/esp32-audio-dock/assets/5459747/b21f30e6-8899-46bc-b047-23281cae52b8" width="30%" /> <img src="https://github.com/sonocotta/esp32-audio-dock/assets/5459747/5dd1a1f6-0c6d-4045-b135-1d8cdd077161" width="30%" /> |
| You can use provided IP address (http://192.168.1.99/ on the screenshot) to access settings page |  ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/e3bbf910-1a5c-4c58-bd4e-c348ef0a91e5)
| (Optional) You may change device names to something close to your heart| ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/962c2ced-c7c4-4a8a-b58f-72ad2f1f6b94)
| Exit recovery | ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/0fa0bab1-c225-47c7-ab26-29d9eb98ffcf)

You can use it now
| Bluetooth  | Spotify Connect  | AirPlay | LMS Renderer  |
|---|---|---|---|
| ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/cd0e7cb2-4a15-48fc-b308-0281e414619e)| ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/edcb5a3b-bead-44d8-b51d-4c36ed19b7da)| ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/20586bb4-bc51-4cfb-802a-c6072987c1da)| ![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/dfdb89dd-755b-42fe-a381-a92011f9c681)

</details>

### Ethernet configuration

If you have optional Ethernet on the board, please put this config in the NVS settings


```
# ESP32
eth_config = model=w5500,cs=5,speed=20000000,intr=35,rst=14
spi_config = mosi=23,clk=18,host=2,miso=19
```


```
# ESP32S3
eth_config = model=w5500,cs=10,speed=20000000,intr=6,rst=5
spi_config = mosi=11,clk=12,host=2,miso=13
```

### Squeezelite-esp32 reboots and connection drops

The default configuration of the squeezelite-esp32 runs automatic discovery of the available LMS server nearby. In fact, it depends on it so much that in case the LMS service is not found on the network, it will reboot automatically (every few minutes). 

![image](https://github.com/user-attachments/assets/7b91f9ef-054e-42a1-81ab-693315fb3b88)

In many cases, if you use squeezelite for AirPlay and Spotify only and don't have an LMS server, you need to disable discovery altogether. Currently, disabling Squeezelite in the GUI does not work correctly; it places too many spaces between the commands in the autoexec command. Following `autoexec1` NVS setting can be used to disable it:

```
squeezelite -o i2s -s -disable -b 500:2000 -C 30 -d all=sdebug
```

![image](https://github.com/user-attachments/assets/6b4096bd-0793-458b-a0fe-3282418f773f)

## AirPlay 1 & 2

Squeezelite's built-in AirPlay is a first-generation implementation. [rbouteiller/airplay-esp32](https://github.com/rbouteiller/airplay-esp32) is a standalone, open-source **AirPlay 1 & 2** receiver for the ESP32 family — actively developed, with great work done by the community despite the lack of help from Apple.

It now supports every board in the line except Loud-ESP32-Plus: HiFi-ESP32 and HiFi-ESP32-Plus, Loud-ESP32, Louder-ESP32, Louder-ESP32-Plus, Louder-ESP32-mini and Louder-ESP32-Pro, Amped-ESP32 and Amped-ESP32-Plus. Both the 'classic' ESP32 and ESP32-S3 revisions are covered where a board has them, and all are flashable straight from a browser, with no toolchain required. Current features:

- **AirPlay 1 & 2** — appears natively in Control Center and any AirPlay app, with PTP-based multi-room sync
- **Sendspin** (experimental) — an open multi-room protocol renderer sharing the same output path, DSP, and volume control as AirPlay
- **Bluetooth A2DP** on the classic ESP32 revision — phones and laptops can stream directly whenever AirPlay is idle (the ESP32-S3 has no Bluetooth Classic radio)
- **On-device display** — the optional OLED add-on, or the Louder-ESP32-Pro's color TFT, shows track metadata and progress for AirPlay, Bluetooth, and Sendspin alike
- **USB audio (UAC)** — the ESP32-S3 revision can be built as a USB sound card for a connected computer, sharing the same DAC path; Louder-ESP32-mini has a dedicated `louder-esp32-s3-mini-uac` build
- **Full DSP control** on every Louder board (Louder-ESP32, -Plus, -mini and -Pro) — the TAS5805M/TAS5825M's on-chip EQ is fully exposed: 15 cascaded biquad sections per channel, each an arbitrary peaking filter, shelf, high/low pass, band pass, notch, phase shift, or raw coefficients, plus a crossover builder (and, on the TAS5825M, full PurePath Console 3 tuning replay)
- **PCM5122 hardware volume** on HiFi-ESP32-Plus and Amped-ESP32-Plus — the I2C-controlled DAC is configured at boot and volume is applied by the DAC's own digital attenuator instead of software scaling; the PCM5122's own DSP (EQ/DRC) is not exposed

**Board notes:**

- **HiFi-ESP32-Plus and Amped-ESP32-Plus**: the Plus builds target rev J1 and later on the ESP32, and rev H1 and later on the ESP32-S3. Earlier revisions have the DAC's I2C pins swapped.
- **Louder-ESP32-mini**: its amplifier is bridged into a single speaker, so it has a build of its own (`louder-esp32-s3-mini`) that brings the TAS5805M up in bridged mode and defaults to Mono (L+R) output. **Only flash the mini's own build on it**: the other Louder builds start the amplifier as a stereo pair, which drives the tied outputs against each other. For a stereo pair of speakers, set one board to Left and the other to Right.
- **Loud-ESP32-Plus** (Infineon MA12070P): not supported — there's no driver for this DAC in the project

### TAS58xx DSP: full parametric EQ and crossover control

On every Louder board (Louder-ESP32, Louder-ESP32-Plus, Louder-ESP32-mini and Louder-ESP32-Pro), AirPlay's web UI exposes the TAS5805M/TAS5825M's on-chip DSP in full, not just a basic tone control:

- **15 biquad (BQ) filters per channel**, usable as a full 15-band parametric equalizer
- **Bi-amp filter configuration** for 2-way speaker systems — split the signal between tweeter and woofer with independent filter chains per amplifier
- **Low-pass filtering for subwoofer tuning and bass enhancement**
- **Generic filters for speaker and room equalization** — peaking filters, shelf filters, and EQ sections with a configurable Q-factor, applied per channel individually or to both at once

| A | B |
|------|------------|
| <img width="1876" height="1294" alt="image" src="https://github.com/user-attachments/assets/c5d6fd74-e1ad-4bee-bc38-02b2b4a6d051" /> | <img width="1818" height="1636" alt="image" src="https://github.com/user-attachments/assets/d6ad9d34-c694-41f6-bd89-6deab1791fcf" /> |

**Work in progress:** REW (Room EQ Wizard) integration, to drive automatic room-correction algorithms directly from a measured response.

### How to Get Started

The easiest way is the browser-based [web-installer](https://rbouteiller.github.io/airplay-esp32/getting-started/flashing/) — plug your board in over USB and flash it directly from desktop Chrome, Edge, or Opera. No toolchain, no downloads, no command line. Pick the card that matches your board exactly, because the pinouts differ. Once it's installed, unplug and re-plug the board so it boots into setup mode. Each card also has an **Install beta** button that tracks the project's `staging` branch; beta builds are untested on hardware, and reinstalling the release build restores the board.

If you want to build it yourself, for example to change build settings, you can use [PlatformIO](https://platformio.org/). Install [vscode](https://code.visualstudio.com/) and the [platformio plugin](https://docs.platformio.org/en/latest/integration/ide/vscode.html), then pull the code:

```sh
git clone --recursive https://github.com/rbouteiller/airplay-esp32 && code airplay-esp32
```

When VSCode loads, find the PlatformIO tab in the left navigation and select the environment matching your board. Then run the `Upload Filesystem Image` and `Upload and Monitor` tasks, with the board connected over USB. The filesystem step is required: without it, the web UI and the setup access point are missing.

| Board | ESP32 environment | ESP32-S3 environment |
|---|---|---|
| HiFi-ESP32 | `hifi-esp32-bt` | `hifi-esp32-s3` |
| HiFi-ESP32-Plus | `hifi-esp32-plus-bt` | `hifi-esp32-s3-plus` |
| Loud-ESP32 | `loud-esp32-bt` | `loud-esp32-s3` |
| Louder-ESP32 | `louder-esp32-bt` | `louder-esp32-s3` |
| Louder-ESP32-Plus | `louder-esp32-plus-bt` | `louder-esp32-s3-plus` |
| Louder-ESP32-mini | n/a | `louder-esp32-s3-mini` (or `louder-esp32-s3-mini-uac` for USB audio) |
| Louder-ESP32-Pro | n/a | `louder-esp32-s3-pro` |
| Amped-ESP32 | `amped-esp32-bt` | `amped-esp32-s3` |
| Amped-ESP32-Plus | `amped-esp32-plus-bt` | `amped-esp32-s3-plus` |

The `-bt` environments include Bluetooth A2DP; drop the suffix for a build without it. See the project's [build environments](https://rbouteiller.github.io/airplay-esp32/reference/build-environments/) page for the full list. From the command line, the same two steps are:

```sh
pio run -e louder-esp32-s3 -t upload
pio run -e louder-esp32-s3 -t uploadfs
```

The PlatformIO magic happens now, pulling all the dependencies, platform files, and frameworks, and building a binary for your board. Once it is flashed, all that is left to do is configure WiFi credentials using the built-in access point or connect Ethernet, if you're looking for lower latency.

## Other smart home options

In case you use Domoticz or OpenHAB, or in fact any other system that supports MQTT integration, [Tasmota](https://tasmota.github.io/docs/) is a way to go with ESP32 Audio Devices, which can be integrated into TTS, Media Player, or Web-radio scenarios. Since HiFi-ESP32 and Loud-ESP32 devices only need an I2S signal to work, setting them up would not differ from any other I2S-based device. With Louder-ESP32, it is a little more involved story, but in fact, folks at the Tasmota community did a heavy lifting of porting the I2C driver, and since mid-2025, it is a simple template that can be applied in a few clicks.

Unfortunately, the default configuration of the tasmota firmware would not include I2S by default; building firmware from source is required (which makes it more fun, if you ask me). Below is an instruction that I did test with the Louder-ESP32-S3 board (Non-S3 model will require only minor adjustments along the way)

### Building Tasmota with I2S support

| # | Description  | Image
|---|---|---|
| 1 | Pull the source code from the official repo. It is a [Platformio](https://platformio.org/) project, so if you didn't have it before, [install](https://platformio.org/platformio-ide) it now <br/> `git clone https://github.com/arendst/Tasmota/` | 
| 2 | In the code repository find a file named `user_config_override.h`, and add `USE_I2S_ALL` macro right before closing `#endif` | <img width="833" height="641" alt="image" src="https://github.com/user-attachments/assets/af259c97-151f-4233-892a-91ce4796a51c" />
| 3 | Build and flash using the conifguration named `tasmota32s3` for the S3 model, or `tasmota32` for classic ESP32 | <img width="896" height="638" alt="image" src="https://github.com/user-attachments/assets/e7eec814-7f1f-4bcd-b751-ae37d487594e" />
| 4 | Your device will need to connect to a Wi-Fi network, and you do this as usual by connecting to a Wi-Fi hotspot and providing wifi credentials | 

### Connect to the MQTT broker

This step will depend on your specific setup, but since I have Home Assistant, I'll document the steps I had to do in the HA installation I have. Other brokers will fundamentally need the same steps, but clearly every system would have its own specific steps to take.

| # | Description  | Image
|---|---|---|
| 1 | Install the MQTT broker into HA by installing the MQTT Addon. As soon as it is installed, it will use the HA user database, so credentials will be configured elsewhere | <img width="1153" height="572" alt="image" src="https://github.com/user-attachments/assets/468ade87-d9d4-45fb-9aa5-fff0d1e7ab18" />
| 2 | Add `mqtt_user` in the HA User list. Keep the password nearby, as we will need it to connect the ESP32 device to the broker | <img width="1103" height="570" alt="image" src="https://github.com/user-attachments/assets/04e41f62-3177-4d78-83c4-796bee8dbe7c" />
| 3 | Add MQTT integration to the HA. It will autodiscover the local MQTT broker and connect automatically | <img width="1130" height="568" alt="image" src="https://github.com/user-attachments/assets/5c9bbe95-87b1-4e91-bf82-fa11e9288a6e" />
| 4 | Add Tasmota integration to the HA. At this point, it will only connect to MQTT, but it will not find any devices just yet | <img width="1146" height="570" alt="image" src="https://github.com/user-attachments/assets/a580d9bd-e252-4a1e-aa3c-e4fd9ffe9162" />

### Connect Louder-ESP32 to the MQTT broker

| # | Description  | Image
|---|---|---|
| 1 | Find out your device IP address (either from Serial logs or from your WiFi router), since we would need to access its web-UI to configure the device | <img width="983" height="247" alt="image" src="https://github.com/user-attachments/assets/db9e834d-98d3-4ad0-936e-4295b8d2b653" />
| 2 | Navigate to Configure > MQTT section and update your MQTT host, user, and password settings | <img width="944" height="648" alt="image" src="https://github.com/user-attachments/assets/c5fda7dd-7106-4edb-9fc1-5c62c0024701" />
| 3 | After the device restarts, it should be able to connect to the broker. This can be confirmed in the Tasmota integration, as it will discover a new device now. | <img width="1135" height="600" alt="image" src="https://github.com/user-attachments/assets/d6864ec6-af29-445a-b327-2ca752d904a9" />
| 4 | Navigate to Configure > Auto-conf section and apply `Louder-ESP32S3` config. After the device restarts, you're all set. | <img width="1029" height="630" alt="image" src="https://github.com/user-attachments/assets/fd241d26-5c22-4a3a-9291-35916d8f2b43" />

### Testing audio playback with MQTT controls

| Description  | Image
|---|---|
| Using the commands described [here](https://tasmota.github.io/docs/I2S-Audio/#internal-dac) you can control device playback | <img width="1104" height="603" alt="image" src="https://github.com/user-attachments/assets/e2320f99-421b-4deb-8ff0-4c58ec196106" />
| Start web-radio plaback <br /> topic: `cmnd/tasmota_XXXXXX/i2swr`, payload: `http://192.168.1.48:18000/bb` | <img width="1024" height="341" alt="image" src="https://github.com/user-attachments/assets/fc289526-67ed-4982-9882-d2d6f254203c" />
| Stop playback <br/> topic: `cmnd/tasmota_XXXXXX/i2swr`, payload: `` | <img width="1030" height="340" alt="image" src="https://github.com/user-attachments/assets/ae931d9f-715c-422e-aa49-dec72ef45675" />
| Change volume <br/> topic: `cmnd/tasmota_XXXXXX/i2sgain`, payload: `85` | <img width="1021" height="338" alt="image" src="https://github.com/user-attachments/assets/a2ecc8ca-dade-4b19-a29d-2e0bbd7ac0b0" />
| Commands `I2SRtttl` and `I2Ssay` didn't work for me, unfortunately. I didn't have time yet to figure out what the issue is.

## Standalone Snapclient

Snapcast is a multi-room audio player that synchronizes playback across multiple devices, ensuring that audio streams play simultaneously in perfect sync. It consists of a server, which distributes audio streams, and clients, which receive and play the audio.

**Standalone Snapclient is now available for all Esparagus boards.** The main implementation ([ESP32 Snapclient](https://github.com/CarlosDerSeher/snapclient)) is an ESP32 port of the Snapcast client. An installer repository maintained by me ([Esparagus Snapclient](https://github.com/sonocotta/esparagus-snapclient)) contains pre-configured settings for all Esparagus boards as well as a web-installer project.

The [web-installer](https://sonocotta.github.io/esparagus-snapclient/) allows you to flash snapclient firmware using nothing but a browser - no additional software required. Once flashed, the Snapcast server will be auto-discovered on the same network (it can be hosted on Music Assistant, a standalone Raspberry Pi, or any other compatible server).

### Snapclient benefits

- **Perfect multi-room synchronization** - All speakers play in perfect sync across multiple rooms, similar to Sonos but with better accuracy
- **Zero configuration** - Auto-discovers Snapcast servers on the network
- **Browser-based flashing** - No need to install any tools, flash directly from the web
- **Low latency** - Optimized for minimal audio delay
- **Flexible server options** - Works with Music Assistant, standalone servers, or DIY Raspberry Pi setups
- **Cost-effective** - Build a whole-home audio system at a fraction of commercial solutions
- **Possibility to mix up client with diffrent architecture** - ESP32 side-by-side with Raspberries, etc.

## Flashing ESP32-S3

ESP32-S3 boards have two ways of firmware update: (1) similarly to classic ESP32, they can be flashed over built-in UART, or (2) uniquely for S3, over built-in USB host controller. Since it is firmware-controlled, it may be disabled if not used (or, more commonly, not available with factory default empty firmware). When an unflashed ESP32-S3 device comes into a boot loop, with a USB-CDC device appearing and disappearing every second, and **requires a special flashing initialisation sequence to get flashed**:

- Press the IO0 (FLASH) button and keep it pressed
- Press and release the RESET button, then release the FLASH button last
- ESP32-S3 will enter download mode, and the USB-CDC device will appear and stay available
- Run flashing routine as usual, either through web-serial or `esp_tool`
- This time, it is not possible to reboot the device over USB, so press RESET once more
- Device will boot normally into firmware, and if USB-CDC is enabled in the firmware, you will be able to flash it normally, download mode and reset sequence will work over USB.
- If you manage to flash firmware without USB-CDC support, you need to go through the above sequence once more

## Hardware

Please visit the [hardware](/hardware/) section for board schematics and PCB designs. Note that PCBs are shared as multi-layer PDFs.

<details>
  <summary>First generation docks</summary>

![image](https://user-images.githubusercontent.com/5459747/225272625-777fa75d-bccc-427c-a861-e01784543c87.png)

### ESP Audio Solo

| Image  | Legend  |
|---|---|
| ![image](https://user-images.githubusercontent.com/5459747/225284415-e778cd0f-4549-46fb-a25a-a7e58b23b6f8.png) | ![image](https://user-images.githubusercontent.com/5459747/225284233-da43e71b-976a-4356-a562-d97d42c3e817.png) [MAX98357](https://www.analog.com/en/products/max98357a.html) DAC <br/> ![image](https://user-images.githubusercontent.com/5459747/225284300-ff5c3ced-1a0f-4658-bafc-9b5ab7c43811.png) Speaker Terminal  |

### ESP Audio Duo

| Image  | Legend  |
|---|---|
| ![image](https://user-images.githubusercontent.com/5459747/225284680-72c9de9e-d5bc-4b68-9aa6-d070b52da3e0.png) | ![image](https://user-images.githubusercontent.com/5459747/225284233-da43e71b-976a-4356-a562-d97d42c3e817.png) [MAX98357](https://www.analog.com/en/products/max98357a.html) DAC <br/> ![image](https://user-images.githubusercontent.com/5459747/225284300-ff5c3ced-1a0f-4658-bafc-9b5ab7c43811.png) Speaker Terminals <br/> ![image](https://user-images.githubusercontent.com/5459747/225284781-8a9ab413-24d4-49c4-b7b6-f21593f564be.png) 8MB PSRAM IC  |

### HiFi-ESP

| Image  | Legend  |
|---|---|
| ![image](https://user-images.githubusercontent.com/5459747/225285266-be88b0ee-0d24-4246-86ed-d6f48b8b53f0.png) | ![image](https://user-images.githubusercontent.com/5459747/225284233-da43e71b-976a-4356-a562-d97d42c3e817.png) [PCM5100A](https://www.ti.com/product/PCM5100A) DAC <br/> ![image](https://user-images.githubusercontent.com/5459747/225284300-ff5c3ced-1a0f-4658-bafc-9b5ab7c43811.png) Speaker Terminals <br/> ![image](https://user-images.githubusercontent.com/5459747/225284781-8a9ab413-24d4-49c4-b7b6-f21593f564be.png) 8MB PSRAM IC <br/> ![image](https://user-images.githubusercontent.com/5459747/225285323-7fb37cfd-da4e-4ec3-bc1e-34ffdee6af7e.png) Ultra-Low noise LDO 3V3 Voltage regulator |

### Louder ESP

| Image  | Legend  |
|---|---|
| ![image](https://user-images.githubusercontent.com/5459747/225285681-2a0c9948-7879-4eba-aa25-e042851eddf0.png) | ![image](https://user-images.githubusercontent.com/5459747/225284233-da43e71b-976a-4356-a562-d97d42c3e817.png) [TAS5805M](https://www.ti.com/product/TAS5805M) DAC <br/> ![image](https://user-images.githubusercontent.com/5459747/225284300-ff5c3ced-1a0f-4658-bafc-9b5ab7c43811.png) Speaker Terminals <br/> ![image](https://user-images.githubusercontent.com/5459747/225284781-8a9ab413-24d4-49c4-b7b6-f21593f564be.png) 8MB PSRAM IC <br/> ![image](https://user-images.githubusercontent.com/5459747/225285323-7fb37cfd-da4e-4ec3-bc1e-34ffdee6af7e.png) 3V3 Drop-Down voltage regulator (powers ESP32) <br/> ![image](https://user-images.githubusercontent.com/5459747/225285837-a7c99f60-7faa-4250-8168-b10ac963df1c.png) Input Voltage terminal |
| ![image](https://github.com/sonocotta/esp32-audio-dock/assets/98712315/6de133de-de03-4f95-bf70-996191733ec4) (REV B, C, D) |![image](https://user-images.githubusercontent.com/5459747/225284233-da43e71b-976a-4356-a562-d97d42c3e817.png) [TAS5805M](https://www.ti.com/product/TAS5805M) DAC <br/> ![image](https://user-images.githubusercontent.com/5459747/225284300-ff5c3ced-1a0f-4658-bafc-9b5ab7c43811.png) Speaker Terminals <br/> - 8MB PSRAM IC (Hidden under ESP32 module) <br/> - 3V3 Drop-Down voltage regulator (powers ESP32, hidden under ESP32 module) <br/> ![image](https://user-images.githubusercontent.com/5459747/225285837-a7c99f60-7faa-4250-8168-b10ac963df1c.png) Input Voltage terminal 

</details>

### HiFi-ESP32

| ESP32  | ESP32-S3
|---|---|
| ![image](https://github.com/user-attachments/assets/6cb02a5b-a0ef-4dce-b101-1cd92f6addc8)  | ![image](https://github.com/user-attachments/assets/17c488ec-65b1-46df-a6f6-c0abaa99830c)  |

### Loud-ESP32

| ESP32  | ESP32-S3
|---|---|
| ![image](https://github.com/user-attachments/assets/eb558181-9d9a-4b62-9acb-b8de41450554) | ![image](https://github.com/user-attachments/assets/99a27eb2-72de-4a96-8b84-8d4426176222)

### Amped-ESP32

| ESP32  |
|---|
| ![image](https://github.com/user-attachments/assets/6fd602a7-909f-4b33-8be1-623d2fec443b) |

### Amped-ESP32 with TPA3118/TPA3128 amp

Originally, I used the TPA3110 amp with Amped Esparagus and Amped-ESP32 boards for its simplicity and availability. The only issue with TAP3110 is that it lacks the MUTE pin. It does have an STBY pin, but as it turned out, it is not pop-free, meaning each time you switch it on and off, the amp makes a loud pop in the speakers. I tried changing the level slowly, but it didn't help.

Help came with a newer TPA3128 amp with revision H of the Amped-ESP32

- It does have a true MUTE pin, and now it is software-controlled on Amped-ESP32. It means that the board starts dead-quiet, and it stays quiet when the audio is paused
- MUTE pin also disables PCM5100 DAC on rev H, so line-out is also dead quiet (not that it was noise before, but why not?)
- It can work with 4.5V, so it plays even when powered from a simple USB-C, similar to Louder-ESP32. TPA3110 needs at least 8V to spin up
- TPA3128 has a marginally better audio quality, as they say. I cannot hear the difference 😉

<img width="1291" height="864" alt="image" src="https://github.com/user-attachments/assets/448377ee-ece4-443a-9b6c-31874d50568b" />

⚠️ TPA3128 boards default to 1SPW modulation, which causes audible pops when exiting MUTE and a quiet static noise afterward. See [errata: TPA3128 1SPW modulation pop and static noise issue](/errata/tpa3128-1spw-pop-noise.md) for a permanent hardware fix.

On the latest revisions I'm switching over to the TPA3118 amp, replacing TPA3128 for a few reasons:

- MUTE schematic is updated to slow down voltage ramping speed on turn on – this helps reduce pop noise to “I can no longer hear it” level
- Modulation is hardwired to BD (1SPW is more efficient, but caused pops as well)
- Gain is fixed at a 20dB level – also helps with pops
- I added a band-pass input filter network to make sure it is noise-free.

### Louder-ESP32

| ESP32  | ESP32-S3
|---|---|
| ![DSC_0013_small JPG-mh](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/c4947d1b-76f1-468b-81d9-68b46ef42851) | ![DSC_0012_small JPG-mh](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/6716a624-e44d-4f83-a8ee-91ab67b8411a)

### Optional SPI Ethernet module

<img width="683" height="503" alt="image" src="https://github.com/user-attachments/assets/b516aab9-523e-4f01-b800-3fe5cce835ec" />

Every board has a header that allows for soldering in a W5500 SPI Ethernet module, which is very easy to find. The only downside is that with the module installed, the board will not fit the case, unless it is cut to accommodate extra height.

| HiFi-ESP32(S3) | Loud-ESP32(S3) | Louder-ESP32(S3) |
|---|---|---|
| <img width="1617" height="1179" alt="image" src="https://github.com/user-attachments/assets/b0c6dc85-7414-4244-bbca-1375b61d7a86" /> | <img width="1998" height="1197" alt="image" src="https://github.com/user-attachments/assets/c0b206b9-f23f-4edf-a3bd-efd235f33c19" /> | <img width="3540" height="2438" alt="image" src="https://github.com/user-attachments/assets/46dbbbcc-cb32-4a48-a6e1-2984f17b282d" />

| Louder-ESP32-Plus | Amped-ESP32-Plus
|---|---|
| <img width="1705" height="1164" alt="image" src="https://github.com/user-attachments/assets/ba26decd-a051-439a-89be-98a4ac5d5650" /> | <img width="1713" height="1179" alt="image" src="https://github.com/user-attachments/assets/c3046102-3f63-46a8-a94c-2e7d6d739e8e" /> |  

squeezelite-esp32 nvs settings that you need to apply to enable it

```
# ESP32
eth_config = model=w5500,cs=5,speed=20000000,intr=35,rst=14
spi_config = mosi=23,clk=18,host=2,miso=19
```

```
# ESP32S3
eth_config = model=w5500,cs=10,speed=20000000,intr=6,rst=5
spi_config = mosi=11,clk=12,host=2,miso=13
```

### BTL and PBTL mode (Louder and Amped boards)

The [TAS5805M DAC](https://www.ti.com/lit/ds/symlink/tas5805m.pdf) DAC used on Louder boards, and the [TPA3110D2](https://www.ti.com/product/TPA3110D2) / [TPA3128](https://www.ti.com/product/TPA3138D2) amplifiers used on Amped boards support PBTL (Parallel BTL), also known as bridge mode. In practice, this lets the amplifier deliver roughly double the current capability into a single speaker, enabling higher output power when paired with a lower-impedance load.

A common misconception is that switching to PBTL will automatically double the power into the same speaker you used in normal 2-channel BTL/stereo mode. It won’t. Even in stereo BTL operation, each channel already drives the speaker across the full supply voltage (VCC), so the power is limited by both the supply voltage and the current capability of each output driver.

In PBTL mode, both channels are paralleled and drive the same signal, effectively doubling the current capability. This allows you to safely connect a lower-impedance speaker, which is what actually increases the possible output power. If you keep the same speaker impedance you used in stereo mode, you only balance the load between the drivers — you do not gain additional output power.

Summary:
- Use 3–4 Ω speakers in PBTL mode for optimal performance
- Use 6–8 Ω speakers in standard BTL (stereo) mode

This ensures the amplifier can operate efficiently and deliver its intended power without overloading the output drivers.

In either scenario, you'd need to inform DAC/AMP to change modulation for PBTL mode (via I2C command or physical pins) and connect speakers "across" channels, so both channel drivers can contribute. This can be done in 2 alternative ways:

| Desc  | Image |
|---|---|
| Bridge outputs before the speaker connector either with jumpers or solder bridges, use (either) single wire for each speaker terminal | <img width="501" height="378" alt="image" src="https://github.com/user-attachments/assets/9d54fd37-cc08-4dd4-a765-53ece6b9317d" /> |
| More recent boards introduce solder bridges instead of jumpers | <img width="517" height="470" alt="image" src="https://github.com/user-attachments/assets/8cc62052-ddee-464c-9f8c-b653194cbdce" /> |
| Wire both outputs of the speaker terminals together | <img width="501" height="376" alt="image" src="https://github.com/user-attachments/assets/47cceff1-32d0-40cb-96f3-d1cea6bef2ca" /> |

#### Power figures (comparison of BTL and PBTL modes)

| DAC  | BTL (4Ω) | BTL (8Ω) | PBTL (3-4Ω) |
|---|---|---|---|
| TAS5805M | <img width="413" height="333" alt="image" src="https://github.com/user-attachments/assets/0d166711-277b-4910-9a25-13e60922804f" /> | <img width="413" height="294" alt="image" src="https://github.com/user-attachments/assets/199e066e-c770-4f3f-8310-723737ad6e0e" /> | <img width="413" height="314" alt="image" src="https://github.com/user-attachments/assets/f38bd0f2-37fb-4810-bd82-68bc66eaf1c9" /> | 
| TPA3110  | <img width="417" height="329" alt="image" src="https://github.com/user-attachments/assets/7540a54c-de87-4970-b6be-6bf104a5fd19" /> | <img width="416" height="339" alt="image" src="https://github.com/user-attachments/assets/dd599927-7027-4576-8ae7-92e1bf6eadf9" /> | <img width="418" height="327" alt="image" src="https://github.com/user-attachments/assets/bf7d8604-27f3-411a-83a9-4aaf9ff8d739" /> | 
| TPA3128 | <img width="418" height="288" alt="image" src="https://github.com/user-attachments/assets/94de8cb3-1490-408d-893a-123cd244ace5" /> | <img width="417" height="288" alt="image" src="https://github.com/user-attachments/assets/02ebc1d8-0c1d-4b9c-9b53-e57e81a4a5a3" />| <img width="416" height="302" alt="image" src="https://github.com/user-attachments/assets/cf155c76-13c7-4c4f-afab-0c5f525695bd" /> | 

#### Louder-ESP32 and Louder-ESP32-Plus (recent revisions)

Physical connections that need to be done on the board's back side (using solder bridges - normally open bridges to be closed for PBTL mode).

<img width="1123" height="855" alt="image" src="https://github.com/user-attachments/assets/572aa991-f660-4d96-8da8-e6ca2e8770fc" />

Note that apart from physical bridges, it also needs Bridge mode to be enabled via I2C command (see below)

#### Amped TPA3110 Amp

Physical connections that need to be done on the board (using solder bridges - normally open bridges to be closed for PBTL mode).
<img width="730" height="481" alt="image" src="https://github.com/user-attachments/assets/c1e7c5db-df2e-4813-84a5-9e839e970c2a" />

Both drivers will play RIGHT channel signal

#### Amped TPA3128 Amp

<img width="724" height="477" alt="image" src="https://github.com/user-attachments/assets/1e2a686b-2bb2-4480-a439-a23535240f7b" />

Both drivers will play RIGHT channel signal

#### Louder TAS5805M DAC

The most important step is to inform the Amp to change the modulation in the first place via the I2C command. In the case of sqeezelite DAC control set value is the following:
```
dac_controlset: `{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}`
```
compared to the default:
```
dac_controlset: `{"init":[{"reg":3,"val":2},{"reg":3,"val":3}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}`

```
One can test audio with a single speaker connected between L and R terminals (plus on one side and minus on the other). Optionally, jumpers on the board will effectively connect the second driver in parallel, doubling the current capability.

Important point: this simple setup will send only the RIGHT channel to the output; that’s just how the basic DAC setup works. In case you want true mono (LEFT + RIGHT)/2 or pure RIGHT or LEFT audio, you need to apply a mixer configuration. Full config looks like below (thanks @frdfsnlght for helping me [here](https://github.com/sonocotta/esp32-audio-dock/issues/27))

Single speaker (PBTL mode), TRUE MONO mix (L+R)/2:

| TAS5805M | TAS5825M |
|----------|----------|
| `{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4},{"reg":0,"val":0},{"reg":127,"val":140},{"reg":0,"val":41},{"reg":24,"val":[0,64,38,231]},{"reg":28,"val":[0,64,38,231]},{"reg":32,"val":[0,0,0,0]},{"reg":36,"val":[0,0,0,0]},{"reg":0,"val":0},{"reg":127,"val":0}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}` | `{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4},{"reg":0,"val":0},{"reg":127,"val":140},{"reg":0,"val":11},{"reg":20,"val":[0,64,38,231]},{"reg":24,"val":[0,64,38,231]},{"reg":28,"val":[0,0,0,0]},{"reg":32,"val":[0,0,0,0]},{"reg":0,"val":0},{"reg":127,"val":0}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}`

Single speaker (PBTL mode), RIGHT input only:

| TAS5805M | TAS5825M |
|----------|----------|
|`{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4},{"reg":0,"val":0},{"reg":127,"val":140},{"reg":0,"val":41},{"reg":24,"val":[0,128,0,0]},{"reg":28,"val":[0,0,0,0]},{"reg":32,"val":[0,0,0,0]},{"reg":36,"val":[0,0,0,0]},{"reg":0,"val":0},{"reg":127,"val":0}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]} ` | `{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4},{"reg":0,"val":0},{"reg":127,"val":140},{"reg":0,"val":11},{"reg":20,"val":[0,128,0,0]},{"reg":24,"val":[0,0,0,0]},{"reg":28,"val":[0,0,0,0]},{"reg":32,"val":[0,0,0,0]},{"reg":0,"val":0},{"reg":127,"val":0}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}`

Single speaker (PBTL mode), LEFT input only:

| TAS5805M | TAS5825M |
|----------|----------|
|`{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4},{"reg":0,"val":0},{"reg":127,"val":140},{"reg":0,"val":41},{"reg":24,"val":[0,0,0,0]},{"reg":28,"val":[0,128,0,0]},{"reg":32,"val":[0,0,0,0]},{"reg":36,"val":[0,0,0,0]},{"reg":0,"val":0},{"reg":127,"val":0}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}` | `{"init":[{"reg":3,"val":2},{"reg":3,"val":3},{"reg":2,"val":4},{"reg":0,"val":0},{"reg":127,"val":140},{"reg":0,"val":11},{"reg":20,"val":[0,0,0,0]},{"reg":24,"val":[0,128,0,0]},{"reg":28,"val":[0,0,0,0]},{"reg":32,"val":[0,0,0,0]},{"reg":0,"val":0},{"reg":127,"val":0}],"poweron":[{"reg":3,"val":3}],"poweroff":[{"reg":3,"val":0}]}`

Physical connections:

| Image  | Legend |
|---|---|
| Stereo Mode - leave open | <img width="574" height="410" alt="image" src="https://github.com/user-attachments/assets/a4d4d40d-47bb-4364-82d8-b0ebd9a240bc" /> |
| (Option A) Mono (PBTL) Mode, close horizontally | <img width="590" height="438" alt="image" src="https://github.com/user-attachments/assets/c6490d23-f573-4e78-8ee0-3fdb05a51353" />
| (Option B) Mono (PBTL) Mode, close bridges (recent revisions) | <img width="836" height="674" alt="image" src="https://github.com/user-attachments/assets/442394a9-2c0d-4a4d-84f6-a05786822c54" />
| (Option C) Close at the speaker | <img width="587" height="437" alt="image" src="https://github.com/user-attachments/assets/e7fdc59c-7a21-4f32-949f-3f78653e6935" />

### TAS5805M DSP capabilities

The TAS5805M DAC has a very powerful DSP, which allows doing lots of data processing on the silicon, that otherwise would take a considerable part of your CPU time. As of the moment of writing, it is mostly an undiscovered part of the DAC, since, unfortunately, TI is not making it very easy for developers. (A minute of complaint) To be more specific, you need to be (A) a proven hardware manufacturer to get access to the configuration software, namely PurePath. (B) You need to apply for a personal license and go through an approval process, and after a few weeks of waiting, you get access to the DAC configuration you asked for. (C) You find out that it will work with TI's own evaluation board, which will set you back $250 if you'd be able to find one. Otherwise, all you have is a list of I2C commands that you need to transfer to the device at your own cost. No wonder no one knows how to use it.

But moanings aside, what do you get after:

- Flexible input mixer with gain corrections
- 15 EQ with numerous filter configurations
- 3-band Dynamic Range Compression with flexible curve configuration
- Automatic Gain Limiter with flexible configuration
- Soft clipper
- and a few other things

At this moment, it is very experimental. In the perfect world, you should be able to adjust all of those settings to make your speaker-enclosure setup work the best it can, and even apply your room factors into the equation. But with the above disclaimer, I can only deliver a limited set of configurations corresponding to the most common use cases:

- Stereo mode with enabled DRC (Loudness) and AGL settings
- Full range Mono mode with DRC (Loudness) and AGL settings
- Subwoofer Mono mode with a few filter frequency options
- Bi-Amp configuration with a few crossover frequency options

All of the above are available right now for experimentation. I'm keen to hear your feedback while I move forward with porting this to other software options

- [X] - Bare [I2S TAS5805M library](https://github.com/sonocotta/esp32-tas5805m-dac)
- [X] - [espragus-snapclient](https://sonocotta.github.io/esparagus-snapclient/) with self-hosted UI (WIP)
- [X] - [ESPHome driver](https://github.com/mrtoy-me/esphome-tas5805m) with UI in the Home Assistant
- [ ] - [squeezelite-esp32](https://sonocotta.github.io/esp32-audio-dock/)

### Louder-ESP32 and Amped-ESP32 power considerations

The power adapter requirements depend on the **speaker power rating** and **impedance**.  
Since the amplifier (DAC) operates at roughly **80% efficiency**, use the following method to determine the minimum voltage and current required.

**Calculate the Required Voltage (per channel)**

1. Take the **rated power** of one speaker (e.g., **10 W** for a 2×10 W setup).
2. Take the **speaker impedance** (e.g., **8 Ω**).
3. Compute the **RMS voltage** needed to deliver that power:
   `V_RMS = sqrt(P * R)`

   For a 10 W, 8 Ω speaker:
   `V_RMS = sqrt(10W * 8Ohm} = ~9V`

4. This RMS value is your **minimum supply voltage per channel**.

**Calculate the Required Current (including efficiency)**

1. Use the RMS voltage from Step 1.
2. Compute the **output current per channel**:
   `I_out = V_rms / R`

   For 9 V RMS into 8 Ω:
   `I_out = 9V / 8Ohm = ~1.2A`

3. Adjust for amplifier efficiency (≈ 80%) to determine **input current**.
4. Multiply by the number of channels (e.g., **2 channels**).
5. Round up for safety and headroom.

**Example:**  
Two 10 W, 8 Ω speakers → `≈ 1.2 A per channel × 2 ≈ 2.4 A`, rounded up to **3 A total**.

**Final Result**

For a pair of **10 W / 8 Ω** speakers, you need a power adapter rated for at least:

- Voltage: **~9 V**
- Current: **3 A** total  
- Power: **25..30 W**

It is not recommended to go *far beyond* the voltage your speakers can handle; otherwise, the amp will blow your speakers in no time. Using 12V power source with 9V requirement probably will be totally fine, but getting 20V power source for 10W speakers is a waste of budget and added risk.

#### Connector specs

[Barrel jack used](https://www.lcsc.com/product-detail/AC-DC-Power-Connectors_XKB-Connectivity-DC-044D-2-5A-2-0-SMT_C397342.html) is spaced at 6mm hole/2mm pin, which is typically 5.5/2.5mm jack on the male side. 

![image](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/0b18f215-e4ce-4335-9217-d8859566c3a4)

The screw terminal is connected in parallel to the barrel jack; you can use either interchangeably.

On the latest boards (starting from Amped-ESP32), I switched to [barrel jack with thick middle pin](https://jlcpcb.com/partdetail/XUNPU-DC_044AA250/C720576) with a **2.5mm pin**, it’s a bit unusual but still common enough in the laptop world. It is far more comfortable in handling high currents, and importantly, much more sturdy and resistant to desoldering. 

![image](https://github.com/user-attachments/assets/59acba9e-b447-4724-a6a1-bf777f053787)

#### Recommended models

|  Model | Image |
|---|---|
| [19V 3.42A 65W 5.5X2.5mm AC Laptop Power adapter Charger For ASUS](https://pl.aliexpress.com/item/1005005541362473.html) | <img width="803" height="621" alt="image" src="https://github.com/user-attachments/assets/e1305d1d-d7bf-4c28-8bc0-8a373fd93265" />


#### Efficiency

I performed Louder-ESP32 board load tests to analyze the thermal stability of the board under maximum load. These tests output a 100Hz sin-wave with a close to rail-to-rail signal (adjusting volume and gain) into an 8-Ohm load (both BD and 1SPW modulation). I started testing with bare naked DAC. As soon as I reached the point where DAC was entering thermal shutdown, I added a small radiator on top, and once more, a larger radiator on the back side (where the thermal pad is connected to the ground plane)

| SIN wave, 100 Hz |  |  | BD-mode |  |  |  |  |  |  | 1-SPW mode |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| VCC, V | Speaker voltage | Ratio | Speakers power RMS, W | Consumed power, W | Efficiency, % | Losses, W | Naked chip, 1min run | Heat Sink 10x15mm (top cover) | Heat sink 32x32mm(back side) | Speaker voltage | Speakers power RMS, W | Consumed power, W | Efficiency, % | Losses, W | Naked chip, 1min run | Heat Sink 10x15mm (top cover) | Heat sink 32x32mm(back side) |
| 5 | 3.09 | 1.62 | 2.4 | 3.2 | 75% | 0.8 | stable | - | - | 3.09 | 2.4 | 3.1 | 76% | 0.7 | stable | - | - |
| 6 | 3.47 | 1.73 | 3.0 | 4.0 | 75% | 1.0 | stable | - | - | 3.49 | 3.0 | 3.9 | 78% | 0.9 | stable | - | - |
| 7 | 3.92 | 1.78 | 3.8 | 5.0 | 77% | 1.2 | stable | - | - | 4.05 | 4.1 | 5.4 | 77% | 1.3 | stable | - | - |
| 8 | 4.36 | 1.83 | 4.8 | 6.1 | 77% | 1.4 | stable | - | - | 4.37 | 4.8 | 5.9 | 80% | 1.2 | stable | - | - |
| 9 | 5.49 | 1.64 | 7.5 | 9.4 | 80% | 1.9 | stable | - | - | 5.49 | 7.5 | 9.2 | 82% | 1.6 | stable | - | - |
| 10 | 6.48 | 1.54 | 10.5 | 12.8 | 82% | 2.3 | stable | - | - | 6.48 | 10.5 | 12.7 | 83% | 2.2 | stable | - | - |
| 11 | 6.90 | 1.59 | 11.9 | 14.7 | 81% | 2.8 | stable | - | - | 6.90 | 11.9 | 14.2 | 84% | 2.3 | stable | - | - |
| 12 | 7.33 | 1.64 | 13.4 | 16.9 | 80% | 3.4 | stable | - | - | 7.33 | 13.4 | 16.4 | 82% | 3.0 | stable | - | - |
| 13 | 7.64 | 1.70 | 14.6 | 18.8 | 78% | 4.2 | stable | - | - | 7.66 | 14.7 | 18.3 | 80% | 3.7 | stable | - | - |
| 14 | 8.74 | 1.60 | 19.1 | 23.9 | 80% | 4.8 | stable | - | - | 8.74 | 19.1 | 23.2 | 82% | 4.1 | stable | - | - |
| 15 | 9.22 | 1.63 | 21.3 | 27.0 | 79% | 5.7 | OT warning | stable | - | 9.21 | 21.2 | 25.8 | 82% | 4.6 | stable | - | - |
| 16 | 9.70 | 1.65 | 23.5 | 30.0 | 78% | 6.5 | shutdown | OT warning | stable | 9.70 | 23.5 | 28.7 | 82% | 5.2 | OT warning | - | - |
| 17 | 10.28 | 1.65 | 26.4 | 33.0 | 80% | 6.6 | - | shutdown | OT warning | 10.29 | 26.5 | 33.0 | 80% | 6.5 | OT warning | OT warning | - |
| 18 | 11.40 | 1.58 | 32.5 | 41.0 | 79% | 8.5 | - | - | shutdown | 11.37 | 32.3 | 40.2 | 80% | 7.9 | shutdown | OT warning | OT warning |

**Conclusion:** Long-term operation without an additional heatsink is only possible up to VCC=15V. Adding a passive heatsink only helps to sustain 1-2 more volts; more power requires active cooling.

### Speakers selection

When choosing speakers, focus on realistic power ratings rather than the often-inflated numbers printed on labels.

A good reference point is 10 watts at 1% THD (Total Harmonic Distortion) — this provides clean, pleasant audio without noticeable distortion. Many manufacturers, however, market their speakers based on higher distortion levels or theoretical peaks:
	•	Nominal Power (e.g., 20W) — This is often measured at around 10% THD, which produces harsh, phone-like distortion.
	•	Rated or “Maximum” Power (e.g., 40W) — The level a speaker can handle continuously, but without limiting distortion; sound quality is not measured. It is simply a scenario where speaker is used as a room heater.
	•	Peak Power (e.g., 80–100W) — The absolute maximum a speaker can withstand for a very short burst (milliseconds), not suitable for sustained playback.

In short, when a speaker claims “100W,” it typically translates to about 10W of clean, listenable power in real use. Always prioritize low-distortion ratings over inflated wattage numbers for the best listening experience.

### OLED screen

Starting May 2025, all boards will have an OLED screen with a solder-less connector. Originally, I added the OLED header on the back side of the PCB that would require careful and skillful soldering (It is quite nice when using squeezelite since you can get quite a lot with existing plugins and settings). Later on, I managed to find the right model of the screen and corresponding connector for a reasonable price, and decided to equip every board with the connector as standard. 

At this moment, one can simply throw in a compatible OLED screen and use a small strap of double-sided adhesive to fix it mechanically. The final result is a nice and finished look

![DSC_0055](https://github.com/user-attachments/assets/b85551d0-bc2d-4ded-a24b-6ea0d6d0dc68)

#### OLED models

Most of the 64x128 pixel OLED screen models that are very common among hobbyists will use a compatible 30-pin ribbon connector with 0.5mm pin spacing, and they are really easy to find.

|  Model | Image |
|---|---|
| [1.3" OLED Screen 128x64 SH1106 30Pin](https://www.aliexpress.com/item/1005003801387081.html) | <img width="801" height="600" alt="image" src="https://github.com/user-attachments/assets/e83924ba-64b1-4644-8776-cf031597c6ca" />

#### Software side

Although you're free to use it your way, using the pinout above, I'd expect the most common case to be squeezelite, thus here are the steps you'd need to do

| # | Description | Image |
|---|---|---|
| 1 | Update NVS settings in the Web UI (switch to recovery mode first) <br/> `display_config` = `SPI,width=128,height=64,cs=15,reset=32,driver=SH1106` <br/> `spi_config` = `mosi=23,clk=18,host=2,miso=19,dc=4` <br/> You may need to replace `SH1106` with `SSD1306` depending on your model. | ![image](https://github.com/user-attachments/assets/f42af7a5-2fda-42b4-80b6-4ca025bac29b)
| 1 (S3) | In case of ESP32-S3, it is `display_config` = `SPI,width=128,height=64,cs=47,reset=48,driver=SH1106` <br/> `spi_config` = `mosi=11,clk=12,host=1,miso=13,dc=38` | ![image](https://github.com/user-attachments/assets/b374d22f-1ac5-422c-a608-5e370057ff95)
| 2 | In the LMS settings install the `SqueezeESP32` plugin | ![image](https://github.com/user-attachments/assets/5e32f271-cb66-4ea4-8a94-aaf1d0a73c5e)
| 3 | Update each speaker's settings in the LMS, and navigate to `Display` settings | ![image](https://github.com/user-attachments/assets/ac970067-8b98-4294-af9a-80d0274e0558)

### TFT screen 

Since the development of the Sendspin protocol went into the visualisation area, and the latest features allow displaying album art, track status, and progress, I'm replacing the OLED screen with a larger and colorful TFT screen. The first board to receive an upgrade is the Louder-ESP32 Pro board, introducing a 14-pin connector for a ST7789-based 320x240 pixel TFT screen.

|  Model | Image |
|---|---|
| [2.0" TFT Screen 320x240 ST7789 14Pin](https://pl.aliexpress.com/item/1005008463441614.html) | <img width="429" height="573" alt="image" src="https://github.com/user-attachments/assets/e715c9e0-0c9a-4de0-ae75-466400d38e1b" /> |
| [2.4" TFT Screen 320x240 ST7789 14Pin](https://pl.aliexpress.com/item/1005008472996411.html) | <img width="450" height="593" alt="image" src="https://github.com/user-attachments/assets/e78397ea-ad13-45af-8f2b-6377f6f6db7f" /> |


### Case

HiFi-ESP32(S3), Loud-ESP32(S3), Amped-ESP32 and Louder-ESP32(S3) are mechanically compatible with Raspberry Pi 3/4 cases, tested with transparent ones. 

| Hifi-ESP32 | Loud-ESP32 |
|---|---|
| ![DSC_0013](https://github.com/user-attachments/assets/3eb6bb16-e103-40e1-8142-a239dc5271ca) | ![DSC_0019](https://github.com/user-attachments/assets/79b78c61-b6bf-454d-91f6-9eb513bc06d8) | 
| Amped-ESP32 | Louder-ESP32 |
| ![DSC_0007](https://github.com/user-attachments/assets/afc3c4b4-3f50-4755-b970-ad58130ec94d) | ![DSC_0001](https://github.com/sonocotta/esp32-audio-dock/assets/5459747/68d5c2ab-d5f7-4f66-8ff7-4301ddaab7ed)
| Amped-ESP32-Plus | Louder-ESP32-Plus |
| <img width="1659" height="1168" alt="image" src="https://github.com/user-attachments/assets/b3bd1b4c-de88-4931-8385-053f8c57f30c" /> | <img width="1641" height="1141" alt="image" src="https://github.com/user-attachments/assets/a6746d5a-d262-46f7-80f1-ef8902cdfff1" />

Also, community members created a few 3D-printable designs for Louder-ESP32 boards that can be found below 

| #  | Image |
|----|----|
| [#1](https://www.printables.com/model/1469153-improved-parametric-louder-esp32-speaker) | <img width="1039" height="732" alt="image" src="https://github.com/user-attachments/assets/69de75b8-bd5c-46f0-9ffc-cb29446a4a79" />
| [#2](https://www.printables.com/model/1498180-louder-esp32-speaker-cab) | <img width="637" height="781" alt="image" src="https://github.com/user-attachments/assets/d4edd687-3f66-442e-98e6-5052c3b91d84" />
| [#3](https://www.printables.com/model/1268717-louder-esp32-enclosure) | ![image](https://github.com/user-attachments/assets/30842324-77e4-40f5-a326-fcf68f8feed2)
| [#4](https://www.crealitycloud.com/model-detail/case-for-amped-esp32-esp32-s3) | <img width="2428" height="3226" alt="image" src="https://github.com/user-attachments/assets/9e361faf-d407-4fe4-b03a-158d9f54e8bf" />
| [3D Printed Case for HiFi ESP32 Plus](https://makerworld.com/en/models/2611823-hifi-esp32-plus-case#profileId-2882358) | <img width="1080" height="810" alt="image" src="https://github.com/user-attachments/assets/f3f9aa86-7ad1-4ccf-8d29-35b591596efc" />
| [#5](https://www.printables.com/model/1058552-louder-esp32-s3-playeramplifier-case/comments) | ![image](https://github.com/user-attachments/assets/ad4a30d6-953b-461e-b108-9c6155ce2477)
| [#6](https://www.thingiverse.com/thing:7016604) | <img width="639" height="426" alt="image" src="https://github.com/user-attachments/assets/10ba6360-2e99-4690-83a4-fef0e1cad23d" />
| [#7](https://www.thingiverse.com/thing:6333131) | ![image](https://github.com/user-attachments/assets/6e37b6ce-443e-4067-8a7a-e3b49e5e8ad3)
| [#8](https://www.thingiverse.com/thing:6326927) | ![image](https://github.com/user-attachments/assets/cf2983fa-0c92-4798-9cb5-5e4e97d70970)

### Parametric OpenSCAD desktop case

A community member (who asked to remain anonymous) kindly shared a parametric [OpenSCAD](https://openscad.org/) desktop case design, published here for free use. It fits the Louder-ESP32, Louder-ESP32-Plus, Amped-ESP32 and Amped-ESP32-Plus boards as is. Loud-ESP32 and Loud-ESP32-Plus boards should fit with minor adjustments.

| Render | Assembled device |
|----|----|
| <img width="1367" height="872" alt="image" src="https://github.com/user-attachments/assets/dbf5ee06-8894-47db-b341-2bd3e3f7e186" /> | <img width="1036" height="760" alt="image" src="https://github.com/user-attachments/assets/680025e0-f8b5-499e-997b-0695cbff24dc" /> |

The design is a wedge-shaped enclosure that stands on the desk with the front panel facing the user. It is split into a few printable parts:

- **Housing** - the main shell, with a DC barrel jack cutout on the side and four screw channels for M3 screws
- **Housing with terminal** - the same shell with an extra cutout and mounting holes for a speaker terminal plate on the back
- **Front** - the front panel with board mounting standoffs, an OLED screen window, an IR sensor window and embossed text
- **Clamp** - a small bracket that holds the OLED screen against the front panel

Files:

- [Amped_Case.scad](/hardware/3d/Amped_Case.scad) - base design (Amped-ESP32 labeling)
- [Louder_Display.scad](/hardware/3d/Louder_Display.scad) - Louder-ESP32 variant with a taller front panel and display adapter

To export a part, open the file in OpenSCAD, set the `part` variable at the top (`1` - Housing, `2` - Housing with terminal, `3` - Front, `4` - Clamp, `5` - all parts assembled for preview), render (F6) and export to STL. The main dimensions (`X`, `Y` - front panel size, `HF`, `HR` - depth at the top and the bottom, `R` - edge radius, `W` - wall thickness) and the front text (`text1`, `text2`, ...) are defined as variables, so it is easy to adapt the case to your board or your taste. Screw threads are modelled directly in the print, so M3 screws can be driven into the front panel without inserts.

### Louder-ESP32 Pro case

Louder-ESP32-Pro boards are mechanically compatible with aluminum cases for Raspberry Pi 5. The most important components that release heat under heavy operation would be covered by the case heat release pads. On top of that, the board allows connecting a 4-pin fan with speed control and RPM readout, so it can be engaged only when needed.

Due to the Raspberry Pi and the LoRa ESP32-Pro chip size difference, while assembling the case you need to apply 2 changes, compared to the Raspberry Pi case assembly, namely (1) do not apply a heat pad on the ESP32 module itself - it is higher than the original Broadcom CPU; and (2) you need a thicker heat pad on the TAS5825 DAC chip - I use 1mm thick heat pads to get a good thermal contact

|  Model | Image |
|---|---|
| [Raspberry Pi 5 Aluminium Alloy Case](https://pl.aliexpress.com/item/1005006310608527.html) | <img width="1536" height="1078" alt="image" src="https://github.com/user-attachments/assets/4a0fd32e-17af-47b9-80d8-220d21d62b77" /> |


### Louder-ESP32 Mini shell

Since the Louder-ESP32 Mini is designed to fit a standard speaker terminal, a vertical USB-C port was added instead of the more traditional horizontal type. It is highly recommended to protect it from sideways force, which would be common when the cable is inserted. The simplest solution is to use a 3D-printed shell that will protect the board and the USB-C port from mechanical stress.

| 42mm model  | 55mm model |
|----|----|
| <img width="600" alt="image" src="https://github.com/user-attachments/assets/00830aad-fe9e-45ec-b202-29d284efd4d6" /> | <img width="600" alt="image" src="https://github.com/user-attachments/assets/348ec4db-b4ce-4282-916f-faf084f85860" />

You can pull it from the [folder](/hardware/9-louder-esp32-mini/3d/) or pull directly from Tinkercad ([42mm](https://www.tinkercad.com/things/3qzMPw0aLqx-louder-esp32-mini-shell) and [55mm](https://www.tinkercad.com/things/i2f2N5D1MD0-louder-esp32-mini-m-shell) model) and modify if needed. The shell is designed to be printed without support, and it is perfectly okay to print it with PLA plastic or similar material. 

### Louder-ESP32 Mini Speakers Compatibility

Most of the speakers with 42mm or 55mm square terminals would work without any mechanical work needed. Smaller terminals can be extended for Louder-ESP32-mini use with basic mechanical work 

| A  | B  | C |
|----|----|----|
| <img width="1705" height="1219" alt="image" src="https://github.com/user-attachments/assets/4b6c29b4-39c1-49f1-a762-db02f6ad7673" /> | <img width="1710" height="1229" alt="image" src="https://github.com/user-attachments/assets/9736c87d-7d2e-4020-b811-aa89be68a120" /> | <img width="1702" height="1211" alt="image" src="https://github.com/user-attachments/assets/13ac706e-2ca5-4512-b6b6-ea12e18ea986" />
|  <img width="1707" height="1215" alt="image" src="https://github.com/user-attachments/assets/4c033f9b-ea6c-4c0b-afaf-b396689df1d9" /> | <img width="1696" height="1219" alt="image" src="https://github.com/user-attachments/assets/96a33d7f-0d32-46c2-bf76-229216213898" /> | <img width="1483" height="1164" alt="image" src="https://github.com/user-attachments/assets/feaf74de-3b1e-422c-912f-6c199f5ca5ef" />

The main benefit of the 55mm model is an onboard USB PD-trigger chip that allows use with 65W USB-C power adapters. Compared to the 5W limit of the 42mm model, this gives a healthy power headroom when used with larger speakers.

### Louder-ESP32 Mini USB-PD note

While the 55mm variant has a [Hynetek HUSB238](https://www.hynetek.com/uploadfiles/site/219/news/aabbbbdb-48c9-4a44-a6dc-2c15f53282e6.pdf) USB-PD trigger chip, capable of pulling more power from the PD-enabled power adapters (most commonly modern laptop power adapters), there are certain limitations to the way it can be used.

The chip allows two modes of operation: (a) "Dumb" GPIO mode, where voltage is requested via pin configuration and no code is needed; it will work right from the start; and (b) "Smart" mode, where voltage /curent is requested via I2C and reported back to the host.

The default mode of operation of the Louder-ESP32-Mini (55mm) is "Smart" mode, which requires an I2C driver that actively sets the required voltage on start. The ESPhome driver is currently in development ([PR6693](https://github.com/esphome/esphome/pull/6693) and [PR16572](https://github.com/esphome/esphome/pull/16572)) and might be available in the near future, but not today.

However, it is fairly easy to change the mode of operation to GPIO, so it would always require maximum available power from the power adapter. For this, you need to do two changes:

- Cut the I2C line from the MCU - it will set voltage and current to the maximum available
- Remove 1M resistor marked with (*) - it will force GPIO mode

<img width="915" height="635" alt="image" src="https://github.com/user-attachments/assets/6ee621e5-6486-45ed-9ca5-e0ad664559b2" />

If you decide to go with the change, since your software can't trigger higher voltage, I advise not to remove the resistor completely, but disconnect it on one end - this way you can go back to "Smart" mode later on.

## Community projects

If you don't mind showing off your projects, please send me a note or create a PR directly

| #  | Image |
|----|----|
| [V4 - DIY $90 Home Assistant bookshelf speaker for ESPHome & SendSpin or Squeezelite](https://www.reddit.com/r/homeassistant/comments/1u7dtm9/v4_diy_90_home_assistant_bookshelf_speaker_for/) | <img width="1999" height="1794" alt="image" src="https://github.com/user-attachments/assets/c50837c5-185e-4975-9f74-c56d668573f6" />
| [Inexpensive DIY Wi-Fi & BT speaker for Home Assistant audio](https://github.com/undotcom/home-assistant-audio-speaker-v2/) | ![image](https://github.com/undotcom/home-assistant-audio-speaker-v2/raw/main/images/low_cost_home_assistant_speaker_audio_tts_notifications.jpg)
| [DIY WiFi & BT audio speaker for Home Assistant, modify prebuilt 3D printed speaker](https://www.reddit.com/r/homeassistant/comments/1qw1gg6/diy_wifi_bt_audio_speaker_for_home_assistant/) | <img width="1080" height="810" alt="image" src="https://github.com/user-attachments/assets/5fddea3c-2f5b-402f-8db7-8e7bb75767db" />


## Where to buy

You may support my work by ordering these products at Lectronz, Elecrow, and Tindie
- HiFi-ESP32 at [Lectronz](https://lectronz.com/products/hifi-esp32), [Elecrow](https://www.elecrow.com/hifi-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32/)
- HiFi-ESP32-Plus at [Lectronz](https://lectronz.com/products/hifi-esp32-plus), [Elecrow](https://www.elecrow.com/hifi-esp32-plus.html), and [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32-plus/)
- HiFi-ESP32-Input at [Tindie](https://www.tindie.com/products/sonocotta/hifi-esp32-input/)
- Loud-ESP32 at [Lectronz](https://lectronz.com/products/loud-esp32), [Elecrow](https://www.elecrow.com/loud-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/loud-esp32/)
- Loud-ESP32-Plus at [Lectronz](https://lectronz.com/products/loud-esp32-plus), Elecrow (coming soon), and [Tindie](https://www.tindie.com/products/sonocotta/loud-esp32-plus/)
- Louder-ESP32 at [Lectronz](https://lectronz.com/products/louder-esp32), [Elecrow](https://www.elecrow.com/louder-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32/)
- Louder-ESP32-Mini at [Lectronz](https://lectronz.com/products/louder-esp32-mini), [Elecrow](https://www.elecrow.com/louder-esp32-mini.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32-mini/)
- Louder-ESP32-Plus at [Lectronz](https://lectronz.com/products/louder-esp32-plus), [Elecrow](https://www.elecrow.com/louder-esp32-plus.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32-plus/)
- Louder-ESP32-Pro at [Lectronz](https://lectronz.com/products/louder-esp32-pro), [Elecrow](https://www.elecrow.com/louder-esp32-pro.html), and [Tindie](https://www.tindie.com/products/sonocotta/louder-esp32-pro/)
- Amped-ESP32 at [Lectronz](https://lectronz.com/products/amped-esp32), [Elecrow](https://www.elecrow.com/amped-esp32.html), and [Tindie](https://www.tindie.com/products/sonocotta/amped-esp32/)
- Amped-ESP32-Plus at [Lectronz](https://lectronz.com/products/amped-esp32-plus), [Elecrow](https://www.elecrow.com/amped-esp32-plus.html), and [Tindie](https://www.tindie.com/products/sonocotta/amped-esp32-plus/)

[HiFi-ESP32-Input](#hifi-esp32-input) is a first run for beta testers, so it is on Tindie only for
now.

## Errata

- [TPA3128 1SPW modulation pop and static noise issue](/errata/tpa3128-1spw-pop-noise.md)
- [Amped-ESP32-Plus muffled sound caused by wrong DAC output filter capacitors](/errata/amped-esp32-plus-dac-filter-caps.md)
