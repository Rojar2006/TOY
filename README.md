# TOY
Mixed-signal hardware for a screenless interactive media player. Features a dual-board stack: Aariv_1 (MCU logic, 8-ch tactile UI, DFPlayer MP3 engine) and Aariv_2 (6-ch IR reflective sensor array for barcode scanning). Includes custom DC-DC PMIC section for Li-ion efficiency. Optimized for signal integrity and high-density DFM. Tools: KiCAD 8.

**Project Title: Modular Hardware Ecosystem for Screenless Interactive Media**
Role: Lead Hardware Architect & PCB Designer

Project Overview

This project involves the end-to-end hardware development of a screenless, tactile interactive toy designed for the Kerala Startup Mission (KSUM). The system is designed to provide a rich multimedia experience using physical "barcode" inputs to trigger localized audio content, bypassing the need for digital screens.
Technical Architecture
The system is split into a modular two-board stack to optimize signal integrity and mechanical integration:
1. Command & Media Control Board (Aariv_1)
  * Processing: Integrated MCU managing real-time interrupt-driven user inputs and UART communication.
  * Media Engine: Implementation of a DFPlayer Mini subsystem for high-fidelity MP3 decoding and playback.
  * User Interface: 8-channel tactile switch matrix (Volume, Navigation, Playback Control) designed for high-cycle durability.
  * Audio Path: Optimized signal routing for direct speaker drive with minimal EMI interference.
2. Power Management & Optical Sensing Board (Aariv_2)
  * Power Delivery Network (PDN): Features a dedicated DC-DC Buck Converter circuit for efficient 5V/3.7V to 3.3V regulation, optimized for battery-operated longevity.
  * Optical Barcode Scanner: A custom-designed 6-channel IR Reflective Sensor Array for reading physical "tag" data.
  * Signal Integrity: Specialized ground plane isolation and decoupling strategy to prevent switching noise from the PMIC from affecting sensitive analog sensor readings.
Key Engineering Challenges Solved
  * Mixed-Signal Design: Successfully isolated high-current power switching noise from low-level analog sensor signals.
  * Mechanical Constraint Optimization: Fitted a complex multi-module system into a tight, toy-grade form factor.
  * DFM (Design for Manufacturing): Optimized component placement and trace widths to ensure reliable prototyping and potential mass production.
  * Updated the physical interface from a binary input to a trinary input, thus enabling more possible inputs with lesser hardware and saved board real estate.
Tools & Technologies
  * EDA Tool: KiCAD 8.0
  * Simulation: LT SPICE (for power regulation stability)
  * Hardware: ESP32 Ecosystem, IR photodiodes, MP3 Decoders.
