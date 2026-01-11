# 🔒 Smart Access Control System (PIC16F)

<div align="center">

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)
![Platform](https://img.shields.io/badge/Microcontroller-PIC16F877A-red?style=for-the-badge&logo=microchip)
![Tool](https://img.shields.io/badge/IDE-MPLAB__X-green?style=for-the-badge)

**Bare-Metal Firmware | Non-Blocking Logic | Finite State Machine (FSM)**

</div>

---

## 📺 Demo Preview

<div align="center">
  <img src="media/demo.gif" alt="System Simulation Demo" width="600"/>
  <p><i>Proteus VSM Simulation: Short Press (Access) vs. Long Press (Panic Alarm)</i></p>
</div>

---

### 🇬🇧 English Description
**Industrial-grade access control logic** implementation on a PIC16F877A microcontroller. The system features a **Non-Blocking Architecture** that discriminates user inputs based on duration using hardware Timers.

* **Smart Input:** Distinguishes between "Open Door" (<1s) and "Panic Alarm" (>2s) using a single button.
* **Zero-Latency:** Uses **External Interrupts (ISR)** for immediate wake-up.
* **FSM Logic:** Implements a Finite State Machine managed by **Timer 1 (16-bit)** in the background.
* **Safety:** The CPU remains free to execute other tasks while monitoring the button state.

---

### 🇪🇸 Descripción en Español
Implementación de **lógica de control de acceso industrial** en un microcontrolador PIC16F877A. El sistema utiliza una **Arquitectura No Bloqueante** que discrimina las entradas del usuario según su duración mediante Timers de hardware.

* **Entrada Inteligente:** Distingue entre "Abrir Puerta" (<1s) y "Alarma de Pánico" (>2s) con un solo botón.
* **Latencia Cero:** Uso de **Interrupciones Externas (ISR)** para respuesta inmediata.
* **Lógica FSM:** Máquina de Estados Finitos gestionada por el **Timer 1 (16 bits)** en segundo plano.
* **Seguridad:** La CPU permanece libre para ejecutar otras tareas mientras monitoriza el estado del botón.

---

### 🇩🇪 Projektbeschreibung
Implementierung einer **industriellen Zugangskontrolllogik** auf einem PIC16F877A-Mikrocontroller. Das System verfügt über eine **nicht-blockierende Architektur**, die Benutzereingaben basierend auf der Dauer mithilfe von Hardware-Timern unterscheidet.

* **Intelligente Eingabe:** Unterscheidet zwischen "Tür öffnen" (<1s) und "Panikarlarm" (>2s) mit einer einzigen Taste.
* **Zero-Latency:** Verwendung von **externen Interrupts (ISR)** für sofortige Reaktion.
* **FSM-Logik:** Endlicher Automat (Finite State Machine), gesteuert durch **Timer 1 (16-Bit)** im Hintergrund.
* **Effizienz:** Die CPU bleibt frei für andere Aufgaben, während der Taster überwacht wird.

---

## 🛠️ Hardware & Tools

| Component | Specification | Function |
| :--- | :--- | :--- |
| **MCU** | PIC16F877A | Core Logic & Processing |
| **Clock** | 4 MHz (XT) | System Timing |
| **Input** | Push Button (RB0) | External Interrupt Source |
| **Timer 1** | 16-bit Timer | Duration Measurement (100ms ticks) |
| **Outputs** | LEDs / UART | Visual & Serial Feedback |

---

## 🚀 How to Run

1.  Open the project in **MPLAB X IDE**.
2.  Compile the firmware using **XC8 Compiler**.
3.  Load the generated `.hex` file into the **Proteus** simulation (`simulation/security_sys.pdsprj`).
4.  Run simulation.

---

<div align="center">
  <sub>Designed by Emilio | Engineering Student @ UCLM</sub>
</div>
