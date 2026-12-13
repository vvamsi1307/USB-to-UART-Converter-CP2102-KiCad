# USB-C to UART Bridge: CP2102N (KiCad)

A compact **USB-C to UART converter** for programming and debugging microcontrollers. The board is protected against ESD and over-current and fits on a small 2-layer PCB.

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white) ![CP2102N](https://img.shields.io/badge/CP2102N-e8590c?style=for-the-badge) ![USB](https://img.shields.io/badge/USB-Type----C-555?style=for-the-badge) ![PCB](https://img.shields.io/badge/PCB-2_layer-2ea043?style=for-the-badge)

<p align="center"><img src="usb%20to%20uart/picture/Screenshot%202026-03-06%20143138.png" width="80%" alt="3D render of the USB-C to UART board"></p>

## Design highlights

| Block | Implementation |
|---|---|
| USB-UART bridge | Silicon Labs **CP2102N** (QFN-28, exposed pad) |
| Connector | **USB Type-C** receptacle (USB 2.0, HRO TYPE-C-31-M-12) with 5.1 kΩ CC pull-downs |
| ESD protection | **USBLC6-2SC6** on D+/D- plus a TVS diode on VBUS |
| Over-current | 1812 **polyfuse** on the VBUS input |
| Signal integrity | 22 Ω series resistors on the USB data lines, 100 nF + 10 µF decoupling |
| Status | 3 status LEDs (power and activity, 0603) |
| Output | 5-pin 2.54 mm header carrying UART TX/RX, power and GND |
| PCB | 2-layer board with ground pour; 0603 passives throughout |

## Gallery

| Schematic | Layout | 3D |
|---|---|---|
| <img src="usb%20to%20uart/picture/Screenshot%202026-03-06%20103617.png"> | <img src="usb%20to%20uart/picture/Screenshot%202026-03-06%20143128.png"> | <img src="usb%20to%20uart/picture/Screenshot%202026-03-06%20120225.png"> |

## Repository

```
usb to uart/
├── usb to uart.kicad_sch / .kicad_pcb / .kicad_pro   # KiCad source
├── *.gbr, *-job.gbrjob                              # Gerbers, ready for fabrication
└── picture/                                         # renders and screenshots
```

## Uses
Flashing ESP32 / STM32 / AVR boards, reading serial debug logs, and talking to GSM/GPS modules from a PC.

---

<sub>Designed and built by <b>Veerapalli Vamsi</b> · Embedded Systems &amp; PCB Design · <a href="https://www.linkedin.com/in/veerapallivamsi">LinkedIn</a> · <a href="https://github.com/vvamsi1307">GitHub</a> · <a href="mailto:v.vamsi1307@gmail.com">Email</a></sub>
