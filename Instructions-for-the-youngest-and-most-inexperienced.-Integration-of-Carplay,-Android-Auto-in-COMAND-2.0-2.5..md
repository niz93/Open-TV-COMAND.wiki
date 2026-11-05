### Attention(!) this is a non‑commercial project, I do not provide installation services, and I do not sell software. Moreover, your device does not require any (!) modifications; you need to follow the installation instructions.

### All instructions, materials, software, diagrams, and technical solutions are provided as is, without guarantees, liability, or technical support. If something doesn’t work, you can open an issue and describe your situation, and also raise a beer in my honor.


<p align="center">
  <img src="https://github.com/niz93/Open-TV-COMAND/blob/main/pic/CP_on_COMAND.jpg" alt="CP on COMAND" width="70%" />
</p>


**1) Necessary components:**

1.1) Single-board PC RPi of any modification from 512MB

1.2) Metal housing for RPi 

1.3) Memory card from 16GB micro SD — recommended Samsung EVO

1.4) For Carplay [MFi Authentication](https://github.com/f-io/LIVI/discussions/346) chip OR [any adapter compatible with LIVI Link](https://github.com/f-io/LIVI/blob/main/LIVI-LINK.md)

1.5) HDMI — VGA Adapter 

1.6) USB-CAN adapter — CANable/CandleLight/Klipper/UCAN

1.7) USB DAC with powerful output, recommended by Fosi DS2

1.8) Car power adapter — Mikrotik APA-1

1.9) USB cables, short ~10-15cm high—quality - 3 pieces

1.10) VGA connector D-Sub 15 pin, high‑density plug, 3‑row, for DHS‑15M cable (DS1035‑15M)

1.11) Housing for D-Sub 9‑pin connector — DS1047‑09‑M2L‑N

1.12) Transistor 2N3904, TO‑92

1.13) Leaded resistor, 10 kΩ

1.14) Pins — Nano MQS (2-1703930-1): 7 video, 3 power, 2 CAN, 3 audio = 15 pieces.

1.15) Cable 3.5 Jack.

1.16) (if missing) C1 connector housing A0345457528

1.17) (if missing) Connector housing C2 A0005454230

1.18) (optional) Touch screen from KORG Kaoss Pad kp3

1.19) (optional) USB controller for 4‑wire touch screen

1.20) Mounting wires with a cross‑section of 0.5 mm²

<img width="1280" height="956" alt="image" src="https://github.com/user-attachments/assets/5e60ecce-482a-4575-87ca-baa0b54c5aa0" />

**2) [Preparing CANable/CandleLight/Klipper/UCAN ](https://github.com/niz93/Open-TV-COMAND#how-to-use)**

**3) [Preparation of the VGA‑COMAND H‑V to S synk adapter ](https://github.com/niz93/Open-TV-COMAND/tree/main/EDID#h-v-to-s-synk)**

**4) The rest of the wiring**

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/a2eba217-7007-4045-b7cc-02fc8d25d530" />


<img width="746" height="758" alt="image" src="https://github.com/user-attachments/assets/073fd777-2b43-4877-9a01-83e989eeb064" />


**4.1) Power supply**

Connector C1
pin 05 — power CD changer — GND mikrotik apa-1
pin 06 + power CD changer — IN mikrotik apa-1
Connector C2
pin 01 Wake up (BOSCH CAN) — EN mikrotik apa-1

Connect a cut USB cable to the power output of the mikrotik apa-1.


<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/c57a0fac-e20e-4dc0-a55c-47f6475ca6fd" />

<img width="960" height="1280" alt="photo_2026-08-19_23-29-54 (2)" src="https://github.com/user-attachments/assets/f7083b9b-6af1-4769-9f7f-63f873cdc69e" />


**4.2 CAN**

pin 17 BOSCH CAN Lo — L CAN-USB
pin 18 BOSCH CAN Hi — H CAN-USB


**4.3 Audio**

pin 02 TV sound on the right — 3.5 mm
pin 03 TV sound GND — 3.5 mm
pin 11 TV sound on the left — 3.5 mm
pin 11 TV sound screen — 3.5 mm


**5) [Preparing RPi](https://github.com/f-io/LIVI#installation)**

Choose the options that you have installed. It is recommended to select the option:

`Which display?`
`MERCEDES_COMAND2_LQ5AW136_320_230p_60Hz.edid`


**6) Installation in a car**

The entire kit connects ONLY to the C1 and C2 connectors and does not require any additional connections. In the W209 body, the kit fits perfectly under the COMAND in the climate control niche and does not conflict with other devices, and there are no abnormal overheating issues.

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/22480b42-c1c1-4f7d-98fc-f5d33767e90d" />

**7) Option**

**7.1) ASCII text on IC, vehicle telemetry - [LiviToSerial script](https://github.com/niz93/Open-TV-COMAND/tree/main#install-livitoserial-script)**

**7.2) [Automated DFU STM32 flash update from Linux](https://github.com/niz93/Open-TV-COMAND/tree/main#prerequisites-dfu-stm32-flash)**

**[7.3) Touch pane](https://github.com/niz93/Open-TV-COMAND/wiki/Touch-panel-for-COMAND-2.0)l**



