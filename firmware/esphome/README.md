# ESPHome Firmware Configurations

This directory contains ESPHome firmware configurations for all ESP32 Audio Dock devices. Each device has multiple configuration variants optimized for different use cases.

## Table of Contents

- [ESPHome Firmware Configurations](#esphome-firmware-configurations)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Hardware Variants](#hardware-variants)
    - [0. Legacy Boards](#0-legacy-boards)
    - [1. HiFi-ESP32](#1-hifi-esp32)
    - [2. Loud-ESP32](#2-loud-esp32)
    - [3. Louder-ESP32](#3-louder-esp32)
    - [4. Amped-ESP32](#4-amped-esp32)
    - [5. HiFi-ESP32-Plus](#5-hifi-esp32-plus)
    - [6. Loud-ESP32-Plus](#6-loud-esp32-plus)
    - [7. Louder-ESP32-Plus](#7-louder-esp32-plus)
    - [8. Amped-ESP32-Plus](#8-amped-esp32-plus)
    - [9. Louder-ESP32-Mini](#9-louder-esp32-mini)
    - [10. Louder-ESP32-Pro](#10-louder-esp32-pro)
      - [Duplex Experiment: Player and Source on One Board](#duplex-experiment-player-and-source-on-one-board)
    - [11. HiFi-ESP32-Input](#11-hifi-esp32-input)
  - [Configuration Variants](#configuration-variants)
    - [Standard Media Player](#standard-media-player)
    - [Snapclient](#snapclient)
    - [Sendspin](#sendspin)
    - [Sendspin Source (line input)](#sendspin-source-line-input)
    - [Voice Assistant](#voice-assistant)
  - [Quick Start](#quick-start)
  - [Building and Flashing](#building-and-flashing)
    - [Using VS Code Tasks (Fast, as long as you have good hardware)](#using-vs-code-tasks-fast-as-long-as-you-have-good-hardware)
    - [Using Docker CLI](#using-docker-cli)
    - [Initial Flash via Serial](#initial-flash-via-serial)
    - [GitHub Actions CI/CD](#github-actions-cicd)
    - [Building ESPHome on Windows with WSL (Alternative Method)](#building-esphome-on-windows-with-wsl-alternative-method)
      - [Step 1 — Install and Configure WSL 2](#step-1--install-and-configure-wsl-2)
      - [Step 2 — Install Dependencies](#step-2--install-dependencies)
      - [Step 3 — Build](#step-3--build)
      - [Step 4 — Flash the Firmware from Windows](#step-4--flash-the-firmware-from-windows)
  - [Configuration](#configuration)
    - [Customizing Device Name](#customizing-device-name)
    - [Customizing Pinout](#customizing-pinout)
    - [Choosing the TAS58xx EQ Layout](#choosing-the-tas58xx-eq-layout)
    - [Overriding the TAS58xx I2C Address](#overriding-the-tas58xx-i2c-address)
    - [Monitoring the Supply Voltage](#monitoring-the-supply-voltage)
    - [Advanced Configuration](#advanced-configuration)
  - [Secrets Management](#secrets-management)
    - [Setup Secrets File](#setup-secrets-file)
    - [Encrypted OTA](#encrypted-ota)
  - [Package System](#package-system)
    - [Core Packages](#core-packages)
    - [DAC Packages](#dac-packages)
    - [ADC Packages](#adc-packages)
    - [Audio Addon Packages](#audio-addon-packages)
    - [Media Player Addon Packages](#media-player-addon-packages)
    - [Sendspin Addon Packages](#sendspin-addon-packages)
    - [Snapclient Addon Packages](#snapclient-addon-packages)
    - [Feature Packages](#feature-packages)
    - [Voice Assistant Packages](#voice-assistant-packages)
    - [Using Packages](#using-packages)
    - [Remote Package Import](#remote-package-import)
  - [Additional Resources](#additional-resources)
  - [Contributing](#contributing)
  - [License](#license)

---

## Overview

All configurations use:
- **ESP-IDF framework** for better audio performance and stability. I used to provide Arduino-based examples as well, but they proved to be a poor user experience.
- **Modular package system** for code reusability (see `packages/` directory)
- **Shared secrets** for Wi-Fi credentials and API keys
- **Common features**: Wi-Fi, OTA updates, API, debug logging, RGB LED, IR receiver

Most boards are available in both **ESP32** and **ESP32-S3** variants within the same directory, the S3 variants carry `-s3-` in their filename. Plus-series boards (`5-`, `6-`, `7-`, `8-`) are available in both ESP32 and ESP32-S3 unless noted otherwise. Mini (`9-`) and Pro (`10-`) boards are ESP32-S3 only.

Each hardware variant has 3-4 firmware options depending on your use case.

---

## Hardware Variants

### 0. Legacy Boards

**DAC**: PCM5100 (I2S) or external I2S DAC  
**MCU**: ESP32 / ESP32-S2 / ESP32-S3  
**Target**: Simple reference/example implementations using Arduino framework  
**Features**: Basic I2S media player, no modular packages

**Directory**: `0-legacy-boards/`

**Configurations:**
- `esp32-duo-media-player.yaml` — Dual-core ESP32 with I2S
- `esp32-s2-solo-media-player.yaml` — ESP32-S2 single-core with I2S
- `esp32-s3-solo-media-player.yaml` — ESP32-S3 with I2S

> **Note**: These are early reference implementations using the Arduino framework. They are not recommended for new builds — use the IDF-based configurations for better performance.

---

### 1. HiFi-ESP32

**DAC**: PCM5100 (I2S)  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-quality line-level audio output, 2.1V RMS  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500)

**Directory**: `1-hifi-esp32/`

**Configurations:**
- `hifi-esp32-idf.yaml` / `hifi-esp32-s3-idf.yaml` - Standard media player with mixer/resampler
- `hifi-esp32-idf-snapclient.yaml` / `hifi-esp32-s3-idf-snapclient.yaml` - Snapcast client with software DSP controls
- `hifi-esp32-idf-sendspin.yaml` / `hifi-esp32-s3-idf-sendspin.yaml` - Sendspin synchronized playback, very much experimental but working quite impressively well
- `hifi-esp32-s3-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `hifi-esp32-s3-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

**Packages used**: `audio.yaml`, `media-player.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `oled.yaml`  
**Optional**: `ethernet-w5500.yaml`

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/add2bcec-46a6-4068-b173-084b964fcf83" />

---

### 2. Loud-ESP32

**DAC**: Dual MAX98357A (I2S)  
**MCU**: ESP32 / ESP32-S3  
**Target**: Built-in stereo amplifier for direct speaker connection (small speakers ~5W)  
**Features**: RGB LED, IR receiver, DAC enable control

**Directory**: `2-loud-esp32/`

**Configurations:**
- `loud-esp32-idf.yaml` / `loud-esp32-s3-idf.yaml` - Standard media player with mixer/resampler
- `loud-esp32-idf-snapclient.yaml` / `loud-esp32-s3-idf-snapclient.yaml` - Snapcast client with software DSP controls
- `loud-esp32-idf-sendspin.yaml` / `loud-esp32-s3-idf-sendspin.yaml` - Sendspin synchronized playback, very much experimental but working quite impressively well
- `loud-esp32-s3-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `loud-esp32-s3-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

**Packages used**: `audio.yaml`, `media-player.yaml`, `dac-switch.yaml`, `media-player-addon-dac-enable.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `oled.yaml`  
**Optional**: `ethernet-w5500.yaml`

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/a6aea826-c532-450e-8944-e5b7e8b16f27" />

---

### 3. Louder-ESP32

**DAC**: TAS5805M (I2C + I2S) with built-in DSP  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-power output with advanced audio processing  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500)

**Directory**: `3-louder-esp32/`

**Configurations:**
- `louder-esp32-idf.yaml` / `louder-esp32-s3-idf.yaml` - Standard media player with TAS5805M DSP
- `louder-esp32-idf-snapclient.yaml` / `louder-esp32-s3-idf-snapclient.yaml` - Snapcast client with DSP controls, software DSP makes less sense since hardware DSP is much more efficient here
- `louder-esp32-idf-sendspin.yaml` / `louder-esp32-s3-idf-sendspin.yaml` - Sendspin synchronized playback, very much experimental but working quite impressively well, especially in combination with built-in DSP
- `louder-esp32-s3-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `louder-esp32-s3-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

**Packages used**: `dac-tas58xx.yaml`, `audio.yaml`, `audio-addon-external-dac.yaml`, `media-player.yaml`, `media-player-addon-dac-enable.yaml`, `media-player-addon-tas58xx.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `oled.yaml`  
**Optional**: `ethernet-w5500.yaml`, `monitoring-power.yaml` (supply voltage sense on `GPIO36`, needs rev H9 / rev K2 — see [Monitoring the Supply Voltage](#monitoring-the-supply-voltage))

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/36084c57-3cf2-4ce3-bc2d-26e8d5b52b04" />

---

### 4. Amped-ESP32

**DAC**: PCM5100 (I2S) + TPA3110 amplifier  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-quality audio with built-in amplification  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500)

**Directory**: `4-amped-esp32/`

**Configurations:**
- `amped-esp32-idf.yaml` / `amped-esp32-s3-idf.yaml` - Standard media player with amplifier
- `amped-esp32-idf-snapclient.yaml` / `amped-esp32-s3-idf-snapclient.yaml` - Snapcast client with software DSP controls
- `amped-esp32-idf-sendspin.yaml` / `amped-esp32-s3-idf-sendspin.yaml` - Sendspin synchronized playback
- `amped-esp32-s3-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `amped-esp32-s3-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

**Packages used**: `audio.yaml`, `media-player.yaml`, `amp-unmute.yaml`, `media-player-addon-amp-unmute.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `oled.yaml`  
**Optional**: `ethernet-w5500.yaml`, `monitoring-power.yaml` (supply voltage sense on `GPIO34` / `GPIO4`, needs rev L1 / rev K2 — see [Monitoring the Supply Voltage](#monitoring-the-supply-voltage))

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/2b68df50-4e4d-4217-b161-adc9de40eb6e" />

---

### 5. HiFi-ESP32-Plus

**DAC**: PCM5122 (I2C + I2S) with entry-level DSP  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-quality audio with software-configurable volume, tone and DSP controls  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500)

**Directory**: `5-hifi-esp32-plus/`

**Configurations:**
- `hifi-esp32-plus-idf.yaml` / `hifi-esp32-s3-plus-idf.yaml` - Standard media player
- `hifi-esp32-plus-idf-snapclient.yaml` / `hifi-esp32-s3-plus-idf-snapclient.yaml` - Snapcast client with software DSP controls
- `hifi-esp32-plus-idf-sendspin.yaml` / `hifi-esp32-s3-plus-idf-sendspin.yaml` - Sendspin synchronized playback
- `hifi-esp32-s3-plus-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `hifi-esp32-s3-plus-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

**Packages used**: `dac-pcm5122.yaml`, `audio.yaml`, `audio-addon-external-dac.yaml`, `media-player.yaml`, `media-player-addon-dac-enable.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `oled.yaml`  
**Optional**: `ethernet-w5500.yaml`

---

### 6. Loud-ESP32-Plus

**DAC**: Infineon MA12070P (I2C + I2S) with built-in DSP  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-efficiency Class-D amplification with entry-level DSP  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500), I2C volume/mute control

**Directory**: `6-loud-esp32-plus/`

**Configurations:**
- `loud-esp32-plus-idf.yaml` / `loud-esp32-s3-plus-idf.yaml` - Standard media player with MA12070P DSP
- `loud-esp32-plus-idf-sendspin.yaml` / `loud-esp32-s3-plus-idf-sendspin.yaml` - Sendspin synchronized playback
- `loud-esp32-s3-plus-idf-snapclient.yaml` - Snapcast client (S3 only, 32-bit I2S required)
- `loud-esp32-s3-plus-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `loud-esp32-s3-plus-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

The MA12070P is a high-efficiency Class-D audio amplifier with I2C digital volume control and built-in DSP. It provides software-configurable volume, mute, and enable control via I2C.

> **Note**: The snapclient configuration requires 32-bit I2S data, which is required for this DAC. At this moment snapclient doen't allow this.

**Packages used**: `dac-ma12070p.yaml`, `audio.yaml`, `media-player.yaml`, `media-player-addon-dac-mute.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `monitoring-wifi.yaml`  
**Optional**: `ethernet-w5500.yaml`, `oled.yaml`

---

### 7. Louder-ESP32-Plus

**DAC**: TAS5825M (I2C + I2S) with built-in DSP  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-power output with advanced audio processing and voice assistant support  
**Features**: RGB LED, IR receiver, OLED display, optional Ethernet (W5500), microphone (voice assistant)

**Directory**: `7-louder-esp32-plus/`

**Configurations:**
- `louder-esp32-plus-idf.yaml` / `louder-esp32-s3-plus-idf.yaml` - Standard media player with TAS5825M DSP
- `louder-esp32-plus-idf-snapclient.yaml` / `louder-esp32-s3-plus-idf-snapclient.yaml` - Snapcast client
- `louder-esp32-plus-idf-sendspin.yaml` / `louder-esp32-s3-plus-idf-sendspin.yaml` - Sendspin synchronized playback with OLED display
- `louder-esp32-s3-plus-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `louder-esp32-s3-plus-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

The TAS5825M DSP allows 3 distinct EQ modes:

- 15-band EQ in ganged mode (both channels share DSP settings)

<img width="374" height="944" alt="image" src="https://github.com/user-attachments/assets/6ef6dd41-05f2-467b-b027-c4c89d00696e" />

- 15-band EQ with individual controls per channel, allows fine-tuning speakers in an asymmetrical setup

<img width="443" height="1132" alt="image" src="https://github.com/user-attachments/assets/f056cda6-a997-4b1d-a702-898c930a6932" />

- High/Low frequency profiles for bi-amp config, allows filtering out subwoofer and satellite channels with a specific frequency in the 60–150 Hz range in 10 Hz steps

<img width="504" height="1039" alt="image" src="https://github.com/user-attachments/assets/ae53213c-0a28-4ed2-bed6-9dbcd960a8c6" />

The DSP also allows adjusting the gain per channel, which is essentially a balance control for speakers with different sensitivity and impedance.

> **Important**: Play sound on boot is required for the TAS5825M DAC to capture the clock signal and enable DSP configuration. Any DSP configs sent before the clock signal is established (EQ, Mixer controls) are silently ignored.

---

### 8. Amped-ESP32-Plus

**DAC**: PCM5122 (I2C + I2S) with entry-level DSP + amplifier  
**MCU**: ESP32 / ESP32-S3  
**Target**: High-quality DSP-controlled audio with built-in amplification and voice assistant support  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500), microphone (voice assistant)

**Directory**: `8-amped-esp32-plus/`

**Configurations:**
- `amped-esp32-plus-idf.yaml` / `amped-esp32-s3-plus-idf.yaml` - Standard media player
- `amped-esp32-plus-idf-snapclient.yaml` / `amped-esp32-s3-plus-idf-snapclient.yaml` - Snapcast client
- `amped-esp32-plus-idf-sendspin.yaml` / `amped-esp32-s3-plus-idf-sendspin.yaml` - Sendspin synchronized playback
- `amped-esp32-s3-plus-idf-voice-assist.yaml` - Voice assistant with wake word detection (S3 only)
- `amped-esp32-s3-plus-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback (S3 only)

---

### 9. Louder-ESP32-Mini

**DAC**: TAS5805M (I2C + I2S) with built-in DSP  
**MCU**: ESP32-S3  
**Target**: Compact high-power audio in PBTL mono configuration  
**Features**: No RGB LED or IR receiver (minimal footprint design), USB-PD support on the 55mm variant

**Directory**: `9-louder-esp32-mini/`

The Mini board comes in two physical sizes, identified by the number in the filename (board edge length in mm):

**42mm variant** (no USB-PD):
- `louder-esp32-s3-mini-42.yaml` - Standard media player with TAS5805M DSP (no LED)
- `louder-esp32-s3-mini-42-snapclient.yaml` - Snapcast client (no LED)
- `louder-esp32-s3-mini-42-sendspin.yaml` - Sendspin synchronized mono playback (no LED)

**55mm variant** (USB-PD via HUSB238A):
- `louder-esp32-s3-mini-55.yaml` - Standard media player with TAS5805M DSP (no LED, `husb238a.yaml` package)
- `louder-esp32-s3-mini-55-snapclient.yaml` - Snapcast client (no LED, `husb238a.yaml` package)
- `louder-esp32-s3-mini-55-sendspin.yaml` - Sendspin synchronized mono playback (no LED, `husb238a.yaml` package, work in progress!)

The Mini boards are designed for compact installations where a full-sized board won't fit. They feature TAS5805M DAC in PBTL (mono) configuration for maximum power from a compact form factor. Mixer mode (MONO/LEFT/RIGHT) can be selected per-config.

---

### 10. Louder-ESP32-Pro

**DAC**: TAS5825M (I2C + I2S) with built-in DSP  
**MCU**: ESP32-S3  
**Target**: High-power audio with TFT display, fan cooling, and voice assistant support  
**Features**: RGB LED, IR receiver, TFT SPI display (ST7789/ILI9341), active fan control, optional Ethernet (W5500), microphone (voice assistant)

**Directory**: `10-louder-esp32-pro/`

**Configurations:**
- `louder-esp32-s3-pro-idf.yaml` - Standard media player with TAS5825M DSP, TFT display, fan control
- `louder-esp32-s3-pro-idf-sendspin.yaml` - Sendspin synchronized playback with TFT display
- `louder-esp32-s3-pro-idf-snapclient.yaml` - Snapcast client with OLED display
- `louder-esp32-s3-pro-idf-voice-assist.yaml` - Voice assistant with wake word detection
- `louder-esp32-s3-pro-idf-voice-assist-sendspin.yaml` - Voice assistant with Sendspin synchronized playback
- `louder-esp32-s3-pro-idf-sendspin-duplex.yaml` - ⚠️ **Experimental/debug.** Sendspin player *and* Sendspin source on one hub: normal playback through the TAS5825M, plus the onboard microphone streamed into Music Assistant as an input

The Pro board is a feature-rich platform with:
- **TFT SPI display** (ST7789 or ILI9341) for track info, album art, and clock
- **Active fan control** for thermal management during extended high-power operation
- **I2S microphone** for voice assistant capabilities
- **TAS5825M DAC** with full 15-band EQ, bi-amp mode, and presets

#### Duplex Experiment: Player and Source on One Board

The Pro is the only board with both a DAC and a microphone on it, which makes it
the one place to answer two open questions: how the onboard mic sounds as a
Sendspin *source*, and whether a single ESP32-S3 has the headroom to stream
audio both ways at once. `louder-esp32-s3-pro-idf-sendspin-duplex.yaml` is that
test bench, not a product configuration.

It takes the player side unchanged from `louder-esp32-s3-pro-idf-sendspin.yaml`
(the `audio.yaml` + `sendspin.yaml` + TAS58xx package stack) and adds a second
I2S bus for the microphone plus a `source:` block on the same `sendspin:` hub -
the same role `11-hifi-esp32-input` uses for its PCM1863 line input, and the one
documented under [Sendspin Source (line input)](#sendspin-source-line-input).
The capture side is inlined in the config rather than packaged, so the
experiment cannot break the shipping configs. Music Assistant then sees one
device it can both play to and pull from.

Extra entities beyond the usual Sendspin player set:

| Entity | What it does |
| --- | --- |
| **Mic Source Streaming** (binary sensor) | On while the server is actually pulling audio from the mic. Read from the hub, so it stays right across reconnects. |
| **Mic Signal** (switch) | The source's "something is playing here" hint to the server. Starts on; turn it off to see how the server handles a source going quiet. |
| **Mic Mute** (switch) | Mutes the mic in the driver while the stream keeps running - separates a dead capture path from a mic that hears nothing, and breaks a feedback loop without ending the test. |

Notes for whoever runs it:

- **Don't route the mic to this board's own player.** The speakers feed straight
  back into the mic. Send the mic to a *different* player (or a group that
  excludes this one) and play music to this board from elsewhere - which is also
  what makes it a genuine duplex test rather than a loopback.
- **Node name is `louder-esp32s3-pro-duplex`**, not `louder-esp32s3-pro`, so the
  experiment can run next to a production board without colliding in mDNS or
  Home Assistant. The model reported to the server is still `Louder-ESP32-Pro`.
- **Watch the diagnostics** while both directions run: Loop Time, Heap Free,
  Heap Max Block, Free PSRAM and CPU Temperature. They ship
  `disabled_by_default`, so enable them on the device page - no reflash needed.
- **Knobs in `substitutions:`** if it runs out of road: `source_bits_per_sample`
  and `source_gain_factor` (a MEMS mic is quiet once converted down to 16 bits;
  it starts at 8). `mic_sample_rate` is 48000 and should not go to a voice rate
  to save CPU - the onboard ICS-43432 needs a 64 × fs bit clock and is specified
  from 23 kHz to 52 kHz, so 32000 is the lowest sane step. The Wi-Fi and TCP
  buffer sizes in `sdkconfig_options` are the next thing to look at if capture
  stutters while playback runs.
- **Static instead of audio** means the wrong half of the I2S frame is being
  read: the ICS-43432 drives only the half its L/R strap selects and tri-states
  the data line for the other, so a floating line arrives as noise. Flip
  `i2s_mic_channel` between `right` (current) and `left`. `Mic Mute` silencing
  the static is not evidence against this - muting happens in the driver, after
  the read.
- **IR, the TFT and Ethernet are left out** to keep the variable count down; the
  package list at the end of the file says what to copy back from the plain
  Sendspin config to bring each one back.
- **Requires ESPHome 2026.11.0 or later** for the source role, so CI builds this
  config against the `beta` image until that release ships.

---

### 11. HiFi-ESP32-Input

> ⚠️ **First prototype.** This board is experimental; expect rough edges and
> changes to pinout, packages and config names.

**ADC**: PCM1863 (I2C + I2S) stereo capture  
**MCU**: ESP32-S3  
**Target**: Feeding an analog source (turntable, CD player, TV) into Music Assistant  
**Features**: 3.5 mm minijack and two analog coax inputs with a runtime input selector, RGB LED, IR receiver

The capture counterpart of HiFi-ESP32-Plus: the PCM5122 DAC is replaced by a
PCM1863 ADC, so the I2S data line runs the other way and the board is a *source*
rather than a player. The wiring is otherwise the same, including the I2C pins
and the 0x4A/0x4D address split between ADC and DAC.

**Directory**: `11-hifi-esp32-input/`

**Configurations:**
- `hifi-esp32-s3-input-idf-sendspin.yaml` - Streams the line input to Music Assistant as a Sendspin source

**Packages used**: `adc-pcm1863.yaml`, `audio-input.yaml`, `sendspin-source.yaml`, `light.yaml`, `ir-receiver.yaml`, `monitoring.yaml`, `monitoring-wifi.yaml`  
**Optional**: `ethernet-w5500.yaml`

**Picking the input**: the **Line Input** select on the device page switches the
PCM1863's analog mux while the board is running, so one image covers every
socket. `VIN2` is the minijack, `VIN1` is the coax pair, and `NONE` disconnects
the mux, which is the quietest way to mute the capture side. The remaining
options the dropdown offers (`VIN3`, `VIN4`, `DIFF_1`, `DIFF_2`) are inputs the
chip supports but this board does not wire.

**Requires ESPHome 2026.11.0 or later**, which carries the Sendspin source
role. That release is not out yet - 2026.10.2 is current - so this config only
builds against the ESPHome **beta** channel today, and CI builds it with the
`beta` image. The `pcm1863` ADC driver is not in a release either; it is under
review as
[esphome/esphome#22794](https://github.com/esphome/esphome/pull/22794), with
documentation in
[esphome/esphome.io#8145](https://github.com/esphome/esphome.io/pull/8145), and
`packages/adc-pcm1863.yaml` fetches it from that pull request.

---

## Configuration Variants

### Standard Media Player

**Files**: `*-idf.yaml`

Full-featured ESPHome media player with:

- Native Home Assistant integration
- Media player controls (play/pause/volume)
- Mixer and resampler for announcements
- Text-to-speech (TTS) support, with ducking (lowers background music during announcements)
- IR remote control
- RGB LED status indicator

**Best for**: General Home Assistant integration, TTS announcements, standard audio playback

<img width="854" height="1168" alt="image" src="https://github.com/user-attachments/assets/047d8522-06d5-46bc-834f-3104928591a5" />

---

### Snapclient

**Files**: `*-snapclient.yaml`

Snapcast client implementation with enhanced features:
- Synchronized multi-room audio playback
- 18-band equalizer (software DSP controls, works on every board)
  - Frequencies: 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 200, 315, 500, 800, 1250, 2000, 5000 Hz
  - Range: -15dB to +15dB per band
- Perfect audio synchronization across multiple devices
- Low latency streaming
- Two snapclient implementations available:
  - **Basic** (`snapclient-new.yaml`): @c-MM original port, no DSP controls
  - **With DSP** (`snapclient-with-dsp.yaml`): @farmed-switch fork with software BQ-filters

**Best for**: Multi-room synchronized audio with a central Snapcast server

**Requirements**: Snapcast server (can run in Home Assistant add-on)

**Drawbacks**: Very much experimental at the moment
- do not support hardware mute
- do not support voice announcements
- limitations when using together with TAS58xx DSP (may not apply EQ if it starts without audio)
- do not support displaying audio title
- do not allow control volume from the snapclient node

<img width="872" height="1160" alt="image" src="https://github.com/user-attachments/assets/6117be69-e20f-41f3-be36-fae996044c8e" />

---

### Sendspin

**Files**: `*-sendspin.yaml`

Sendspin synchronized audio playback:

- Multi-room synchronized playback
- ESPHome native implementation
- Simplified setup compared to Snapcast
- Direct integration with Home Assistant
- Very much experimental (in beta currently)
- Allows pulling title, artist, and controlling playback

**Best for**: Multi-room audio without external server infrastructure

**Note**: Experimental feature, firmware version 2026.10.0+ required for latest sendspin features

<img width="846" height="1198" alt="image" src="https://github.com/user-attachments/assets/54a9b535-8296-4267-bf6b-4abd00b070f8" />

#### 24-bit playback

Sendspin plays 16-bit audio by default. To play 24-bit, set this in the device config's `substitutions:`:

```yaml
substitutions:
  audio_bits_per_sample: "24"
```

That runs the Sendspin decoder, the media resampler and the mixer at 24 bits, and sends the audio to the DAC in 32-bit I2S slots. Announcements and TTS stay 16-bit; the mixer converts them. Set `"16"` to go back.

Before switching a board, keep in mind:

- **TAS5805M / TAS5825M**: read 32-bit slots without any driver change. Tested on the TAS5825M (Louder Esparagus Plus S3).
- **PCM5122**: the `dac-pcm5122` packages switch the DAC's word length along with the setting. A config that sets up its own PCM5122 has to set `bits_per_sample: 32bit` on it, or the DAC keeps only the top 16 bits.
- **MA12070P**: already runs 32-bit slots; only the mixer and decoder change.
- **MAX98357A** and other DACs without a driver detect the slot width themselves, but gain little from 24-bit.
- **Classic ESP32 (no S3)**: 24-bit costs more CPU and internal RAM. Test it on the board before relying on it.

#### Pairing with Music Assistant

Music Assistant 2.11 and newer can *pair* with a Sendspin player, so the player trusts that server from then on. The Sendspin configs support this with a 6-digit pairing code that the device shows in Home Assistant.

**Pairing is optional.** The configs keep unpaired (guest) access on, so Music Assistant can still play on the device without pairing, just as before. You only need the code if you want to pair the player instead of using it as a guest.

To pair a player:

1. Install the current config on the device again, so it gets the new **Sendspin Pairing Code** sensor. The configs pull their packages from GitHub, and ESPHome caches them for up to a day, so on an existing install the sensor can take that long to appear.
2. Start pairing the player in Music Assistant. When it asks for a pairing code, open the device in Home Assistant (Settings → Devices & services → ESPHome) and read the **Sendspin Pairing Code** sensor.
3. Enter the 6-digit code in Music Assistant. The sensor clears once pairing is done.

The sensor is empty whenever no pairing is in progress. After 20 wrong codes in a row the device stops accepting new attempts; restart it to try again.

Without Home Assistant there is currently no way to read the code: it isn't logged, and these configs don't show it on a display yet. In that case keep using the player unpaired.

---

### Sendspin Source (line input)

**Files**: `*-input-idf-sendspin.yaml`

The mirror image of the Sendspin player. Instead of playing what the server
sends, the board captures its analog line input and offers it to Music
Assistant as a *source*, which can then be routed to any player or group on the
network. This is how a turntable, CD player or TV ends up on the same
multi-room system as everything else.

Only HiFi-ESP32-Input has the ADC this needs. Louder-ESP32-Pro can take the role
from its onboard microphone instead, alongside its player, in the experimental
[`-sendspin-duplex` config](#duplex-experiment-player-and-source-on-one-board).

- One source per board, stereo, 48 kHz
- Sent as 16-bit to keep LAN traffic down, regardless of the ADC's own width
- **Line Input** select switches the analog socket at runtime
- **Line In Signal** switch tells the server whether anything is plugged in.
  Nothing on the board measures the analog level, so it is a manual or
  automation-driven hint rather than a detector.
- Pairing works exactly as it does for players, through the **Sendspin Pairing
  Code** sensor described above

**Best for**: Bringing an analog source into a Sendspin/Music Assistant setup

**Note**: Requires ESPHome 2026.11.0 or later for the source role. That release
is still in beta, so build against the `beta` channel until it ships.

---

### Voice Assistant

**Files**: `*-voice-assist.yaml`

Full-featured voice assistant with wake word detection:

- Local wake word detection ("okay Nabu" by default)
- Microphone input via I2S (on supported boards)
- Speaker output with announcement ducking
- Native Home Assistant Voice integration
- Visual feedback via RGB LED phases (idle / listening / thinking / replying / error / muted)
- Also available with Sendspin synchronized playback (`*-voice-assist-sendspin.yaml`)

**Available on** every S3 board, in both flavours (`*-voice-assist.yaml` and
`*-voice-assist-sendspin.yaml`):

- HiFi-ESP32 S3 (`1-hifi-esp32/`)
- Loud-ESP32 S3 (`2-loud-esp32/`)
- Louder-ESP32 S3 (`3-louder-esp32/`)
- Amped-ESP32 S3 (`4-amped-esp32/`)
- HiFi-ESP32-S3-Plus (`5-hifi-esp32-plus/`)
- Loud-ESP32-S3-Plus (`6-loud-esp32-plus/`)
- Louder-ESP32-S3-Plus (`7-louder-esp32-plus/`)
- Amped-ESP32-S3-Plus (`8-amped-esp32-plus/`)
- Louder-ESP32-Pro (`10-louder-esp32-pro/`)

**Not available on** Louder-ESP32-Mini (`9-louder-esp32-mini/`): the board has no
microphone header and no RGB LED, both of which the voice-assist packages require.

The ESP32 (non-S3) variants are excluded throughout — the mic needs a second I2S
bus, which only the S3 has to spare.

**Requirements**: Home Assistant with voice assistant configured, ESPHome firmware 2026.10.0+, esparagus-echo microphone packages (included via remote import)

---

## Quick Start

1. **Choose your hardware variant** from the directories:
   - `0-legacy-boards/` — Legacy Arduino-based examples (not recommended for new builds)
   - `1-hifi-esp32/` — PCM5100 line-level output
   - `2-loud-esp32/` — MAX98357A built-in amp
   - `3-louder-esp32/` — TAS5805M high-power with DSP
   - `4-amped-esp32/` — PCM5100 + TPA3110 amp
   - `5-hifi-esp32-plus/` — PCM5122 with DSP
   - `6-loud-esp32-plus/` — MA12070P high-efficiency Class-D
   - `7-louder-esp32-plus/` — TAS5825M high-power with DSP (ESP32 / ESP32-S3)
   - `8-amped-esp32-plus/` — PCM5122 + amp + voice assist (ESP32 / ESP32-S3)
   - `9-louder-esp32-mini/` — TAS5805M compact PBTL mono (ESP32-S3)
   - `10-louder-esp32-pro/` — TAS5825M with TFT display and fan (ESP32-S3)

2. **Choose your MCU variant** (where applicable):
   - `*-esp32-*` — ESP32 variant
   - `*-esp32-s3-*` — ESP32-S3 variant

3. **Choose your configuration variant**:
   - Standard: `*-idf.yaml`
   - Snapclient: `*-snapclient.yaml`
   - Sendspin: `*-sendspin.yaml`
   - Voice Assistant: `*-voice-assist.yaml` (S3 boards, except Louder-ESP32-Mini)
   - Voice Assistant + Sendspin: `*-voice-assist-sendspin.yaml` (S3 boards, except Louder-ESP32-Mini)

4. **Configure secrets** (see [Secrets Management](#secrets-management))

5. **Build and flash** (see [Building and Flashing](#building-and-flashing))

---

## Building and Flashing

### Using VS Code Tasks (Fast, as long as you have good hardware)

The project includes VS Code tasks for building with Docker:

1. Open any configuration YAML file
2. Run task: `Tasks > Run Build Task > ESPHome: Build Current File (Stable)`
3. For OTA updates: `ESPHome: Build and Upload OTA (Stable)`

### Using Docker CLI

```bash
# Build
docker run --rm \
  -v "$(pwd)/1-hifi-esp32:/config" \
  -v "$(pwd)/packages:/config/packages" \
  -v "$(pwd)/secrets/secrets.yaml:/config/secrets.yaml" \
  -v "$(pwd)/.esphome-cache:/cache" \
  -e PLATFORMIO_BUILD_CACHE_DIR=/cache/.pio-cache \
  -it esphome/esphome:latest \
  compile /config/hifi-esp32-idf.yaml

# Upload via OTA
docker run --rm \
  --network=host \
  -v "$(pwd)/1-hifi-esp32:/config" \
  -v "$(pwd)/packages:/config/packages" \
  -v "$(pwd)/secrets/secrets.yaml:/config/secrets.yaml" \
  -v "$(pwd)/.esphome-cache:/cache" \
  -it esphome/esphome:latest \
  run /config/hifi-esp32-idf.yaml --device OTA
```

### Initial Flash via Serial

For first-time setup, flash via USB:

```bash
docker run --rm \
  --device=/dev/ttyUSB0 \
  -v "$(pwd)/1-hifi-esp32:/config" \
  -v "$(pwd)/packages:/config/packages" \
  -v "$(pwd)/secrets/secrets.yaml:/config/secrets.yaml" \
  -it esphome/esphome:latest \
  run /config/hifi-esp32-idf.yaml --device /dev/ttyUSB0
```

### GitHub Actions CI/CD

The project includes automated build pipeline (`.github/workflows/build-esphome.yml`) that:
- Automatically discovers all configuration files
- Builds all variants in parallel on pull requests
- Uses caching for faster builds

### Building ESPHome on Windows with WSL (Alternative Method)

> Contributed by [@harrison110](https://github.com/harrison110) in [#123](https://github.com/sonocotta/esp32-audio-dock/issues/123#issuecomment-4255961275)

Building via Docker on Windows without a properly configured WSL can result in **very** long build times (7000+ seconds). Using WSL 2 brings this down to ~3 minutes.

#### Step 1 — Install and Configure WSL 2

1. Install WSL with Ubuntu (or your preferred distro) from **PowerShell**:
   ```powershell
   wsl --install -d Ubuntu
   ```
   Make sure you have at least the minimum recommended version — Docker currently recommends **WSL 2.1.5** or newer. Older versions will cause issues with the build.

2. Create the WSL config file to set resource limits. Without this, WSL may not have enough resources, which will drastically increase build times.

   Create the file `C:\Users\YOUR_USER_NAME\.wslconfig` with the following contents (adjust values to your system):
   ```ini
   [wsl2]
   memory=8GB
   processors=6
   swap=4GB
   localhostForwarding=true
   ```

#### Step 2 — Install Dependencies

Inside WSL, install Python and any other required dependencies. Also install **Docker Desktop** on Windows (it integrates with WSL 2 automatically).

#### Step 3 — Build

Clone the repository inside WSL and follow the standard build instructions. Running the Docker build from within WSL keeps all files on the Linux filesystem, which is the key to fast build times.

#### Step 4 — Flash the Firmware from Windows

Flashing is easier to do from Windows rather than from WSL to avoid USB/hardware access issues.

1. Install `esptool` on Windows:
   ```powershell
   pip install esptool
   ```

2. Flash using the following command (adjust `--chip`, `--port`, and the path to your binary as needed):
   ```powershell
   python -m esptool --chip esp32s3 --port COM7 --baud 460800 write-flash 0x0 "FIRMWARE.FACTORY.BIN_LOCATION"
   ```

3. If the compiled `.bin` file is still on the WSL filesystem, get its Windows path with:
   ```bash
   wslpath -w "$(find ./3-louder-esp32 -name firmware.factory.bin | head -n 1)"
   ```
   Change the folder name to match your target device.

4. To find the correct COM port in PowerShell:
   ```powershell
   Get-CimInstance Win32_SerialPort | Select-Object DeviceID,Name,Description
   ```

---

## Configuration

### Customizing Device Name

Each configuration file has substitutions at the top:

```yaml
substitutions:
  name: hifi-esp32  # Change this to your device name
  friendly_name: HiFi-ESP32  # Change this to friendly name
```

The name must be unique on your network, so change it if you build the same config for more than one board.

If a device already runs a config with a different name (for example `esphome-web-xxxxxx`), it can't be found under the new name until the update is installed. Do that first OTA using its current address, either with `esphome run <config>.yaml --device <ip-address>` or by temporarily setting `wifi: use_address: <ip-address>`.

### Customizing Pinout

All GPIO pins are defined in the `substitutions:` section. Modify these if you have your own hardware:

```yaml
substitutions:
  i2s_lrclk_pin: GPIO25
  i2s_bclk_pin: GPIO26
  i2s_dout_pin: GPIO22
  # ... more pins
```

### Choosing the TAS58xx EQ Layout

TAS58xx boards ship three EQ layouts and select one with a substitution, so you
can switch without editing the package list:

```yaml
substitutions:
  tas58xx_eq: ganged   # ganged | biamp | presets
```

| value | package | what you get |
|---|---|---|
| `ganged` (default) | `dac-tas58xx.yaml` | one 15-band EQ applied to both channels |
| `biamp` | `dac-tas58xx-biamp.yaml` | independent 15-band EQ per channel |
| `presets` | `dac-tas58xx-presets.yaml` | bi-amp mode with high/low frequency filter presets |

An unknown value fails the build rather than silently falling back.

This matters most if you flashed a factory image and adopted the device in the
ESPHome dashboard: the config you own is a thin wrapper that imports the board
config as a package, so `substitutions:` is the only part you can change. Every
other `tas58xx_*` knob overrides the same way. A subwoofer driving a single
bridged driver, for example:

```yaml
substitutions:
  tas58xx_eq: ganged
  tas58xx_dac_mode: PBTL      # bridge both channels into one
  tas58xx_mixer_mode: MONO
  tas58xx_analog_gain: 0db
  tas58xx_volume_max: 15dB
  tas58xx_volume_min: -45dB
```

### Overriding the TAS58xx I2C Address

The `tas58xx` driver derives the DAC's I2C address from `tas58xx_variant`:
0x2D for the TAS5805M, 0x4C for the TAS5825M. That is correct for a
default-strapped board, so there is normally nothing to set.

Some boards strap the DAC's address pin the other way. A TAS5805M with `ADR`
low answers at **0x2C**, the driver still talks to 0x2D, and every register
write NACKs:

```
[I][i2c:307]: Performing bus recovery
[C][tas5805m:027]: Running setup
[E][tas5805m:984]: Error code:2 writing to address:0x00
[E][component:204]: tas58xx.audio_dac was marked as failed
[E][tas5805m:984]: Error code:2 writing to address:0x4C
[E][tas5805m:241]:   Error setup failed: 2
```

Read those lines carefully before concluding anything about the variant:

- `Error code:2` is ESPHome's I2C `ERROR_NOT_ACKNOWLEDGED` — nothing answered
  at the address the driver used.
- The `address:0x..` in those messages is a **DAC register**, not the bus
  address. `0x4C` is the digital volume register, `0x00` the page register.
  It is *not* evidence that the build picked the TAS5825M.

To confirm which variant was compiled in, look at the log tag: `tas5805m` or
`tas5825m`. To find the real bus address, read the I2C scan from the boot log.
The scan is logged at `CONFIG` level, which the board configs do not reach at
boot — turn on the **Debug Logging** switch (it persists across reboots, see
`monitoring.yaml`) and reset the board:

```
[C][i2c:174]: I2C Bus:
[C][i2c:175]:   SDA Pin: GPIO8
                SCL Pin: GPIO9
                Frequency: 400000 Hz
[C][i2c:191]:   Recovery: bus successfully recovered
[C][i2c:027]: Results from bus scan:
[C][i2c:034]: Found device at address 0x2C
```

Then set the address with the `dac-tas58xx-addon-address.yaml` package. In a
board config, uncomment the substitution and the package line:

```yaml
substitutions:
  tas58xx_address: 0x2C

packages:
  esparagus_remote:
    files:
      - firmware/esphome/packages/dac-tas58xx.yaml
      - firmware/esphome/packages/dac-tas58xx-addon-address.yaml
```

Unlike the other `tas58xx_*` knobs, this one is not substitution-only: the
addon package has to be merged after the DAC package, so a dashboard-imported
config needs the package line in its own `packages:` block, placed after the
entry that imports the board config.

A successful boot reports the address it used and the register count:

```
[C][tas5805m:234]: Tas5805m Audio Dac:
[C][tas5805m:244]:   Address: 0x2C
[C][tas5805m:246]:   Registers Configured: 23
```

Note that on the component's `main` branch an explicit address is honoured for
the TAS5805M only; for a TAS5825M the driver overwrites it with 0x4C, so such a
board needs `tas58xx_branch: dev`.

This is hardware-specific and deliberately left commented out in the board
configs — the factory images keep the part's default address.

### Monitoring the Supply Voltage

Louder-ESP32 and Amped-ESP32 carry a 10:1 resistive divider from the DC input
to an ADC1 pin, so the firmware can report what the board is actually being fed.
`monitoring-power.yaml` turns that into a **Supply Voltage** sensor.

It ships **commented out**. The `power_adc_pin` substitution is already set in
every config, so enabling it is a one-line edit — uncomment the package:

```yaml
      - firmware/esphome/packages/monitoring.yaml
      - firmware/esphome/packages/monitoring-power.yaml
      - firmware/esphome/packages/monitoring-wifi.yaml
```

**Check your board revision first.** The divider footprints are only populated
from these revisions onward:

| Board | ADC pin | Channel | Populated from |
| --- | --- | --- | --- |
| Louder-ESP32 | `GPIO36` | ADC1_CH0 | rev **H9** |
| Louder-ESP32-S3 | `GPIO4` | ADC1_CH3 | rev **K2** |
| Amped-ESP32 | `GPIO34` | ADC1_CH6 | rev **L1** |
| Amped-ESP32-S3 | `GPIO4` | ADC1_CH3 | rev **K2** |

On an earlier board the pin is left floating and **nothing defines its level**.
The reading is then set by ESD-diode leakage and stray pickup: it drifts, it
differs between boards, and once multiplied by the divider ratio it can land
anywhere in 0..31 V. The averaging and median filters in the package smooth that
into a steady, plausible-looking, entirely fake voltage — which is worse than no
sensor at all, because nothing about it looks wrong. `GPIO34`-`GPIO39` on the
classic ESP32 are input-only pads with no internal pull-up or pull-down, so this
cannot be pinned down in software.

A quick sanity check on a populated board: with the board running from USB only,
the sensor should read close to 5 V, and the raw ADC voltage should be a tenth of
that. A reading that sits at some arbitrary value instead is the floating-pin
case above.

Defaults can be overridden per board if your divider differs:

```yaml
substitutions:
  power_divider_ratio: "10.0"   # divider ratio the raw reading is scaled by
  power_adc_attenuation: 12db   # 0..3.1V range, covers VCC/10 for a 5..26V input
  power_update_interval: 60s
```

Only ADC1 pins work — ADC2 is unavailable while Wi-Fi is active.

> **Watching readings over USB.** `monitoring.yaml` defines a **Debug Logging**
> switch with `restore_mode: RESTORE_DEFAULT_OFF`, and its turn-off action runs
> `logger.set_level: INFO` during boot. That overrides `logger: initial_level:`,
> so the sensor's state publishes — which log at `DEBUG` — stay hidden on the
> serial console even if you build with `initial_level: DEBUG`. Turn the Debug
> Logging switch on at runtime to see them.

### Advanced Configuration

Most functionality is imported from packages. To customize:

1. **Base audio packages**: `packages/audio.yaml`, `packages/sendspin-audio.yaml`
2. **DAC-specific packages**: `packages/dac-tas58xx.yaml`, `packages/dac-pcm5122.yaml`, `packages/dac-ma12070p.yaml`, `packages/dac-tas58xx-biamp.yaml`, `packages/dac-tas58xx-presets.yaml`
3. **Feature addons**: `packages/media-player-addon-*.yaml`, `packages/sendspin-addon-*.yaml`, `packages/snapclient-addon-*.yaml`
4. **Optional features**: `packages/ethernet-w5500.yaml`, `packages/oled.yaml`, `packages/tft-spi.yaml`, `packages/fan.yaml`

Feel free to experiment with IR/RGB/Rotary/OLED configuration. Only the most basic configuration is provided to get you started. Don't hesitate to extend it.

---

## Secrets Management

### Setup Secrets File

These configs use the stock ESPHome secret names, so if you already run ESPHome
(the dashboard, the Home Assistant add-on, or the CLI) your existing
`secrets.yaml` most likely already has the Wi-Fi keys and the configs compile
without any edits. Only `ota_password` may need adding.

1. Copy the example: `cp secrets/secrets.yaml.example secrets/secrets.yaml`
2. Edit `secrets/secrets.yaml` with your credentials:

```yaml
# Wi-Fi credentials
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"

# Password used for over-the-air (OTA) updates
ota_password: "YourOTAPassword"

# Password for the fallback access point (legacy boards only)
ap_password: "YourAPPassword"
```

### Encrypted OTA

OTA updates use `ota_password` by default. To use an encryption key instead,
extend the `ota_esphome` platform from your own device config, alongside the
package that pulls in the board config. Which form to use depends on whether
your device config already sets an API encryption key:

<table>
<tr>
<th>No <code>api</code> encryption key</th>
<th><code>api</code> encryption key already set</th>
</tr>
<tr>
<td>

```yaml
ota:
  - id: !extend ota_esphome
    password: !remove
    encryption:
      key: !secret ota_encryption_key
```

</td>
<td>

```yaml
api:
  encryption:
    key: !secret api_encryption_key

ota:
  - id: !extend ota_esphome
    password: !remove
    encryption:
```

</td>
</tr>
</table>

Without an API key, add `ota_encryption_key` to `secrets.yaml`, a
base64-encoded 32-byte key (generate one with `openssl rand -base64 32`).

With an API key, a bare `encryption:` inherits it. ESPHome rejects an explicit
OTA key that doesn't match the API one, so the left-hand form fails validation
there. ESPHome also warns that `ota: password:` wastes flash and RAM once a
static API key is set.

To add OTA settings of your own, extend `ota_esphome` as above rather than
adding a second `platform: esphome` block with its own `id`. ESPHome refuses
to merge two blocks on the same port that both have an explicit id.

---

## Package System

The package system promotes code reusability across different hardware variants. Packages use the `id: !extend` addon pattern, meaning they extend base components without duplicating configuration. This allows mixing and matching features cleanly.

### Core Packages

- **`audio.yaml`**: Base I2S audio configuration — defines `i2s_speaker_id`, mixer, resampler
- **`media-player.yaml`**: Media player with announcement ducking — defines `external_media_player`
- **`media-player-no-light.yaml`**: Media player without RGB LED control — for boards without LEDs (e.g., Louder-ESP32-Mini)
- **`sendspin.yaml`**: Sendspin multi-room player — defines `sendspin_group_media_player`, `external_media_player`, and audio sources
- **`sendspin-no-light.yaml`**: Sendspin without RGB LED control — for boards without LEDs
- **`sendspin-source.yaml`**: Sendspin *source* — streams a microphone into Music Assistant as an input rather than playing from it (HiFi-ESP32-Input)
- **`audio-input.yaml`**: Base I2S capture configuration — the counterpart of `audio.yaml`, defines the `line_in_mic` microphone
- **`snapclient-new.yaml`**: Snapcast client (@c-MM original port, basic implementation)
- **`snapclient-with-dsp.yaml`**: Snapcast client with 18-band software EQ (@farmed-switch fork)
- **`light.yaml`**: RGB LED support (WS2812)
- **`ir-receiver.yaml`**: Infrared remote control
- **`monitoring.yaml`**: Debug and system monitoring
- **`monitoring-wifi.yaml`**: Extended Wi-Fi diagnostics — signal strength, IP address, and connection state sensors
- **`monitoring-power.yaml`**: Supply voltage sensor, read through the board's 10:1 divider on an ADC1 pin. Opt-in: requires the `power_adc_pin` substitution and a board revision that actually populates the divider — see [Monitoring the Supply Voltage](#monitoring-the-supply-voltage)
- **`oled.yaml`**: SSD1306 OLED display
- **`tft-spi.yaml`**: TFT SPI display (ST7789/ILI9341) — used on Pro boards
- **`fan.yaml`**: Active fan control with temperature sensor — used on Pro boards

### DAC Packages

- **`dac-switch.yaml`**: Simple GPIO enable/disable switch for MAX98357A (Loud-ESP32)
- **`dac-pcm5122.yaml`**: PCM5122 DAC via I2C with volume, EQ and DSP controls (HiFi-ESP32-Plus, Amped-ESP32-Plus)
- **`dac-ma12070p.yaml`**: Infineon MA12070P Class-D amplifier with I2C control — digital volume, mute, enable (Loud-ESP32-Plus)
- **`dac-tas58xx.yaml`**: TAS5805M/TAS5825M DAC using the unified `tas58xx` driver — 15-band EQ, mixer, gain control (Louder-ESP32, Louder-ESP32-Plus, Louder-ESP32-Mini, Louder-ESP32-Pro)
- **`dac-tas58xx-biamp.yaml`**: TAS58xx in bi-amp mode with per-channel EQ
- **`dac-tas58xx-presets.yaml`**: TAS58xx with high/low frequency filter presets for subwoofer/satellite setups

  These three are mutually exclusive and chosen by the `tas58xx_eq`
  substitution (`ganged` / `biamp` / `presets`) rather than by editing the
  package list - see [Choosing the TAS58xx EQ Layout](#choosing-the-tas58xx-eq-layout).

- **`dac-tas58xx-addon-address.yaml`**: overrides the DAC's I2C address for a board whose TAS58xx is strapped away from the part's default (e.g. a TAS5805M with `ADR` low, at 0x2C instead of 0x2D). Merged after one of the three packages above and requires the `tas58xx_address` substitution - see [Overriding the TAS58xx I2C Address](#overriding-the-tas58xx-i2c-address).

### ADC Packages

- **`adc-pcm1863.yaml`**: PCM1863 stereo ADC via I2C — input mux select and PGA gain (HiFi-ESP32-Input). Pulls the `pcm1863` driver from [esphome/esphome#22794](https://github.com/esphome/esphome/pull/22794) until that pull request is merged and released.

### Audio Addon Packages

These addon packages extend the base audio stack to connect an external DAC component:

- **`audio-addon-external-dac.yaml`**: Extends `i2s_speaker_id` to add `audio_dac: external_dac` — needed for Louder-ESP32, HiFi-ESP32-Plus, and other boards with I2C-controlled DACs
- **`sendspin-audio-addon-external-dac.yaml`**: Same as above but extends the Sendspin audio stack
- **`sendspin-audio-addon-ma12070p.yaml`**: Extends Sendspin audio stack specifically for MA12070P DAC

### Media Player Addon Packages

These addon packages extend `external_media_player` with board-specific behavior:

- **`media-player-addon-dac-enable.yaml`**: Turns DAC GPIO on when playback starts, off when idle — used on Loud-ESP32, HiFi-ESP32-Plus, Louder-ESP32, Louder-ESP32-Mini
- **`media-player-addon-dac-enable-dual.yaml`**: Same as above but for dual DAC configurations
- **`media-player-addon-dac-mute.yaml`**: Controls DAC mute via I2C (MA12070P) or GPIO on play/idle — used on Loud-ESP32-Plus
- **`media-player-addon-amp-unmute.yaml`**: Unmutes the TPA3110/TPA3128 amplifier on playback — used on Amped-ESP32
- **`media-player-addon-tas58xx.yaml`**: TAS58xx-specific playback hooks — plays startup sync sound on boot, enables DAC on play, overtemp monitoring
- **`media-player-addon-tas58xx-dual.yaml`**: Same as above for dual TAS58xx configurations

### Sendspin Addon Packages

These addon packages extend Sendspin player components with board-specific behavior:

- **`sendspin-addon-dac-enable.yaml`**: Turns DAC GPIO on/off with Sendspin playback state
- **`sendspin-addon-dac-mute.yaml`**: Controls DAC mute via I2C (MA12070P) with Sendspin playback
- **`sendspin-addon-amp-unmute.yaml`**: Unmutes amplifier with Sendspin playback
- **`sendspin-addon-tas58xx.yaml`**: TAS58xx hooks for Sendspin — startup sync sound on boot, DAC enable on play
- **`sendspin-addon-esp32.yaml`**: ESP32 (non-S3) specific wifi/audio optimizations for Sendspin
- **`sendspin-addon-oled.yaml`**: Scrolling track info on OLED display during Sendspin playback
- **`sendspin-addon-tft.yaml`**: Track info and display management on TFT SPI display during Sendspin playback (Pro boards)
- **`sendspin-addon-voice-assist-tas58xx.yaml`**: TAS58xx hooks for voice assistant + Sendspin combined configs

### Snapclient Addon Packages

These addon packages extend snapclient with board-specific behavior:

- **`snapclient-addon-dac-enable.yaml`**: Enables DAC GPIO on snapclient play
- **`snapclient-addon-dac-mute.yaml`**: Controls DAC mute via I2C (MA12070P) with snapclient playback
- **`snapclient-addon-external-dac.yaml`**: Extends snapclient to use external I2C DAC
- **`snapclient-addon-tas58xx.yaml`**: TAS58xx EQ control and startup sync for snapclient
- **`snapclient-addon-amp-enable.yaml`**: Enables amplifier with snapclient playback

### Feature Packages

- **`amp-unmute.yaml`**: GPIO switch definition for TPA3110/TPA3128 amplifier mute control
- **`ethernet-w5500.yaml`**: W5500 SPI Ethernet module (replaces Wi-Fi config when used)
- **`husb238a.yaml`**: HUSB238A USB-PD sink controller over I2C — attached/voltage/current sensing, capabilities, and voltage selection (Louder-ESP32-Mini, optional)
- **`ch224q.yaml`**: CH224Q USB-PD sink controller over I2C — contract status, voltage, maximum current, adapter capabilities, and voltage selection up to 20 V (Louder-ESP32-Pro rev F and later; on older revisions only this component fails and the rest runs as usual). Requires ESPHome 2026.12.0 or later

### Voice Assistant Packages

Voice assistant packages are sourced from the external [esparagus-echo](https://github.com/sonocotta/esparagus-echo) repository and imported via remote packages:

- **`microphone-i2s.yaml`**: I2S microphone configuration
- **`microphone.yaml`**: Microphone sensor entity
- **`voice-assist.yaml`**: Full voice assistant with wake word detection
- **`voice-assist-sendspin.yaml`**: Voice assistant combined with Sendspin synchronized playback
- **`media-player-addon-voice-assist.yaml`**: Media player hooks for voice assistant integration

### Using Packages

Packages are imported in each config file's `packages:` block:

```yaml
packages:
  audio: !include packages/audio.yaml
  media_player: !include packages/media-player.yaml
  light: !include packages/light.yaml
  ir_receiver: !include packages/ir-receiver.yaml
  monitoring: !include packages/monitoring.yaml
  oled: !include packages/oled.yaml
```

This keeps device-specific configs clean and maintainable.

### Remote Package Import

All config files include a commented-out remote import block that allows pulling packages directly from GitHub without a local clone:

```yaml
packages:
  esparagus_remote:
    url: https://github.com/sonocotta/esp32-audio-dock
    ref: main
    files:
      - firmware/esphome/packages/audio.yaml
      - firmware/esphome/packages/media-player.yaml
      - firmware/esphome/packages/light.yaml
      - firmware/esphome/packages/ir-receiver.yaml
      - firmware/esphome/packages/monitoring.yaml
      - firmware/esphome/packages/oled.yaml
```

Uncomment this block and remove the local `!include` imports to use the latest published packages from the repository automatically. Many configs already use the remote import method by default.

### Optional Hardware Feature Toggles

A board variant or DIY build may be missing the RGB LED, IR receiver, OLED/TFT display or W5500 Ethernet module. Rather than copying a config into your own YAML and editing the `packages:` block — which cuts you off from upstream updates — set the feature toggles and keep importing the config as a package:

```yaml
substitutions:
  name: my-player
  enable_led: "false"     # no RGB LED fitted
  enable_ir: "false"      # no IR receiver fitted
  enable_lan: "false"     # no W5500 Ethernet module
  enable_oled: "false"    # no OLED fitted

packages:
  sonocotta_base:
    url: https://github.com/sonocotta/esp32-audio-dock
    ref: main
    files:
      - firmware/esphome/2-loud-esp32/loud-esp32-s3-idf-sendspin.yaml
```

Every board config carries the toggles its board actually supports — check the `# ===== Optional Hardware Feature Toggles =====` block at the top of the file you are importing. Setting a toggle a config does not define is harmless but does nothing.

| Toggle | Usual default | Controls |
| --- | --- | --- |
| `enable_led` | `"false"` | WS2812 RGB LED on `rgb_led_pin`, and the playback handlers that drive it |
| `enable_ir` | `"true"` | IR receiver on `ir_rx_pin` |
| `enable_lan` | `"false"` | W5500 Ethernet, its diagnostic sensors, and the `network: priority:` list |
| `enable_oled` | `"false"` | SH1106 OLED — clock when idle, track info when playing |
| `enable_tft` | `"false"` | SPI TFT display (Louder-ESP32-Pro, in place of `enable_oled`) |
| `enable_pd` | `"true"` | CH224Q USB-PD controller (Louder-ESP32-Pro). Fitted from rev F; safe to leave on for older revisions |
| `sonocotta_ref` | `main` | The git ref the feature packages are pulled from — set it to the same ref you pinned the config at |

Defaults follow what an ESP32-Audio-Dock board carries **as shipped**: the IR receiver is populated, so `enable_ir` defaults to `"true"`. The RGB LED, the W5500 Ethernet module and the OLED/TFT displays are add-ons that most boards do not have, so they default to `"false"` and you turn on the ones you fitted.

> **Changed defaults.** `enable_led` and `enable_lan` used to default to `"true"`. If you import one of these configs as a package and rely on either, set it explicitly — otherwise your next build drops the LED or the Ethernet. This matters most for devices adopted from an `-eth` factory image, whose dashboard config needs `enable_lan: "true"` to keep the wired link. Note the sister repository [esparagus-media-center](https://github.com/sonocotta/esparagus-media-center) makes the opposite choice: its boards ship with all three populated, so LED, IR and Ethernet all default to `"true"` there.

Notes:

- A disabled feature is **not compiled in at all**. ESPHome expands the substitution expressions in the `files:` paths before fetching them, so the "off" branch resolves to `packages/empty.yaml`, which contributes nothing. There is no GPIO claimed, no entity published and no flash spent.
- Values are accepted quoted or bare (`"false"`, `false`, `no`); anything that is not `true` (case-insensitive) disables the feature.
- `enable_lan` and the display toggle are **mutually exclusive** — the W5500 and the display are wired to the same SPI pins, and the W5500 drives clk/mosi/miso itself rather than sharing the `spi:` component. Setting both aborts the build with a message naming the conflict, instead of failing later on a pin assignment.
- `enable_led: "false"` also swaps `sendspin.yaml` for `sendspin-no-light.yaml` (or `media-player.yaml` for `media-player-no-light.yaml`), because the default playback handlers reference the LED by ID and that has to resolve at compile time. The snapclient configs need no swap — they never touch the LED.
- Requires ESPHome 2025.12 or later for conditional package inclusion; these configs already ask for 2026.10.

Where the toggles are **not** offered, and why:

- **The `*-voice-assist*.yaml` configs have no `enable_led`.** `voice-assist.yaml` and `voice-assist-sendspin.yaml` in the [esparagus-echo](https://github.com/sonocotta/esparagus-echo) repository extend `rgb_front_led` with effects and drive it as the assistant's only state feedback, and there is no no-light variant there. The LED is required rather than optional on those builds. Their other toggles work normally.
- **`9-louder-esp32-mini/*`** has none of this optional hardware in the first place; those configs already use the no-light packages.
- **`distribution/*.yaml`** is deliberately untouched. Those are the build inputs for the shipped factory images, which each ship one fixed hardware shape; they are not meant to be imported as packages.
- **Ethernet that is currently a commented-out line stays commented out.** Turning it on also needs a `network: priority:` list that those configs do not have, so it is left as a manual edit rather than a toggle.

---

## Additional Resources

- **Main Project**: [ESP32 Audio Dock Repository](../../README.md)
- **ESPHome Documentation**: <https://esphome.io>
- **Home Assistant**: <https://www.home-assistant.io>
- **Snapcast**: <https://github.com/badaix/snapcast>
- **Discord Community**: Join our [Discord](https://discord.gg/PtnaAaQMpS) for support

---

## Contributing

ESPHome is very dynamic ecosystem at the moment, when it comes to Sendspin, things are changing literally every day. Found an issue - let me know, create PR, create issue. Help others to figure it out.

---

## License

See [LICENSE](../../LICENSE) in the root directory.
