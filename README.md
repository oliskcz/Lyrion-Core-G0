<p align="center">
  <h1 align="center">Lyrion Core G0</h1>
  <p align="center">
    STM32G071CBU6 Voice &amp; Audio Development Board<br>
    NAU88C10YG-T mono audio codec with I2S half-duplex voice, electret microphone, 40 mm speaker, switched 3.5 mm mono line-in/headphone jacks, dual Lyrion Link radio sockets, LMS smart expansion port, 4-button OLED UI, and integrated LiPo battery management with dynamic power-path.
  </p>
</p>

<p align="center">
  <a href="#status--roadmap"><img alt="Status: Planning Freeze" src="https://img.shields.io/badge/Status-Design%20Freeze-bf8700?style=flat-square"></a>
  <a href="#core-hardware"><img alt="MCU: STM32G071" src="https://img.shields.io/badge/MCU-STM32G071-0969da?style=flat-square"></a>
  <a href="#audio-subsystem"><img alt="Audio: NAU88C10YG-T" src="https://img.shields.io/badge/Audio-NAU88C10YG--T-6639ba?style=flat-square"></a>
  <a href="#lyrion-link-ports"><img alt="Radio: CC1101" src="https://img.shields.io/badge/Radio-CC1101-6639ba?style=flat-square"></a>
  <a href="#license"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-1a7f37?style=flat-square"></a>
</p>

---

## Table of Contents

