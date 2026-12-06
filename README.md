# ESP32-S3 M.2 Compute Module

A custom **4-layer M.2 Key A** development board powered by the **ESP32-S3-WROOM-1**, featuring onboard **USB-C**, hardware cryptographic authentication (**ATECC608B**), a dedicated **3.3V LDO regulator (LD1117)**, status LEDs, and full GPIO/I2C breakout to the M.2 edge connector.

Designed in **KiCad** by **EMod**.    

---

## DISCLAMER: This is still in the prototyping stage, functionality cannot be confirmed altho actual PCB test are incoming in the near future.

---

## Key Features

- **Microcontroller:** Espressif **ESP32-S3-WROOM-1** (Dual-core Xtensa LX7, Wi-Fi 802.11 b/g/n, Bluetooth 5 LE, native USB OTG)
- **Form Factor:** Custom M.2 **Key A** edge-connector card (`0.8 mm` PCB thickness, widened upper component deck for full peripheral routing)
- **Hardware Security:** Microchip **ATECC608B** CryptoAuthentication™ co-processor over I2C (`SDA` / `SCL`)
- **Power Regulation:** Onboard **LD1117-3.3** LDO voltage regulator stepping `5V` USB-C `VBUS` down to `3.3V`
- **Onboard Controls & Indicators:**
  - Dedicated **`BOOT`** and **`RST`** tactile pushbuttons
  - Power and status indicator LEDs (**`5V`**, **`3.3V`**, and **`WRK`** user status LED)
  - Exposed test points (`TP1`–`TP9`) for `5V`, `3.3V`, `GND`, `TX`, `RX`, `SDA`, `SCL`, `EN`, and `BOOT`
- **RF-Safe Layout:** Dedicated antenna keep-out zone across all copper layers underneath the ESP32-S3 PCB antenna

---
<img width="568" height="564" alt="Screenshot 2026-12-01 171459" src="https://github.com/user-attachments/assets/3f230430-b198-432a-8498-a9a19f88f86f" />

---

## Hardware Architecture & 4-Layer Stackup

This board uses a **4-layer, `0.8 mm` FR-4 (`TG135`)** PCB stackup to maintain M.2 mechanical compatibility while providing clean power distribution and signal integrity:

| Layer | Name | Assignment / Purpose |
| :--- | :--- | :--- |
| **Layer 1 (Top)** | `F.Cu` | Primary components (`ESP32-S3-WROOM-1`, `USB-C`, `ATECC608B`, `LD1117`, LEDs, buttons) + signal routing + `GND` pour |
| **Layer 2 (Inner 1)** | `In1.Cu` | Solid `GND` reference plane |
| **Layer 3 (Inner 2)** | `In2.Cu` | Dedicated `+3.3V` power plane |
| **Layer 4 (Bottom)** | `B.Cu` | Secondary signal routing + bottom M.2 edge fingers + `GND` pour |

---
<img width="443" height="678" alt="image" src="https://github.com/user-attachments/assets/2e44dff7-a632-4d8f-8143-3374920756d0" />
<img width="303" height="654" alt="image" src="https://github.com/user-attachments/assets/75bd9eeb-406f-4aef-a4ff-1eeeb3874c2b" />

---

## Bill of Materials (BOM)

