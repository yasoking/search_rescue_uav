
# AeroRoute | Emergency Response UAV System

![TEKNOFEST](https://img.shields.io/badge/TEKNOFEST-2026-purple)
![UAV](https://img.shields.io/badge/UAV-Quadcopter-blue)
![SolidWorks](https://img.shields.io/badge/CAD-SOLIDWORKS-red)
![Status](https://img.shields.io/badge/Status-Proposal%20Stage-yellow)

## Project Overview

**AeroRoute** is a proposed unmanned aerial vehicle system developed for the TEKNOFEST 2026 competition.

The project explores using a quadcopter equipped with aerial imaging capabilities to support emergency response operations.

Its proposed purpose is to detect road conditions from an aerial perspective, identify traffic disruptions, and provide route recommendations for ambulances, police vehicles, and other emergency responders.

The system concept combines mechanical design, unmanned aerial systems, computer vision, and route optimization.

> **Development status:** This project remained at the competition proposal stage. The technical proposal did not advance beyond TEKNOFEST review, and no physical aircraft was manufactured or flight-tested.

---

## Project Objectives

- Develop a quadcopter platform concept for aerial road monitoring.
- Investigate the use of computer vision to identify traffic conditions.
- Explore AI-assisted emergency route recommendations.
- Consider the integration of mechanical, electrical, and onboard computing components.
- Document preliminary UAV engineering decisions.

## Proposed System Architecture

```mermaid
flowchart TD
    A[UAV Camera] --> B[Image Processing]
    B --> C[Road Condition Analysis]
    C --> D[Route Optimization]
    D --> E[Emergency Response Recommendation]
```

This diagram represents the proposed architecture rather than an implemented or tested software pipeline.

---

## Engineering Scope

### 1. Mechanical Design

The project scope included designing a quadcopter airframe using SOLIDWORKS.

Engineering considerations included:

- Airframe geometry and component placement
- Structural weight and stiffness
- Motor and propeller integration
- Payload mounting
- Mechanical and electronic component compatibility

### 2. Structural Analysis

The project documentation describes preliminary structural simulation work intended to assess stress and deformation under assumed loading conditions.

The repository does not currently contain usable simulation files or results, so numerical structural performance cannot be independently verified.

### 3. Electrical System Selection

The proposed electrical architecture considered:

- Electric propulsion components
- Battery and power distribution
- Flight controller integration
- Camera and onboard processing requirements
- Component mounting and packaging

### 4. Computer Vision Concept

The proposed aerial perception system would analyze camera imagery to help identify:

- Traffic congestion
- Road obstructions
- Potential route disruptions

Computer vision functionality was part of the proposed mission concept and was not demonstrated through an operational prototype.

### 5. Route Optimization Concept

The planned software system would use processed road-condition information to support route recommendations for emergency vehicles.

The intended objective was to help reduce emergency response delays.

No measured travel-time improvements or validated route optimization performance are claimed.

---

## Technical Stack

| Technology | Project Role |
|---|---|
| SOLIDWORKS | Quadcopter mechanical design |
| Structural Simulation | Preliminary engineering analysis |
| Computer Vision | Proposed road monitoring functionality |
| AI / Route Optimization | Proposed decision-support functionality |
| UAV Systems Engineering | Mechanical and electronic integration planning |

---

## Repository Structure

```text
search_rescue_uav/
├── cad/
├── docs/
├── images/
├── manufacturing/
├── simulations/
├── README.md
└── LICENSE
```

Several directories currently contain placeholder files. Supporting CAD models, reports, images, and simulation results may be added when available for publication.

---

## Competition Status

| Item | Status |
|---|---|
| TEKNOFEST 2026 proposal | Prepared |
| Advanced beyond technical review | No |
| Competition funding | Not received |
| Physical prototype | Not built |
| Flight testing | Not conducted |
| Autonomous road monitoring | Not deployed |
| Route optimization validation | Not completed |

---

## Engineering Experience

The project provided an opportunity to investigate a multidisciplinary UAV concept combining mechanical design, aerial sensing, and emergency response applications.

It highlights engineering problem formulation, system-level planning, technical documentation, and the integration challenges associated with UAV-based decision-support systems.

---

## Team

Developed as part of a university engineering team for TEKNOFEST 2026.

## Author

**Yaser Raslan**

Mechatronics Engineering | UAV Design | CAD | Robotics

[GitHub Profile](https://github.com/yasoking)

## License

See [LICENSE](LICENSE).