1. [What is it?](#what-is-it)
2. [Key Features](#key-features)
3. [System Overview](#system-overview)
4. [Core Hardware](#core-hardware)
5. [Audio Subsystem](#audio-subsystem)
6. [Radio & Smart Module Ports](#radio--smart-module-ports)
7. [Display, UI & Expansion](#display-ui--expansion)
8. [Power & Battery Management](#power--battery-management)
9. [Firmware](#firmware)
10. [Design Decisions](#design-decisions)
11. [Status & Roadmap](#status--roadmap)
12. [License](#license)

---

## What is it?

Lyrion Core G0 is the Pro-tier member of the Lyrion Core family — a development board built around the STM32G071CBU6 (Cortex-M0+ @ 64 MHz, 128 KB flash, 36 KB RAM). Where the [Lyrion Core C0](https://github.com/oliskcz/Lyrion-Core-C0) is the compact leaf-node radio board, the G0 adds the capabilities the C0 cannot do: digital audio capture and playback, a dedicated 4-button menu interface, dual CC1101 sockets, an LMS smart module port, and portable battery operation with hardware power-path switching.

The board serves as the primary voice and telemetry node of the Lyrion ecosystem: an analog electret microphone, a Nuvoton NAU88C10YG-T mono audio codec (LCSC: `C5341231`), and a 40 mm speaker turn it into a push-to-talk (PTT) voice terminal. Two switched 3.5 mm jacks (line-in and headphone/line-out) provide external audio routing with automated hardware insertion detection.

---

## Key Features

| Feature | Specification |
|---|---|
| MCU | STM32G071CBU6, Cortex-M0+ @ 64 MHz, 128 KB flash, 36 KB RAM, UFQFPN-48 |
| Audio codec | Nuvoton NAU88C10YG-T (LCSC: `C5341231`) — 24-bit mono ADC/DAC (8–48 kHz), BTL speaker driver (1 W / 8 Ω @ 5 V), headphone/line driver (40 mW / 16 Ω @ 3.3 V), 5-band EQ, ALC, fractional-N PLL, I2S + I2C, QFN-20 (4×4 mm) |
| Microphone | INGHAi GMI9745P-30dB electret condenser, differential input (`MIC+`/`MIC-`) via codec PGA (-12 dB to +35.25 dB) + `MICBIAS` |
| Speaker | XHXDZ 40 mm, 8 Ω, 2 W — case-mounted, driven directly by codec differential BTL output (`SPKOUT+`/`SPKOUT-`) |
| Audio jacks | 3.5 mm input (line-in, routed to codec `MIC+`/`MIC-` via switched jack) + 3.5 mm output (headphone/line-out, codec `MOUT`) with switched jack-detect inputs (PC7 / PC13) |
| Display | 0.96" SSD1306 OLED 128×64 on 4-pin I2C1 header @ 0x3C (1.3" SH1106 option) |
| Sensors | TMP102 temperature sensor on I2C1 @ 0x49 |
| Radio sockets | LL1 + LL2 raw CC1101 sockets on shared SPI2 bus (PA0, PB14, PB15) + discrete CS and GDO lines |
| Smart port | LMS (Lyrion Smart Port standard) 1x7 2.54 mm header (5V, 3.3V, GND, TX, RX, CS, IRQ) |
| UI controls | 4-button OLED navigation matrix (UP PB8, DOWN PB9, OK PA15, BACK PC14) + dedicated PTT button (PA1) |
| Indicators | Discrete LED1 (PC0), LED2 (PC1), and 1x addressable WS2812B RGB LED (PB1, TIM3_CH4 + DMA1) |
| Expansion headers | Spare UART (USART2), Spare I2C (I2C2), Spare SPI (with CS_SPARE), and ADC / DAC header (2x DAC, 2x ADC) |
| Battery management | IP2312-4V35 buck charger (1A/1.5A/3A solder bridges, NTC), XB5352A 1S LiPo protection IC |
| Power-path | Dynamic load sharing: MT3608 5V boost converter automatically disabled on USB connection; 5V_SYS powered from USB 5V or battery |
| Logic regulation | TLV75733PDBVR low-dropout regulator fed by 5V_SYS for rock-solid 3.30V logic rail |
| Fuel gauge | 2:1 precision resistive divider from VBAT into PB12 (ADC1_IN16) |
| Console & debug | CH340C USB-UART on USART1 (PA9/PA10), 5-pin 2.54 mm SWD header with NRST |

---

## System Overview

```mermaid
flowchart TD
    subgraph Power ["Power & Battery Subsystem"]
        USBC["USB-C 5 V"] --> IP["IP2312 Buck Charger"]
        IP --> PROT["XB5352A Protection"]
        BATT["1S LiPo Battery"] <--> PROT
        PROT --> BOOST["MT3608 5V Boost"]
        USBC -.->|"USB Detect (NPN Disable)"| BOOST
        USBC -->|"Schottky"| SYS5V["5V_SYS Rail"]
        BOOST -->|"Schottky"| SYS5V
        SYS5V --> LDO["TLV75733 LDO"]
        LDO --> V33["3.3V Logic Rail"]
    end

    subgraph MCU_Block ["STM32G071CBU6 MCU"]
        MCU["Cortex-M0+ @ 64 MHz"]
    end

    subgraph Audio_Block ["Audio Subsystem"]
        CODEC["NAU88C10YG-T Mono Codec"]
        MIC["Electret Mic"] --> CODEC
        JIN["3.5 mm Line-In"] --> CODEC
        CODEC --> SPK["40 mm 8 Ω Speaker (BTL)"]
        CODEC --> JOUT["3.5 mm Headphone Out"]
    end

    SYS5V -->|"VDDSPK (1W)"| CODEC
    SYS5V --> WS["WS2812B RGB LED"]
    V33 --> MCU
    V33 --> CODEC

    MCU <-->|"I2C1"| CODEC
    MCU <-->|"I2S1 Half-Duplex"| CODEC
    MCU <-->|"I2C1"| OLED["SSD1306 OLED"]
    MCU <-->|"I2C1"| TMP["TMP102 Temp"]
    MCU -->|"TIM3_CH4 PWM"| WS
    MCU <-->|"SPI2"| LL1["LL1 (CC1101 #1)"]
    MCU <-->|"SPI2"| LL2["LL2 (CC1101 #2)"]
    MCU <-->|"USART3 + CS + IRQ"| LMS["LMS 1x7 Smart Port"]
    MCU <-->|"USART1"| CH340["CH340C USB-UART"]