| Designator | Component / Value | Package / Footprint | Notes |
| :--- | :--- | :--- | :--- |
| `U1` | **ESP32-S3-WROOM-1** | Module (`ESP32-S3-WROOM-1`) | Wi-Fi + BLE MCU with native USB (`IO19`/`IO20`) |
| `U2` | **LD1117S33TR** (`3.3V` LDO) | `SOT-223` | Converts `5V` USB input to `3.3V` system rail |
| `U3` | **ATECC608B-SSHDA** | `SOIC-8` | Hardware cryptographic element (I2C) |
| `J1` | **USB Type-C Receptacle (16-Pin)** | SMD USB-C 2.0 | Native USB data (`D+`/`D-`) and `5V` power |
| `J3` | **M.2 Key A Edge Connector** | `Bus_M.2_Socket_A` | Breakouts for `3.3V`, `GND`, `I2C`, and GPIOs |
| `SW1`, `SW2` | Tactile Pushbuttons (`BOOT`, `RST`) | SMD Tactile Switch | Flash download mode & hardware reset |
| `D1`–`D3` | Status LEDs (`5V`, `3.3V`, `WRK`) | `0805` / `0603` SMD | Power rail and programmable GPIO indicators |
| `R1`–`R11` | Resistors (`10kΩ`, `5.1kΩ`, `1kΩ` / `330Ω`) | `0603` / `0805` SMD | USB-C `CC1`/`CC2` `5.1kΩ` pulldowns, I2C/EN pull-ups, LED current limiters |
| `C1`–`C6` | Decoupling Capacitors (`10µF`, `100nF`) | `0603` / `0805` SMD | Regulator input/output bulk & IC bypass filtering |

---
<img width="568" height="564" alt="Screenshot 2026-12-01 171459" src="https://github.com/user-attachments/assets/c4bc93ed-9f23-426f-b143-e128dcc322d8" />

---

<img width="786" height="262" alt="Screenshot 2026-12-01 171516" src="https://github.com/user-attachments/assets/028b7831-8ab9-45d1-8923-82e43783abb2" />

---

<img width="283" height="595" alt="Screenshot 2026-12-01 171509" src="https://github.com/user-attachments/assets/fa04380b-ef8f-46bb-9ff3-0c9f4a923714" />
<img width="263" height="598" alt="Screenshot 2026-12-01 171530" src="https://github.com/user-attachments/assets/3dd8b3a7-b5ec-400a-b4fc-0f00f74d8796" />

---

## PCB Manufacturing Specifications (JLCPCB)

If ordering bare PCBs from **JLCPCB** using the exported Gerber `.zip`:

- **Layers:** `4`
- **PCB Thickness:** `0.8 mm` *(Required for M.2 edge connector fit)*
- **Base Material:** `FR-4 TG135`
- **Surface Finish:** `LeadFree HASL` (or `ENIG` for gold-plated edge fingers)
- **Outer / Inner Copper Weight:** `1 oz` outer / `0.5 oz` inner
- **Min Track / Spacing:** `0.127 mm` (`5 mil`)
- **Min Via Hole / Diameter:** `0.3 mm` / `0.45 mm`

---
## PCB schematic layout

<img width="1125" height="773" alt="image" src="https://github.com/user-attachments/assets/a952c586-2855-421a-a214-77b1724b7574" />

---

## Assembly Notes

- **Reflow Soldering:** Can be assembled using a mini hotplate with low-temperature bismuth solder paste (`Sn42/Bi58`, `138°C`)—no stencil required. Apply only 4–5 pinhead-sized dots of paste to `U1`'s central thermal ground pad (`Pad 41`) so the module sits flat on its outer castellated pads.
- **USB-C & Switches:** Hand-solder or briefly reflow `J1` (USB-C) and the `BOOT`/`RST` tactile switches last to avoid overheating plastic housings.
- **M.2 Slot Safety Warning:** Although this board uses a physical **M.2 Key A** edge connector, its pinout is custom for **3.3V / GPIO / I2C carrier boards**—do **not** insert it into a standard PC Wi-Fi/NVMe M.2 motherboard slot unless your host backplane matches this custom pinout.

---

# ESP32-S3 M.2 Compute Module Test Breakout Board

A custom test jig to probe induvidual pins from the M.2 CM

## DISCLAMER: This is still in the prototyping stage, functionality cannot be confirmed altho actual PCB test are incoming in the near future.

---

## Hardware Architecture 

<img width="539" height="851" alt="image" src="https://github.com/user-attachments/assets/c600f716-e715-43a4-b09a-26fc3ad4baeb" />  

---

## PCB 

<img width="335" height="627" alt="image" src="https://github.com/user-attachments/assets/57a1565c-a5c6-427e-b4fb-1818a9f0440d" />

---




## License

Open-source hardware under MIT liscence — feel free to fork, modify, and adapt for your own carrier boards.
