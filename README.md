# Mechanical Throttle Pedal and Cable Assembly
### Formula Bharat 2027 – Mechanical Design Project

## 1. Project Overview

This project focuses on the preliminary design and CAD modelling of a **mechanical throttle actuation system** for a Formula Bharat race car.

The system uses a cable-operated mechanism to transfer the driver's accelerator pedal input to the engine's throttle mechanism. It consists of a pedal assembly, an inner cable wire, an outer cable housing, cable-end fittings, and an engine-side throttle lever mechanism.

The primary objective is to develop a simple, lightweight, modular, and mechanically reliable throttle actuation system that can be integrated into a Formula Student-style vehicle.

The engine is planned to be mounted behind the driver, so the cable system is designed to transmit the driver's input towards the rear of the vehicle.

**Design status:** Preliminary CAD design completed. Physical fabrication, detailed engineering calculations, and vehicle-level validation remain pending.

---
<img width="1911" height="1071" alt="image" src="https://github.com/user-attachments/assets/f6a93052-9fc2-448e-a80b-31805ae4449f" />


## 2. Working Principle

The system operates through mechanical cable actuation.

When the driver presses the accelerator pedal:

1. The pedal rotates around its pivot shaft.
2. The pedal arm pulls the inner cable wire through its attachment point.
3. The inner wire transmits the pulling force through the cable housing.
4. The cable-end stop transfers the force to the engine-side rag-tag clevis.
5. The clevis transfers the force through its mounting lug and connecting pin.
6. The connecting pin pulls the throttle lever.
7. The throttle lever rotates and actuates the engine's throttle mechanism.

When the driver releases the pedal, a suitable return mechanism must bring the throttle back to its idle position.

The cable housing provides a stationary reaction path for the inner wire, allowing the wire to transmit pulling force.

---

## 3. Main Components and Their Functions

### A. Accelerator Pedal Assembly

The pedal assembly is the driver's primary interface with the throttle system.

Its purpose is to convert the driver's foot movement into rotational movement that pulls the inner cable.

Main components include:

- **Base Plate:** Provides the mounting foundation for the pedal mechanism.
- **Pivot Support Brackets:** Hold the pivot shaft in position.
- **Pivot Shaft:** Provides the rotational axis for the pedal.
- **Rotating Hub:** Connects the pedal arm to the pivot arrangement.
- **Bushing:** Reduces friction between the rotating hub and pivot shaft.
- **Pedal Arm:** Transfers the driver's input to the cable.
- **Pedal Plate:** Provides the surface contacted by the driver's foot.
- **Cable Attachment Fitting:** Connects the pedal arm to the inner cable wire.

### B. Inner Cable Wire

The inner cable transmits tensile force from the pedal assembly to the engine-side mechanism.

Preliminary CAD specifications:

| Parameter | Specification |
|---|---|
| Nominal diameter | 1.5 mm |
| Intended construction | 7×7 stranded wire |
| Proposed material | Stainless steel |
| CAD length | 500 mm |

A cable-end stop is incorporated into the CAD model to prevent the wire from pulling through the cable-end fitting.

The actual cable termination will require a suitable engineered swaged or manufactured terminal.

### C. PTFE Inner Liner

The PTFE liner surrounds the inner wire and provides a low-friction sliding surface.

Preliminary CAD specifications:

| Parameter | Dimension |
|---|---:|
| Inner diameter | 1.6 mm |
| Outer diameter | 2.5 mm |
| Length | 480 mm |
| Material | PTFE |

Its purpose is to reduce friction between the moving cable wire and the outer housing.

### D. Outer Cable Sheath

The outer sheath surrounds the PTFE liner and provides structural support to the cable assembly.

Preliminary CAD specifications:

| Parameter | Dimension |
|---|---:|
| Inner diameter | 2.6 mm |
| Outer diameter | 5 mm |
| Length | 480 mm |

The SolidWorks model uses a simplified representation of the housing.

The actual component should be a suitable throttle-rated Bowden cable housing, with compression-resistant reinforcement and an appropriate protective outer jacket. A homogeneous plastic tube is not an equivalent replacement.

### E. Pedal-Side Cable Clevis

