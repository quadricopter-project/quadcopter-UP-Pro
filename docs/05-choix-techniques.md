# 05 - Technical Trade-Offs & Component Selection

This file contains calculations, comparatives and justificatives choices of materials (Trade-off studies).

## 1. Microcontroller Unit (MCU) Selection

- **Options Considered:** STM32 (ARM Cortex-M4), ESP32 (Dual-core XTensa), ATmega328P.
- **Selection:** _ESP32_
- **Justification:** Computational headroom for floating-point PID calculations, hardware timers for high-frequency PWM generation, and available bus interfaces.

## 2. Propulsion System Sizing

- **Target Takeoff Weight (Estimated):** $\approx 1.5\text{ kilograms}$
- **Required Total Thrust (TWR = 2:1):** $\ge 2 \times \text{Takeoff Weight}$
- **Per-Motor Thrust Requirement:** $\frac{\text{Total Thrust}}{4}$

## 3. Battery & Power Budget

- **Battery Configuration:** LiPo $X\text{S}$ ($X\text{V}$)
- **Capacity Sizing:** Selected to meet the **15-minute continuous flight requirement** based on average hover current consumption estimates.
