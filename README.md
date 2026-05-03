# 🏎️ High-Speed Autonomous Line Follower

> **3 Design Iterations · 3 Years · National Competition Circuit**  
> PID Control · ARM Cortex-M7 · Custom IR Sensor Array

[![Arduino](https://img.shields.io/badge/Embedded-ARM_Cortex--M7-blue?style=flat-square)]()
[![PID](https://img.shields.io/badge/Control-PID-green?style=flat-square)]()
[![Competition](https://img.shields.io/badge/Result-1st_Place_IIT_Bombay-gold?style=flat-square)]()

> ⚠️ **Note:** Control code is withheld — this robot is actively used in national-level competitions.

---

## Competition Results

| Competition | Result |
|---|---|
| Techfest '23, IIT-Bombay | 🥇 **1st Place** — Meshmerize & CozmoClench Zonals |
| MAMS Raiwala | 🥇 **1st Place** |
| ESYA '23, IIIT-Delhi | 🥉 **3rd Place** — RoboQuest |
| Shaastra '25, IIT-Madras | 🏅 **Top 10** — RoboRun |
| Technoxian World Robotics Championship | 🏅 **2× Finalist** ('22 & '23) |

---

## Three Iterations

### Iteration 1 (2022) — The Baseline
- Basic IR sensing, simple threshold-based control
- Competed at Technoxian — learned exactly what the performance ceiling was

### Iteration 2 (2023) — Ambient Light Problem Solved
- Hall-effect sensing approach explored, abandoned
- Identified ambient light as primary failure mode at competition venues
- Designed custom IR sensor array with shielding geometry to reject environmental illumination
- Result: 1st place at IIT-Bombay Techfest, 1st at MAMS Raiwala

### Iteration 3 (2024) — Encoder Feedback Added
- Upgraded MCU to **ARM Cortex-M7** running PID at **600 MHz**
- Added differential encoder feedback on 4WD drivetrain for real-time slip correction
- Slip correction was the key insight — at high speed, wheel slip on turns was causing cumulative position error that the previous IR-only loop couldn't compensate
- Top 10 at IIT-Madras Shaastra

---

## Technical Architecture (Final Iteration)

| Component | Implementation |
|---|---|
| MCU | ARM Cortex-M7 @ 600 MHz |
| Sensing | Custom IR array — ambient-light-immune design |
| Control | PID (tuned per track surface) |
| Drivetrain | 4WD with differential encoder feedback |
| Slip correction | Real-time encoder comparison → asymmetric PWM compensation |

---

## What I Learned Across 3 Years

The most valuable thing was the failure analysis between iterations — not the wins. Iteration 1 failed because I didn't understand ambient light rejection. Iteration 2 failed at high speed because I didn't understand slip dynamics. Iteration 3 addressed both. The 3-year arc of this project is a case study in iterative embedded systems engineering.

---

## Photos & Videos

*Competition footage available on request — contact: sarthakvarchasvi@gmail.com*