The pedal-side clevis retains the cable-end stop and connects the inner wire to the pedal arm.

It provides a mechanical interface between the cable and the rotating pedal mechanism.

### F. Engine-Side Rag-Tag Clevis

A separate rag-tag clevis was designed for the engine-side cable termination.

Its preliminary geometry includes:

| Parameter | Dimension |
|---|---:|
| Length | 10 mm |
| Width | 10 mm |
| Height | Approximately 6 mm |
| Cable-wire hole | 1.9 mm diameter |
| Rectangular opening | 5 × 6 mm |

The rectangular opening allows visual inspection of the cable stop as it enters and seats inside the clevis.

The cable stop is retained against the internal shoulder surrounding the wire exit.

### G. Mounting Lug

A mounting lug was incorporated into the engine-side clevis.

Its purpose is to provide a mechanical connection between the clevis and the throttle lever.

The lug uses a forked arrangement that accommodates the throttle lever between its two arms.

### H. Throttle Lever

The throttle lever converts the linear pulling force from the cable into rotational movement.

Preliminary CAD specifications:

| Parameter | Dimension |
|---|---:|
| Length | 50 mm |
| Width | 15 mm |
| Thickness | 4 mm |
| Pivot hole | 6 mm diameter |
| Cable connection hole | 6 mm diameter |
| Hole centre spacing | 36 mm |

The upper hole provides the pivot connection, while the lower hole connects to the engine-side clevis through the mounting lug and connecting pin.

These dimensions are preliminary and must be adapted to the actual engine throttle-body geometry.

### I. Throttle Lever Pivot Support

The pivot support holds the throttle lever and allows it to rotate.

Its main components are:

- Base plate
- Two triangular support plates
- Pivot shaft

The two support plates are arranged parallel to each other with a 5 mm internal gap.

This accommodates the 4 mm thick throttle lever, providing 0.5 mm nominal clearance on each side.

### J. Pivot Shaft

The throttle lever rotates around a stationary pivot shaft.

Preliminary CAD specifications:

| Parameter | Dimension |
|---|---:|
| Diameter | 6 mm |
| Length | 13 mm |
| Material | AISI 1020 steel |

The shaft passes through the two support plates and the throttle lever.

The current CAD model does not include a fully developed axial-retention arrangement.

---

## 4. How This Design Helps a Formula Car

### Mechanical Throttle Control

The system provides a direct mechanical connection between driver input and engine throttle actuation.

It does not require electronic throttle control or an electronic actuator.

### Lightweight and Simple Construction

The design uses relatively simple mechanical components such as plates, shafts, bushings, cable fittings, and a Bowden cable.

This can make fabrication, inspection, and maintenance more straightforward.

### Modular Design

The pedal assembly and engine-side mechanism are separate components connected through the cable.

This allows the pedal assembly and cable routing to be modified without necessarily redesigning the entire throttle mechanism.

### Flexible Packaging

A Bowden cable can be routed through the chassis to connect a front-mounted pedal assembly to a rear-mounted engine.

This is particularly useful when the engine and driver are located in different sections of the vehicle.

### Maintainability

The use of separate cable-end fittings and a removable connection between the engine-side clevis and throttle lever is intended to simplify disassembly and maintenance.

---

## 5. Design Limitations and Work Still Required

This project represents a preliminary CAD design, not a fully validated throttle system.

Several engineering considerations remain unresolved.

### A. Actual Engine Compatibility

The throttle lever has been designed using generic dimensions.

The actual 150 cc engine and throttle-body geometry have not yet been incorporated.

The following must be checked once the engine is available:

- Actual throttle-body lever geometry.
- Required throttle rotation.
- Cable attachment position.
- Cable travel required to achieve full throttle.
- Available mounting locations.
- Clearance around the engine.

The lever length and pivot location may need modification.

### B. Return Mechanism

A complete throttle return mechanism has not yet been incorporated into the current CAD assembly.

A reliable return arrangement is essential to ensure that the throttle returns to idle when the driver releases the accelerator.

The engine throttle body must also retain its required independent return-spring arrangement.

### C. Cable Housing Supports

The cable housing support brackets have not been modelled.

