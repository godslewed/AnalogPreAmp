# Analog Microphone Preamplifier 2-Layer PCB

##  Introduction

**Analog Microphone Preamplifier 2-Layer PCB** is a precision, two-layer printed circuit board designed for **low-noise amplification of electret microphone capsule signals**.  
The board is fully **analog**, focusing on clean signal integrity, professional-grade microphone preamplification, and flexible filtering options.

It integrates a **high-performance microphone preamp IC**, **switchable high-pass and low-pass filters**, and a **galvanically isolated ±15V power supply** generated from a 5V input. Audio output is provided via a **2-pin header**, making the board suitable for measurement, audio processing, and recording applications.

---

##  Table of Contents

- Introduction  
- Project Overview  
- Key Features  
- System Architecture  
- Hardware Components  
- Interfaces and Connections  
- Power Supply  
- Installation & Assembly  
- Usage  
- Expansion & Customization  
- Troubleshooting  

---

##  Project Overview

The goal of this project is to create a **high-quality analog microphone preamplifier PCB** that provides:

- Low-noise amplification for **electret microphone capsules**
- Support for professional microphone preamp ICs
- **Switchable high-pass and low-pass filters**
- Stable **±15V analog rails** generated from a 5V source
- Clean, isolated power for sensitive analog circuitry
- Simple integration into audio systems via pin headers
- Reliable analog routing using a **two-layer PCB**

---

##  Key Features

- Two-layer PCB optimized for analog signals
- Electret microphone capsule input
- Professional microphone preamplifier IC support:
  - THAT1510  
  - THAT1512  
  - SSM2019  
  - INA217  
- Switchable **high-pass filter (HPF)**
- Switchable **low-pass filter (LPF)**
- Isolated **±15V power rails** generated from 5V
- USB-C power connector
- 2-pin audio signal output header
- Fully analog signal path (no digital circuitry)

---

##  System Architecture

The signal chain is fully analog and follows this structure:

- Electret microphone capsule input
- Biasing and input conditioning
- Low-noise microphone preamplifier IC
- Optional **high-pass and low-pass filtering**
- Line-level analog output via 2-pin header

Power is supplied through USB-C, converted to an isolated supply, and regulated to **+15V and −15V** to power the analog stages with minimal noise coupling.

<img width="1588" height="1049" alt="Screenshot 2026-02-11 154502" src="https://github.com/user-attachments/assets/87ff134f-e809-4aa0-b2c2-56b01e30be90" />

---

##  Hardware Components

| Component | Description |
|--------|------------|
| Microphone Capsule | Electret condenser microphone |
| Preamp IC | THAT1510 / THAT1512 / SSM2019 / INA217 |
| Filter Network | Switchable HPF and LPF |
| DC-DC Converter | Isolated 5V → ±15V |
| USB-C Connector | Power input |
| Output Header | 2-pin analog audio output |
| Passives | Precision resistors and capacitors |

<img width="1018" height="676" alt="Screenshot 2026-02-11 154521" src="https://github.com/user-attachments/assets/86738d09-8248-4cde-ab1f-4e7c5e3c729d" />
<img width="734" height="521" alt="Screenshot 2026-02-11 154606" src="https://github.com/user-attachments/assets/fe32420d-72fb-41cc-8461-7e7859cd6f38" />

---

##  Interfaces and Connections

### Microphone Input
- Electret capsule connection
- Bias and AC coupling provided on-board

### Filter Control
- Hardware switches to enable/disable:
  - High-pass filter
  - Low-pass filter

### Audio Output
- **2-pin header**
  - Signal
  - Analog ground

### Power Input
- **USB-C connector**
- 5V input only (no data lines used)

---

##  Power Supply

- USB-C 5V input
- Isolated DC-DC converter
- Generates:
  - **+15V**
  - **−15V**

⚠️ Proper grounding and isolation are critical for low-noise performance.

---

##  Installation & Assembly

1. Fabricate the two-layer PCB
2. Solder SMD passive components first
3. Install the microphone preamp IC
4. Assemble filter components and switches
5. Mount the isolated DC-DC converter
6. Add USB-C connector and output header
7. Verify ±15V rails before connecting a microphone

---

##  Usage

1. Connect a 5V supply via USB-C
2. Attach an electret microphone capsule
3. Enable or disable HPF / LPF as required
4. Connect the audio output to an external ADC, mixer, or analyzer
5. Configure gain using external or on-board components
6. Observe clean, amplified analog audio output

---

##  Expansion & Customization

- Alternative filter cutoff frequencies
- Balanced output stage
- Gain control via potentiometer or DIP switch
- Different microphone capsule types
- Shielded enclosure with chassis grounding

---

