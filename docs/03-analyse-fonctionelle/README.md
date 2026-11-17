# 03 - Functional Analysis

This directory documents the functional analysis of the quadcopter system. It presents the system's mission, its interactions with the external environment, and the functional requirements and constraints identified during the design process.

## 1. System Mission

The primary mission of the quadcopter is to provide a controlled, stable, and safe aerial platform capable of carrying a payload and performing basic aerial operations, including stationary hovering and trajectory following.

The system must provide reliable remote control while incorporating safety mechanisms to handle abnormal operating conditions, particularly radio communication loss.

## 2. User-Perspective Analysis

The user-perspective synoptic diagram illustrates the quadcopter as a service-providing system.

It identifies the external elements involved in its operation, including the user, the operating environment, and the payload, as well as the expected interactions between them.

![User-Perspective Synoptic Diagram](img/Schéma%20du%20point%20de%20vue%20utilisateur.jpeg)

## 3. Designer-Perspective Analysis

The designer-perspective analysis is represented by the Diagramme Pieuvre. It identifies the main functions and constraints that the quadcopter must satisfy through its interactions with its environment.

The identified constraints cover several aspects of the design:

- Safety: Emergency landing procedures and protection of onboard components.
- Performance and autonomy: Flight endurance, thrust-to-weight ratio, and low-battery warning.
- Ergonomics: Intuitive radio control and ease of operation.
- Aesthetics: Symmetrical design, visual consistency, and professional appearance.
- Wiring and integration: Organized, properly routed, and protected cables.
- Economics: Compliance with the allocated project budget.
- Visibility: Adequate visual identification during flight.

![Designer-Perspective Synoptic Diagram](img/Diagramme%20pieuvre.jpeg)

## 4. Functional Decomposition

The system's mission can be divided into the following functional groups:

| Functional Group      | Purpose                                                           |
| :-------------------- | :---------------------------------------------------------------- |
| Flight and propulsion | Generate the thrust required for takeoff, hovering, and movement. |
| Flight control        | Maintain stability and execute flight commands.                   |
| Communication         | Enable command exchange between the operator and the quadcopter.  |
| Power management      | Supply the energy required by onboard systems.                    |
| Safety and monitoring | Monitor operating conditions and handle abnormal situations.      |
| Mission support       | Enable payload transportation and aerial observation.             |

This decomposition provides a functional overview of the system without imposing specific hardware or software implementation choices.

## 5. Functional Constraints and Performance Targets

The following targets and constraints have been identified during the preliminary design phase.

| Category               | Requirement / Constraint                           | Target                                 |
| :--------------------- | :------------------------------------------------- | :------------------------------------- |
| Flight endurance       | Maintain continuous flight                         | 10–15 minutes (target to be finalized) |
| Propulsion             | Provide sufficient thrust relative to total weight | Thrust-to-weight ratio ≥ 2             |
| Safety                 | Handle radio communication loss                    | Emergency landing                      |
| Battery monitoring     | Warn the operator of low battery level             | Low-battery alert                      |
| Ergonomics             | Provide intuitive remote control                   | Ease of operation                      |
| Visibility             | Ensure visual identification during flight         | High-contrast design                   |
| Mechanical integration | Maintain organized and protected wiring            | Clean and secure installation          |
| Aesthetics             | Ensure visual symmetry and balanced appearance     | Consistent design                      |
| Economics              | Respect the available project budget               | Within allocated budget                |

Note: These values represent preliminary design targets. Their feasibility, final acceptance criteria, and compliance will be established during subsequent design and testing phases.
