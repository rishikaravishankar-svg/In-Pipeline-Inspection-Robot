# Spring-Based Wall-Pressed In-Pipe Inspection Robot

## Project Overview

This project presents the design and development of a spring-based wall-pressed in-pipe inspection robot for municipal water transmission pipelines with diameters ranging from **550 mm to 600 mm**. The robot is designed to navigate inside pipelines while maintaining continuous contact with the pipe wall using a passive spring-loaded expansion mechanism.

A three-arm configuration with a rocker-bogie wheel arrangement provides improved stability and adaptability on uneven pipe surfaces. The project focuses on the mechanical design, force analysis, spring design, structural validation, and practical feasibility of an economical pipeline inspection system.

---

## Abstract

Municipal water pipelines require regular inspection to detect corrosion, scaling, cracks, and other defects that reduce efficiency and increase maintenance costs. Conventional inspection methods are often expensive, require pipeline shutdown, or provide limited accessibility.

This project explores a compact in-pipe inspection robot that uses a spring-based wall-pressed mechanism to maintain traction while moving inside pipelines. A three-arm rocker-bogie configuration was designed to improve stability and adaptability on irregular pipe surfaces. The robot was modeled using CAD, followed by analytical calculations for force, torque, bending stress, and spring design. Structural validation was performed through finite element analysis (FEA) to ensure the mechanical components operate safely under loading conditions. The proposed design demonstrates a simple, low-cost, and reliable approach for future in-pipe inspection and maintenance applications.

---

## Motivation

Large municipal water pipelines gradually develop corrosion, mineral deposits, sediment accumulation, and internal damage that reduce water flow and increase maintenance costs. Existing inspection methods are often expensive and may require shutting down the pipeline.

The objective of this project was to design a compact inspection robot capable of moving through pipelines while maintaining sufficient traction using a passive spring-based mechanism. The design aims to provide a simple and economical solution for future pipeline inspection systems.

---

## Key Features

- Three-arm wall-pressed robot configuration
- Rocker-bogie suspension for improved surface adaptability
- Passive spring-loaded radial expansion mechanism
- Nine-wheel locomotion system
- Force and torque analysis for motor selection
- Spring design calculations
- Bending stress analysis of the robot arm
- Finite Element Analysis (FEA) for structural validation
- CAD-based mechanical design

---

## Design Methodology

The robot consists of a cylindrical body with three equally spaced arms positioned at **120°**. Each arm carries three wheels connected through a rocker-bogie mechanism, providing stable locomotion on uneven internal pipe surfaces.

Compression springs generate the outward radial force required to maintain continuous contact between the wheels and the pipe wall. The resulting normal force produces sufficient friction for movement while allowing the robot to adapt to small variations in pipe diameter.

The mechanical design was validated through analytical calculations and simulation before prototype development.

---

## Engineering Analysis

The project includes:

- Locomotion force calculations
- Motor torque estimation
- Rolling resistance analysis
- Inclined pipe analysis
- Robot arm bending stress calculations
- Compression spring design
- Spring stiffness calculations
- Finite Element Analysis (FEA) using SOLIDWORKS Simulation

The analytical calculations and simulation results confirmed that the robot structure operates within safe stress limits under the expected loading conditions.

---

## Software & Tools

- SolidWorks (CAD Design)
- SolidWorks Simulation (FEA)
- 3D Printing Software
- Engineering Design Calculations

---

## Hardware Components

- 3D printed structural components
- Compression springs
- DC geared motors
- Wheels
- Bearings
- Fasteners
- Central chassis

---

## Repository Structure

```
In-Pipe-Inspection-Robot/
│
├── README.md
├── cad/
├── images/
├── simulation/
└── docs/
```

---

## Project Images

### CAD Model

![CAD Model](images/cad-model.png)

### Orthographic View

![Orthographic View](images/orthographic-view.png)

### Exploded View

*(Optional)*

### FEA Results

*(Optional)*

---

## Applications

- Municipal water pipeline inspection
- Water transmission systems
- Industrial pipeline monitoring
- Pipeline maintenance research
- Educational robotics projects

---

## Future Scope

This project serves as a proof-of-concept for a spring-based in-pipe inspection robot. Future work will focus on experimentally evaluating the influence of spring compression force on wheel traction, stability, and locomotion performance.

Further improvements include:

- Practical analysis of spring stiffness under different pipe diameters
- Optimization of wheel contact force for improved traction
- Integration of onboard sensors and cameras
- Autonomous navigation and localization
- Real-time inspection and defect detection
- Active expansion mechanism for wider pipe size adaptability

---

## Author

**Rishika Ravishankar**

Mechatronics Engineering Student

Interested in Robotics, Mechanism Design, Mobile Robotics, and Autonomous Systems.
