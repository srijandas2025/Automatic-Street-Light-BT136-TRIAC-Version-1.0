# 💡 Automatic Street Light Controller (BT136 TRIAC Version 1.0)

A compact, purely analog **220V AC automatic dusk-to-dawn street light circuit** built around a **BT136-600D TRIAC**, **DB3 DIAC**, and an **LDR (Light Dependent Resistor)**—no microcontroller, no mechanical relay, and no DC power supply required.

I originally built this point-to-point hardware prototype **2 years ago**, and it has proven to be a rock-solid, jitter-free solid-state AC switch. Because it uses a TRIAC instead of a relay, there are no moving parts, no clicking noise, and no contact wear.

---


https://github.com/user-attachments/assets/0224d46e-7cba-4be8-a437-e95d7f23e844




## ⚠️ HIGH VOLTAGE SAFETY WARNING

> **DANGER — NON-ISOLATED MAINS CIRCUIT!**
> This circuit operates directly on **220V–230V AC mains**. Every component—including the LDR and capacitor—is electrically live when plugged in.
> - **NEVER** touch any part of the circuit while connected to AC mains.
> - Always house the finished build inside a properly insulated plastic enclosure with a clear window for the LDR.
> - Double-check all connections before powering on. Build and test at your own risk.

---

## 📸 Circuit Diagram & Hardware Build

### Handwritten Schematic (v1.0)
![Automatic Street Light Circuit Diagram](Automatic_Street_Light_Triac_version_1.0_Circuit_Diagram.jpeg)

### Point-to-Point Hardware Prototype (2 Years Old!)
| Front View | Angle View |
| :---: | :---: |
| ![Hardware View 1](Automatic_Street_Light_Triac_version_1.0_view1.jpeg) | ![Hardware View 2](Automatic_Street_Light_Triac_version_1.0_view2.jpeg) |

---

## 🛠️ Components Required

| Sl. No. | Component | Value / Specification | Quantity |
| :---: | :--- | :--- | :---: |
| 1 | **TRIAC** | BT136-600D (4A, 600V) | 1 |
| 2 | **DIAC** | DB3 (~32V Breakover Voltage) | 1 |
| 3 | **LDR** | Standard 5mm Light Dependent Resistor | 1 |
| 4 | **Resistors** | 220kΩ (2x connected in parallel = **110kΩ**, ≥1W total rating recommended) | 2 |
| 5 | **Capacitor** | 2.2nF (`222`), 100V Film / Ceramic Capacitor | 1 |
| 6 | **Load** | 220V AC Bulb (Incandescent / LED) | 1 |
| 7 | **Power Supply** | 220V AC, 50Hz Mains | 1 |
| 8 | **RC Snubber *(Optional)*** | 100nF (250V–400V) Cap + 100Ω–150Ω Resistor *(in series)* | 1 set |

### BT136 Pinout (Front Facing Text)
- **Pin 1:** MT1 (Main Terminal 1)
- **Pin 2:** MT2 (Main Terminal 2)
- **Pin 3:** G (Gate)

---

## ⚙️ How the Circuit Works

This circuit uses **solid-state AC phase triggering** to turn a 220V AC bulb ON in the dark and OFF in daylight.

### 1. The Voltage Divider & RC Trigger Network
The **110kΩ** resistor (two 220kΩ resistors in parallel) and the **LDR** form a light-sensitive voltage divider across the AC line, with the **2.2nF** capacitor placed in parallel with the LDR.

### 2. Daytime Operation (Light ON the LDR → Bulb OFF)
- When ambient light falls on the LDR, its resistance drops very low (typically a few hundred ohms to a few kΩ).
- Because the LDR is in parallel with the **2.2nF** capacitor, it acts like a shunt path and prevents the capacitor from charging up.
- The voltage across the capacitor stays well below the **~32V breakover voltage** of the **DB3 DIAC**.
- With no trigger pulse reaching the **Gate (G)** of the **BT136**, the TRIAC remains **OFF**, and the street light stays **OFF**.

### 3. Nighttime Operation (Darkness on the LDR → Bulb ON)
- As darkness falls, the LDR resistance shoots up into the megaohm (MΩ) range, effectively disconnecting itself from the capacitor.
- Now, AC current flows through the **110kΩ** resistor and rapidly charges the **2.2nF** capacitor.
- With $\tau = R \times C = 110\text{k}\Omega \times 2.2\text{nF} = 0.242\text{ ms}$ (much shorter than a 50Hz AC half-cycle of $10\text{ ms}$), the capacitor hits **~32V** very early in every half-cycle.
- The **DB3 DIAC** breaks over and dumps a sharp current pulse into the **BT136 Gate**, latching the TRIAC **ON** for the remainder of each half-cycle.
- Result: **Clean, full-brightness, jitter-free illumination** all night long.

### 4. Note on the Optional RC Snubber
- For standard resistive bulbs or most LED bulbs, the circuit works reliably **without** a snubber.
- If you drive an **inductive load** (such as a fluorescent tube light with a magnetic choke/ballast), add a **100nF (250V–400V) capacitor in series with a 100Ω–150Ω resistor** directly across **MT1 and MT2** to prevent false triggering from voltage spikes ($dv/dt$).

---

## ✨ Key Features
- **Zero Microcontrollers:** 100% analog, pure hardware logic.
- **No Mechanical Relays:** Silent switching with no contact arcing or mechanical failure.
- **Ultra-Compact:** Minimal component count; easily fits inside a small bulb holder or junction box.
- **Stable & Jitter-Free:** Fast RC charging with the 2.2nF capacitor eliminates flickering.

---

## 👨‍💻 Author
**Srijan Das**  
*Born 🌟 to Create and Build 🔥*  
- GitHub: [@srijandas2025](https://github.com/srijandas2025)
