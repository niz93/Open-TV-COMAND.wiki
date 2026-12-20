### Attention(!) this is a non‑commercial project, I do not provide installation services, and I do not sell software. Moreover, your device does not require any (!) modifications; you need to follow the installation instructions.

### All instructions, materials, software, diagrams, and technical solutions are provided as is, without guarantees, liability, or technical support. If something doesn’t work, you can open an issue and describe your situation, and also raise a beer in my honor.


<p align="center">
  <img src="https://github.com/niz93/Open-TV-COMAND/blob/main/pic/CP_on_COMAND.jpg" alt="CP on COMAND" width="70%" />
</p>


**1) Necessary components:**

1.1) - Raspberry Pi supported by [LIVI](https://github.com/f-io/LIVI).
  Please refer to the LIVI documentation for current hardware
  requirements and supported Raspberry Pi models.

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/5e60ecce-482a-4575-87ca-baa0b54c5aa0" width="70%" />
</p>


**2) [Preparing CANable/CandleLight/Klipper/UCAN ](https://github.com/niz93/Open-TV-COMAND#initial-installation-via-usb-dfu)**

**3) [Preparation of the VGA‑COMAND H‑V to S synk adapter ](https://github.com/niz93/Open-TV-COMAND/blob/main/EDID/README.md#hsyncvsync-to-composite-sync)**

**4) The rest of the wiring**


<p align="center">
  <img src="https://github.com/user-attachments/assets/a2eba217-7007-4045-b7cc-02fc8d25d530"  width="70%" />
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/073fd777-2b43-4877-9a01-83e989eeb064"  width="70%" />
</p>

**4.1) Power supply**



COMAND connector| Pin | Signal | APA-1 connection
-- | -- | -- | --
C1 | 05 | CD changer ground | GND
C1 | 06 | CD changer supply | IN
C2 | 01 | Wake-up | EN



Connect a cut USB cable to the power output of the mikrotik apa-1.



<p align="center">
  <img src="https://github.com/user-attachments/assets/c57a0fac-e20e-4dc0-a55c-47f6475ca6fd"  width="70%" />
</p>


**4.2 CAN**

pin 17 BOSCH CAN Lo — L CAN-USB
pin 18 BOSCH CAN Hi — H CAN-USB


**4.3 Audio**

pin 02 TV sound on the right — 3.5 mm
pin 03 TV sound GND — 3.5 mm
pin 11 TV sound on the left — 3.5 mm
pin 12 TV sound shield — 3.5 mm


**5) [Preparing RPi](https://github.com/f-io/LIVI#installation)**

Choose the options that you have installed. It is recommended to select the option:

`Which display?`
`MERCEDES_COMAND2_LQ5AW136_320_230p_60Hz.edid`


**6) Installation in a car**

The entire kit connects ONLY to the C1 and C2 connectors and does not require any additional connections. In the W209 body, the kit fits perfectly under the COMAND in the climate control niche and does not conflict with other devices, and there are no abnormal overheating issues.


<p align="center">
  <img src="https://github.com/user-attachments/assets/22480b42-c1c1-4f7d-98fc-f5d33767e90d"  width="70%" />
</p>

**7) Option**

**7.1) ASCII text on IC, vehicle telemetry - [LiviToSerial script](https://github.com/niz93/Open-TV-COMAND/tree/main/LIVI%20integration#installation-example-for-raspberry-pi-user-pi)**

**7.2) [Automated DFU STM32 flash update from Linux](https://github.com/niz93/Open-TV-COMAND/tree/main#prerequisites-dfu-stm32-flash)**

**7.3) [Touch panel](https://github.com/niz93/Open-TV-COMAND/wiki/Touch-panel-for-COMAND-2.0)**



