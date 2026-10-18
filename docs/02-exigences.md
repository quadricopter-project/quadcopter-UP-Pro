# 02 - Requirements & System Specifications

## 1. System Requirements Table

| ID             | Category   | Requirement Description                                                     | Target Value / Criteria                                           | Validation Method                   |
| :------------- | :--------- | :-------------------------------------------------------------------------- | :---------------------------------------------------------------- | :---------------------------------- |
| **REQ-SAF-01** | Safety     | Automatic emergency landing upon loss of radio control signal (Fail-safe).  | Motor power disarm / controlled descent within 1s of signal loss. | Ground Simulation & Disconnect Test |
| **REQ-PER-01** | Endurance  | Minimum continuous hovering flight time on a single battery charge.         | $\ge 15\text{ minutes}$                                           | Flight Test                         |
| **REQ-PER-02** | Power      | Thrust-to-Weight Ratio (TWR) ensuring dynamic stability and responsiveness. | $\ge 2:1$                                                         | Static Thrust Stand Measurement     |
| **REQ-ERG-01** | Control    | Intuitive radio controller mapping and responsive flight behavior.          | Latency $< 50\text{ ms}$; standard Mode 2 layout.                 | Pilot Evaluation                    |
| **REQ-VIS-01** | Visibility | High-contrast visual identification during line-of-sight flight.            | Distinct color scheme / orientation LEDs visible at $30\text{m}$. | Visual Inspection                   |

## 2. Constraint Analysis

- **Cost Target:** Maintain overall hardware budget within allocated student project funds.
- **Weight Budget:** Total takeoff weight (AUW) constrained by motor-propeller thrust curves.
-