These will need to be fabricated and attached to suitable stationary chassis locations.

The outer housing must be properly secured so that cable movement produces relative movement of the inner wire rather than movement of the entire housing.

### D. Pivot Shaft Retention

The current 13 mm pivot shaft is flush with the outer faces of the support plates.

An appropriate axial-retention arrangement is still required to prevent the shaft from sliding out.

### E. Cable Termination

The CAD model represents the cable stop as an integrated feature.

In physical construction, the cable terminal must be manufactured using a suitable termination method compatible with the selected stranded wire.

Its pull-out resistance and fatigue performance must be verified.

### F. Material Selection

The materials currently assigned in SolidWorks are preliminary selections.

The actual materials must be selected based on:

- Tensile and shear strength.
- Fatigue resistance.
- Wear resistance.
- Corrosion resistance.
- Manufacturing availability.
- Operating environment.

### G. Structural and Mechanical Calculations

The design has not yet undergone complete engineering validation.

Further calculations should include:

- Cable tensile loading.
- Pedal-arm bending stress.
- Pivot shaft shear and bending stress.
- Pin shear and bearing stress.
- Mounting lug strength.
- Throttle lever stress.
- Bushing contact pressure and wear.
- Fatigue under repeated accelerator operation.

### H. Tolerances and Manufacturing

The current CAD dimensions are nominal dimensions.

Manufacturing tolerances, fits, clearances, pin retention, fastening methods, welding details, and assembly tolerances still need to be established.

### I. Safety and Competition Compliance

The complete throttle system must be checked against the applicable Formula Bharat 2027 technical and safety regulations.

Particular attention must be given to:

- Positive throttle return.
- Required independent return springs.
- Smooth and unrestricted throttle movement.
- Pedal travel limitation.
- Cable protection and routing.
- Clearance from hot engine and exhaust components.
- Secure mechanical connections.

No claim of competition compliance is made at this preliminary design stage.

---

## 6. Software and Tools

- **SolidWorks:** 3D part modelling and assembly design.
- **Mechanical Engineering Principles:** Preliminary mechanism design and component selection.
- **CAD Assembly:** Component positioning, mating, and movement checks.

---

## 7. Current Project Status

| Component / Task | Status |
|---|---|
| Accelerator pedal assembly | CAD completed |
| Pedal pivot and rotating hub | CAD completed |
| Pedal-side cable connection | CAD completed |
| Inner cable wire | CAD completed |
| PTFE liner | CAD completed |
| Outer cable sheath | CAD completed |
| Engine-side rag-tag clevis | CAD completed |
| Clevis mounting lug | CAD completed |
| Generic throttle lever | CAD completed |
| Throttle lever pivot support | CAD completed |
| Throttle lever pivot shaft | CAD completed |
| Engine-specific integration | Pending |
| Return mechanism | Pending |
| Cable housing supports | Pending |
| Pivot shaft retention | Pending |
| Engineering calculations | Pending |
| Physical fabrication and testing | Pending |

---

## 8. Future Improvements

The next development phase will focus on:

1. Integrating the actual engine and throttle-body geometry.
2. Finalising the throttle lever dimensions and cable travel.
3. Designing the throttle return mechanism.
4. Developing suitable cable housing supports and end fittings.
5. Finalising pin and shaft retention arrangements.
6. Performing structural and mechanical calculations.
7. Manufacturing a prototype.
8. Testing throttle response, return operation, cable friction, and durability.
9. Verifying compliance with Formula Bharat regulations.

---

## 9. Conclusion

This project demonstrates the preliminary mechanical design of a cable-operated throttle actuation system for a Formula Bharat race car.

The design explores the conversion of driver-applied pedal movement into engine throttle rotation through a combination of mechanical linkages, a Bowden cable, and a pivoting throttle lever.

The project also provides an opportunity to apply mechanical engineering concepts such as force transmission, rotational motion, shaft design, bearing interfaces, mechanical joints, and component integration.

Although the current design is still at the CAD development stage, it establishes a foundation for further engineering analysis, fabrication, and testing.

**The ultimate objective is to develop a mechanically reliable, lightweight, serviceable, and competition-compliant throttle actuation system.**

