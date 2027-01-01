# 🧸 Plushie Physics Lab — Cuddle Circuits
### An Interactive Electrical Engineering, Circuit Design & Conductive Textile Laboratory

[![Project](https://img.shields.io/badge/Project-Plushie%20Physics%20Lab-8B5CF6)](https://github.com/lucylow/plushie-physics-led-circuits-cuddle)
[![Domain](https://img.shields.io/badge/Engineering-Electrical%20%26%20Electronics-06B6D4)](https://github.com/lucylow/plushie-physics-led-circuits-cuddle)
[![Focus](https://img.shields.io/badge/Focus-Circuits%20%7C%20LEDs%20%7C%20Textiles-F97316)](https://github.com/lucylow/plushie-physics-led-circuits-cuddle)


![](https://github.com/lucylow/plushie-physics-led-circuits-cuddle/blob/main/0.png?raw=true)

![](https://github.com/lucylow/plushie-physics-led-circuits-cuddle/blob/main/%5Ckj.png?raw=true)

![](https://github.com/lucylow/plushie-physics-led-circuits-cuddle/blob/main/gfdgdfg.png?raw=true)

![](https://github.com/lucylow/plushie-physics-led-circuits-cuddle/blob/main/rewrewr.png?raw=true)


**Repository:** https://github.com/lucylow/plushie-physics-led-circuits-cuddle  
**Live experience:** https://plushie-physics-lab-cuddle.vercel.app/

---

## Project Description

Plushie Physics Lab is an interactive engineering education experience that introduces electrical engineering through circuit construction, conductive textiles, physical computing, LED systems, component selection, and electrical troubleshooting.

Learners adopt a plushie engineering partner, investigate an electrical problem, select components, design a circuit, construct conductive pathways, run experiments, diagnose faults, and improve their design.

The central engineering concept is simple:

**A plushie becomes an interactive electrical system.**

Instead of treating electronics as disconnected components on a traditional breadboard, the laboratory explores how electrical systems can be designed using flexible materials, conductive thread, wearable electronics, sensors, and embedded control systems.

The project connects five engineering disciplines:

- Electrical circuit theory.
- Electronic component engineering.
- Conductive textile engineering.
- Embedded systems and physical computing.
- Engineering experimentation and fault diagnosis.

The objective is to make the relationship between a circuit schematic, its electrical behavior, and its physical construction understandable through interactive experimentation.

> **Engineering documentation note:** This README defines the project's engineering concepts, reference circuit designs, educational models, and recommended simulation architecture. Reference hardware designs and software architecture are not claims that specific physical hardware, microcontrollers, or numerical simulation solvers have already been implemented in the repository.

---

# Table of Contents

| Section | Engineering topic |
|---|---|
| 01 | Project Overview |
| 02 | Electrical Engineering Learning Objectives |
| 03 | Fundamentals of Electrical Circuit Theory |
| 04 | System Architecture |
| 05 | Circuit Modeling and Component Architecture |
| 06 | LED Circuit Engineering |
| 07 | Series and Parallel Circuit Systems |
| 08 | Conductive Textile Engineering |
| 09 | Sensors and Input Electronics |
| 10 | Embedded Systems and Microcontroller Architecture |
| 11 | Electrical Power Management |
| 12 | Circuit Failure Analysis and Diagnostics |
| 13 | Electrical Simulation Engine |
| 14 | Interactive Engineering Laboratories |
| 15 | Scientific Instrumentation and Visualization |
| 16 | Application Data Architecture |
| 17 | Software Architecture and Development |
| 18 | Electrical Safety and Accessibility |
| 19 | Testing and Engineering Verification |
| 20 | Development Roadmap and Contributions |

---

# 01. 🎯 Project Overview

## 1.1 What Is Plushie Physics Lab?

Plushie Physics Lab is an interactive electronics laboratory built around the relationship between electrical engineering and soft materials.

Traditional circuit education frequently introduces components individually:

- Resistors.
- Capacitors.
- LEDs.
- Batteries.
- Switches.
- Transistors.
- Sensors.
- Conductive wires.

This project connects these concepts through a single engineering environment.

The learner is responsible for transforming an electrical problem into a working circuit.

For example, a plushie might need:

- An LED illumination system.
- A button-operated light.
- A pressure-sensitive response.
- A touch-activated circuit.
- A multicolor lighting system.
- An electronic feedback system.
- A battery-powered embedded controller.

Each task becomes an engineering problem involving circuit topology, component selection, current flow, resistance, power consumption, and physical construction.

## 1.2 The Engineering Workflow

```mermaid
flowchart TD
    A["Adopt a Plushie"] --> B["Investigate Electrical Problem"]
    B --> C["Identify Required Function"]
    C --> D["Select Electronic Components"]
    D --> E["Design Circuit Schematic"]
    E --> F["Construct Conductive Textile Paths"]
    F --> G["Run Circuit Simulation"]
    G --> H{"Electrical System Valid?"}
    H -->|Yes| I["Test Physical Connections"]
    H -->|No| J["Diagnose Electrical Fault"]
    J --> E
    I --> K["Activate Plushie Function"]
    K --> L["Evaluate Performance"]
    L --> M["Improve Circuit Design"]
```

## 1.3 Engineering Design Philosophy

The project uses an iterative engineering methodology.

**Problem identification → requirements → circuit design → construction → measurement → debugging → optimization.**

This mirrors real engineering development, where a working electrical system is not simply assembled once. It must be evaluated against electrical, physical, functional, and safety requirements.

## 1.4 Design Objectives

The laboratory aims to:

1. Teach voltage, current, resistance, and power.
2. Demonstrate electrical circuit topologies.
3. Explain how LEDs operate in current-limited circuits.
4. Introduce electronic components and their roles.
5. Demonstrate how conductive textiles behave as electrical pathways.
6. Explain contact resistance and electrical continuity.
7. Introduce sensor-controlled electronic systems.
8. Teach embedded-system input and output relationships.
9. Encourage systematic circuit troubleshooting.
10. Connect electrical engineering calculations with practical design decisions.

---

# 02. ⚡ Electrical Engineering Learning Objectives

The laboratory organizes learning into progressively more complex engineering challenges.

## 2.1 Foundational Electrical Engineering

The first learning stage introduces basic electrical quantities.

| Quantity | Symbol | Unit | Description |
|---|---|---|---|
| Voltage | V | Volt | Electrical potential difference |
| Current | I | Ampere | Rate of electrical charge flow |
| Resistance | R | Ohm | Opposition to current |
| Power | P | Watt | Rate of energy transfer |
| Energy | E | Joule | Electrical energy transferred |
| Capacitance | C | Farad | Ability to store electrical charge |

The learner should understand the difference between voltage and current.

Voltage describes the potential difference across two points. Current describes the movement of electrical charge through a conductive path.

Resistance influences the current produced by an applied voltage.

## 2.2 Ohm's Law

The foundational relationship is:

\[
V=IR
\]

Rearranging:

\[
I=\frac{V}{R}
\]

\[
R=\frac{V}{I}
\]

The laboratory can use this relationship to show how changing resistance affects current.

For example:

Given:

- Supply voltage: 5 V.
- Circuit resistance: 1,000 Ω.

\[
I=\frac{5}{1000}
\]

\[
I=0.005A=5mA
\]

The learner can experiment with different resistor values and observe the resulting current.

## 2.3 Electrical Power

Electrical power is:

\[
P=VI
\]

For a resistive component:

\[
P=I^2R
\]

Or:

\[
P=\frac{V^2}{R}
\]

These equations help learners understand why components have maximum electrical ratings.

A resistor is not selected only because it produces the desired current. It must also dissipate the resulting power without exceeding its rating.

## 2.4 Kirchhoff's Circuit Laws

Two principles are especially important for understanding interconnected circuits.

**Kirchhoff's Current Law (KCL):**

The sum of currents entering a node equals the sum leaving the node.

\[
\sum I_{\text{in}}=\sum I_{\text{out}}
\]

**Kirchhoff's Voltage Law (KVL):**

The algebraic sum of voltage changes around a closed loop equals zero.

\[
\sum V=0
\]

These principles form the foundation of circuit analysis.

## 2.5 Learning Progression

```mermaid
flowchart TD
    A["Level 1: Voltage and Current"] --> B["Level 2: Resistance and Ohm's Law"]
    B --> C["Level 3: LED Current Limiting"]
    C --> D["Level 4: Series Circuits"]
    D --> E["Level 5: Parallel Circuits"]
    E --> F["Level 6: Switches and Sensors"]
    F --> G["Level 7: Conductive Textiles"]
    G --> H["Level 8: Embedded Control"]
    H --> I["Level 9: Fault Diagnosis"]
    I --> J["Level 10: Complete Electrical System"]
```

Progression should reflect demonstrated understanding, not merely completion of an animation or button interaction.

---

# 03. 🔬 Fundamentals of Electrical Circuit Theory

## 3.1 Anatomy of a Basic Circuit

A complete electrical circuit requires:

1. An energy source.
2. A conductive path.
3. An electrical load.
4. A return path to the energy source.

A simple LED circuit is:

```text
             CURRENT FLOW
                  ───────>

       +V
        |
        |
    [ RESISTOR ]
        |
        |
       |>| LED
        |
        |
       GND
        |
        +----------------
```

The resistor limits current through the LED.

Without appropriate current limiting, an LED can be damaged by excessive forward current.

## 3.2 Open and Closed Circuits

An open circuit contains a discontinuity in the current path.

A closed circuit provides a complete conductive path.

```mermaid
flowchart TD
    A["Power Source"] --> B{"Connection Complete?"}
    B -->|Yes| C["Closed Circuit"]
    B -->|No| D["Open Circuit"]
    C --> E["Current Can Flow"]
    D --> F["No Sustained Load Current"]
```

Potential laboratory experiments:

- Disconnect a conductive stitch.
- Remove an LED.
- Open a switch.
- Break a connector.
- Introduce excessive path resistance.

The learner should observe the difference between a physically broken path and an electrically overloaded circuit.

## 3.3 Electrical Continuity

Continuity refers to whether an electrical path exists between two points.

For an ideal wire:

\[
R_{\text{wire}}\approx 0\ \Omega
\]

Real wires and conductive textiles have nonzero resistance.

A practical conductive path can be modeled as:

\[
R_{\text{path}}=
R_{\text{conductor}}+
R_{\text{contacts}}+
R_{\text{connectors}}
\]

This distinction becomes important when electrical pathways are constructed from conductive thread.

## 3.4 Resistance and Current Relationships

For a fixed voltage source:

- Increasing resistance decreases current.
- Decreasing resistance increases current.
- An open circuit produces approximately zero load current.
- A short circuit creates an unintended low-resistance path.

The laboratory should distinguish a valid low-resistance conductor from an unintended short between supply rails.

## 3.5 Circuit Concepts to Simulate

| Concept | Suggested experiment |
|---|---|
| Voltage | Change the supply voltage |
| Current | Observe the current through an LED |
| Resistance | Change a resistor value |
| Continuity | Disconnect one textile path |
| Polarity | Reverse LED orientation |
| Power | Compare component power dissipation |
| Short circuit | Join two supply rails incorrectly |
| Open circuit | Interrupt a conductive pathway |
| Voltage drop | Add resistance to a textile connection |

---

# 04. 🏗️ System Architecture

## 4.1 Overall Engineering Architecture

The experience can be organized into six distinct subsystems.

```mermaid
flowchart TB
    USER["Learner / Engineer"]

    subgraph UI["Interactive Laboratory Interface"]
        A["Plushie Selection"]
        B["Component Selection"]
        C["Circuit Design Canvas"]
        D["Textile Routing Interface"]
        E["Diagnostic Dashboard"]
    end

    subgraph ENGINE["Electrical Engineering Core"]
        F["Circuit Topology Model"]
        G["Electrical Rule Validator"]
        H["Circuit Simulation"]
        I["Fault Detection"]
    end

    subgraph PHYSICAL["Physical Computing Reference Model"]
        J["Microcontroller"]
        K["LED Outputs"]
        L["Sensors and Switches"]
        M["Conductive Textile Connections"]
    end

    subgraph LEARNING["Learning and Assessment"]
        N["Engineering Challenges"]
        O["Experiment Results"]
        P["Progress Tracking"]
    end

    USER --> UI
    A --> N
    B --> F
    C --> F
    D --> F
    F --> G
    G --> H
    H --> I
    I --> E
    H --> O
    N --> O
    O --> P

    J --- K
    J --- L
    K --- M
    L --- M
```

## 4.2 Separation of Responsibilities

The electrical engine should not depend directly on screen layout.

For example, the circuit simulator should be able to evaluate a circuit whether it is displayed as:

- A schematic.
- A component connection graph.
- A physical textile layout.
- A simplified electrical diagram.
- A numerical results dashboard.

This separation allows the same circuit model to power different visualizations.

## 4.3 Recommended Subsystem Boundaries

| Subsystem | Responsibility |
|---|---|
| Plushie system | Characters, challenges and engineering context |
| Component library | Electrical component definitions |
| Circuit graph | Nodes, connections and branches |
| Rule validator | Topology and electrical constraints |
| Simulator | Voltage, current and power calculations |
| Textile model | Physical routing and conductor resistance |
| Diagnostics | Fault identification |
| Learning engine | Explanations and progression |
| Persistence | Saving circuit experiments |

## 4.4 Engineering Data Flow

```mermaid
sequenceDiagram
    actor Learner
    participant UI as Circuit Designer
    participant Model as Circuit Model
    participant Validator as Rule Validator
    participant Solver as Electrical Engine
    participant Diagnostics as Diagnostics

    Learner->>UI: Add LED and resistor
    UI->>Model: Create components and connections
    Model->>Validator: Validate topology
    Validator-->>Model: Validation result
    Model->>Solver: Submit valid circuit
    Solver->>Solver: Calculate electrical values
    Solver->>Diagnostics: Send circuit results
    Diagnostics-->>UI: Explain faults or success
    UI-->>Learner: Display measurements
```

---

# 05. 🧩 Circuit Modeling and Component Architecture

## 5.1 Component-Based Circuit Design

Each electrical component should have a defined model.

A component model should describe its:

- Unique identifier.
- Component type.
- Electrical terminals.
- Relevant electrical parameters.
- Polarity.
- Voltage and current constraints.
- Physical representation.
- Educational description.

For example, a resistor has two terminals and a resistance value.

An LED has two electrical terminals, polarity, and forward electrical characteristics.

A switch can represent an open or closed connection.

## 5.2 Reference Component Library

| Component | Electrical properties | Engineering purpose |
|---|---|---|
| Battery | Voltage, internal resistance | Energy source |
| Resistor | Resistance, power rating | Current limiting |
| LED | Forward voltage, current rating, polarity | Light output |
| Switch | Open/closed state | Circuit control |
| Conductive thread | Resistance per length | Flexible conductor |
| Capacitor | Capacitance, voltage rating | Energy storage/filtering |
| Diode | Forward voltage, polarity | Directional conduction |
| Transistor | Switching characteristics | Load control |
| Photoresistor | Light-dependent resistance | Light sensing |
| Thermistor | Temperature-dependent resistance | Temperature sensing |
| Push button | Contact state | User input |
| Microcontroller | Logic levels, I/O limits | Embedded control |

These definitions provide a reference component library; actual available components should be mapped to documented datasheet specifications.

## 5.3 Component Terminals and Electrical Nodes

A circuit can be represented as a graph.

- Components are electrical elements.
- Terminals are component connection points.
- Nodes connect multiple terminals.
- Branches contain one or more circuit elements.
- Loops represent closed electrical paths.

```mermaid
flowchart LR
    V["Supply Node +V"]
    R["Resistor"]
    LED["LED"]
    G["Ground Node"]

    V --> R
    R --> LED
    LED --> G

    style V stroke-width:3px
    style G stroke-width:3px
```

## 5.4 Suggested Component Data Model

The following JSON is a reference schema example, not a claim about the repository's current internal data structures.

```json
{
  "id": "led-red-001",
  "type": "led",
  "name": "Red LED",
  "terminals": [
    {
      "id": "anode",
      "polarity": "positive"
    },
    {
      "id": "cathode",
      "polarity": "negative"
    }
  ],
  "parameters": {
    "forwardVoltage": 2.0,
    "targetCurrentMilliAmps": 5,
    "maxContinuousCurrentMilliAmps": 10
  },
  "constraints": {
    "requiresCurrentLimiting": true,
    "reversePolaritySensitive": true
  }
}
```

The actual electrical ratings must be retrieved from the selected LED's datasheet rather than treated as universal specifications.

## 5.5 Circuit Connection Model

A circuit should be represented as connected nodes rather than relying exclusively on screen coordinates.

Example:

```json
{
  "circuitId": "plushie-heart-light",
  "supply": {
    "voltage": 3.3
  },
  "components": [
    {
      "id": "r1",
      "type": "resistor",
      "resistanceOhms": 270
    },
    {
      "id": "d1",
      "type": "led",
      "forwardVoltage": 2.0
    }
  ],
  "connections": [
    {
      "from": "supply.positive",
      "to": "r1.terminalA"
    },
    {
      "from": "r1.terminalB",
      "to": "d1.anode"
    },
    {
      "from": "d1.cathode",
      "to": "supply.ground"
    }
  ]
}
```

The circuit graph should be the source of truth for simulation. The visual canvas should be a rendering of that model.

---

# 06. 💡 LED Circuit Engineering

LEDs are a central component category for the laboratory.

They introduce practical engineering concepts involving semiconductor devices, forward voltage, polarity, current limiting, power dissipation, and circuit configuration.

## 6.1 How an LED Works

LED stands for Light Emitting Diode.

An LED produces light when current flows in the forward direction through its semiconductor junction.

The LED has two terminals:

- Anode: positive side under forward-bias operation.
- Cathode: negative side under forward-bias operation.

An LED must be connected with correct polarity.

A reversed LED generally blocks forward current in an ordinary low-voltage circuit.

## 6.2 Standard LED Circuit

```mermaid
flowchart LR
    BAT["DC Supply +"]
    RES["Current Limiting Resistor"]
    DIODE["LED"]
    GND["DC Supply - / GND"]

    BAT --> RES
    RES --> DIODE
    DIODE --> GND
```

The resistor limits LED current.

The LED forward voltage depends on its type, colour, current, and temperature.

## 6.3 LED Current Calculation

For a simple series resistor and LED:

\[
R=\frac{V_S-V_F}{I_{LED}}
\]

Where:

- \(R\): current-limiting resistance.
- \(V_S\): supply voltage.
- \(V_F\): LED forward voltage.
- \(I_{LED}\): target LED current.

### Example: 3.3 V Supply

Assume:

- Supply voltage: 3.3 V.
- Red LED forward voltage: approximately 2.0 V.
- Target current: 5 mA.

\[
R=\frac{3.3-2.0}{0.005}
\]

\[
R=260\ \Omega
\]

A standard 270 Ω resistor is a reasonable nominal selection for this illustrative example.

Actual current:

\[
I=\frac{3.3-2.0}{270}
\]

\[
I=0.00481A
\]

\[
I\approx4.81mA
\]

The electrical power dissipated by the resistor is:

\[
P=I^2R
\]

\[
P\approx0.00625W
\]

The selected resistor must have a suitable power rating and tolerance.

## 6.4 Example: 5 V LED Circuit

Assume:

- Supply voltage: 5 V.
- LED forward voltage: 2 V.
- Desired current: 5 mA.

\[
R=\frac{5-2}{0.005}
\]

\[
R=600\ \Omega
\]

A 620 Ω resistor provides a nominal current of:

\[
I=\frac{5-2}{620}
\]

\[
I\approx4.84mA
\]

## 6.5 Resistor Selection Engineering Process

```mermaid
flowchart TD
    A["Identify LED Type"] --> B["Read LED Datasheet"]
    B --> C["Determine Supply Voltage"]
    C --> D["Determine Forward Voltage"]
    D --> E["Choose Target Current"]
    E --> F["Calculate Resistance"]
    F --> G["Select Standard Resistor"]
    G --> H["Calculate Actual Current"]
    H --> I["Verify Resistor Power"]
    I --> J{"Within Component Ratings?"}
    J -->|Yes| K["Accept Circuit Design"]
    J -->|No| L["Recalculate"]
    L --> F
```

## 6.6 Multiple LED Systems

Multiple LEDs introduce different circuit design decisions.

One resistor shared across several parallel LEDs can cause uneven current distribution. The recommended introductory configuration is a separate current-limiting resistor for each parallel LED branch.

```text
             +V
              |
        ------+------
        |     |     |
      [R1]  [R2]  [R3]
        |     |     |
       LED1  LED2  LED3
        |     |     |
        ------+------
              |
             GND
```

Each branch is independently current-limited.

## 6.7 LED Engineering Challenges

Suggested interactive challenges:

| Challenge | Engineering concept |
|---|---|
| Make the heart glow | Basic LED circuit |
| Fix a dark LED | Polarity |
| Prevent excessive current | Resistor calculation |
| Illuminate two locations | Parallel branches |
| Reduce battery consumption | Current optimization |
| Diagnose uneven brightness | Branch current distribution |
| Build a colour sequence | Output control |

---

# 07. 🔀 Series and Parallel Circuit Systems

Understanding the difference between series and parallel circuits is essential for designing reliable electrical systems.

## 7.1 Series Circuits

Components connected in series share the same current.

```mermaid
flowchart LR
    S["Supply"]
    R1["R1"]
    R2["R2"]
    D["LED"]
    G["Ground"]

    S --> R1 --> R2 --> D --> G
```

Total resistance:

\[
R_T=R_1+R_2+\cdots+R_n
\]

For a simple series circuit:

\[
I=\frac{V_S}{R_T}
\]

The supply voltage is divided among the components.

If one component creates an open circuit, current through the series path stops.

## 7.2 Parallel Circuits

Components in parallel share the same voltage across their respective branches.

```mermaid
flowchart TD
    A["Positive Supply"] --> B["Branch 1: R1 + LED1"]
    A --> C["Branch 2: R2 + LED2"]
    A --> D["Branch 3: R3 + LED3"]

    B --> E["Ground"]
    C --> E
    D --> E
```

For resistors in parallel:

\[
\frac{1}{R_T}=
\frac{1}{R_1}+
\frac{1}{R_2}+\cdots
\]

Each LED branch should have its own current-limiting resistor.

## 7.3 Series Versus Parallel Comparison

| Property | Series | Parallel |
|---|---|---|
| Current | Same through each element | Divides between branches |
| Voltage | Divided between elements | Same across branches |
| Branch failure | Can interrupt whole path | Other branches may continue |
| Total resistance | Increases when resistance is added | Decreases when another parallel branch is added |
| Independent control | Limited | Easier to implement |
| Typical teaching use | Voltage division | Branch current |

## 7.4 Plushie Application

A plushie with separate lighting zones could use parallel branches.

For example:

- Eye LEDs.
- Chest LED.
- Ear LEDs.
- Decorative lighting.

Each branch should be sized and current-limited independently.

## 7.5 Engineering Challenge: One Light Goes Out

The learner is presented with a plushie that has three LED zones.

One branch has an open connection.

The challenge is to determine whether the remaining branches should still function.

The simulation should distinguish:

- Failure of an entire series supply path.
- Failure of one independent parallel branch.
- A common supply failure.
- A short circuit across the power rails.

---

# 08. 🧵 Conductive Textile Engineering

This is one of the project's defining engineering dimensions.

Traditional wiring uses insulated copper conductors, PCB traces, or breadboard connections.

Conductive textile systems introduce flexible electrical pathways that can be integrated into fabric.

## 8.1 What Is Conductive Thread?

Conductive thread is a flexible textile material designed to conduct electrical current.

It can be stitched through fabric to create electrical connections between components.

Its performance depends on:

- Material composition.
- Thread construction.
- Length.
- Cross-sectional structure.
- Stitch density.
- Mechanical tension.
- Connection quality.
- Environmental exposure.
- Repeated bending and movement.

Conductive thread is not electrically identical to ideal copper wire.

Its resistance may be significantly higher and may vary between manufacturers and products.

## 8.2 Physical Textile Circuit Architecture

```mermaid
flowchart TB
    subgraph TEXTILE["Plushie Fabric Layer"]
        A["Battery Module"]
        B["Conductive Stitch Path A"]
        C["LED Module"]
        D["Conductive Stitch Path B"]
        E["Return Connection"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> A

    style TEXTILE stroke-width:2px
```

## 8.3 Textile Resistance

A simplified conductor resistance model is:

\[
R=\rho\frac{L}{A}
\]

Where:

- \(R\): conductor resistance.
- \(\rho\): effective resistivity.
- \(L\): conductor length.
- \(A\): effective cross-sectional area.

For conductive textiles, the effective values should be measured rather than assumed from a generic metal-wire model.

The laboratory should allow the learner to change path length and observe the effect of additional resistance.

## 8.4 Contact Resistance

Electrical connections between conductive thread and electronic components can introduce additional resistance.

A complete textile path can be modeled as:

\[
R_{\text{total}}=
R_{\text{thread}}+
R_{\text{contact1}}+
R_{\text{contact2}}+
R_{\text{connector}}
\]

This means a circuit may fail even when the thread itself is conductive.

Possible problems include:

- Loose component attachment.
- Broken conductive stitches.
- Oxidized contact surfaces.
- Insufficient mechanical contact.
- Thread damage from repeated movement.

## 8.5 Textile Routing Design

A circuit route should be planned before stitching.

```text
               PLUSHIE FRONT PANEL

              +------------------+
              |                  |
              |      LED         |
              |       *          |
              |       |          |
              |   Conductive     |
              |     Thread       |
              |       |          |
              |       |          |
              |    Battery       |
              |     Module       |
              |                  |
              +------------------+
```

The electrical return path must also be present.

A route that only connects the positive supply to an LED is incomplete.

## 8.6 Textile Routing Considerations

| Design issue | Engineering consideration |
|---|---|
| Path length | Longer conductors increase resistance |
| Stitch spacing | Can affect mechanical reliability |
| Crossing paths | Prevent unintended electrical contact |
| Tension | Excessive tension can damage textile or connections |
| Bending | Repeated flexing can create intermittent faults |
| Fabric selection | Changes the mechanical construction |
| Contact points | Need reliable electrical connections |
| Insulation | Prevents unintended connection between paths |

## 8.7 Textile-Circuit Design Rules

1. Plan the supply and return paths.
2. Keep electrically separate routes from touching.
3. Avoid unsupported component leads.
4. Provide mechanical strain relief.
5. Avoid sharp bends and excessive thread tension.
6. Measure the completed route.
7. Test continuity before applying power.
8. Measure voltage drop under load.
9. Re-test after mechanical movement.
10. Keep removable electronics accessible for inspection.

## 8.8 Conductive Textile Engineering Experiments

**Experiment A — Path Length**

Create two conductive paths with different lengths.

Measure or model their resistance.

Observe how the voltage available to the LED changes.

**Experiment B — Contact Quality**

Introduce a higher-resistance contact.

Compare the electrical behavior before and after.

**Experiment C — Mechanical Flexing**

Compare a stable connection with an intermittent connection.

Teach the difference between a permanently open circuit and an intermittent electrical fault.

**Experiment D — Route Optimization**

Compare two physical routes connecting the same components.

Evaluate length, crossing risks, mechanical protection, and accessibility.

---

# 09. 📡 Sensors and Input Electronics

Sensors extend the laboratory beyond simple illumination.

They allow an electrical system to respond to its surroundings.

## 9.1 Sensor Architecture

A typical sensor system contains:

1. A physical input.
2. A sensing element.
3. An electrical signal.
4. An input-conditioning circuit where required.
5. A controller.
6. An output device.

```mermaid
flowchart LR
    A["Physical Interaction"] --> B["Sensor"]
    B --> C["Electrical Signal"]
    C --> D["Input Circuit"]
    D --> E["Microcontroller"]
    E --> F["Output Driver"]
    F --> G["LED / Light Response"]
```

## 9.2 Push-Button Input

A push button can be used to activate an LED.

A typical microcontroller input uses a pull-up resistor.

```text
           VCC
            |
          [10kΩ]
            |
            +---------- MCU INPUT
            |
         [ BUTTON ]
            |
           GND
```

When the button is released, the input is pulled HIGH.

When pressed, the input is connected to ground and reads LOW.

The controller must be programmed to interpret the active-low signal correctly.

## 9.3 Light Sensor

A photoresistor changes resistance based on incident light.

A voltage divider converts resistance changes into a voltage signal.

```text
             VCC
              |
         [ Photoresistor ]
              |
              +-------- ADC INPUT
              |
            [10kΩ]
              |
             GND
```

The output voltage is:

\[
V_{\text{out}}=
V_{CC}\frac{R_{\text{fixed}}}
{R_{\text{photo}}+R_{\text{fixed}}}
\]

The direction of the voltage change depends on the divider arrangement.

## 9.4 Temperature Sensor

A thermistor can be used to introduce temperature-dependent resistance.

The learner can investigate:

- Resistance changes.
- Voltage-divider measurements.
- Analog-to-digital conversion.
- Threshold detection.
- Temperature response.

A thermistor's actual resistance-temperature relationship depends on its type and manufacturer specifications.

## 9.5 Capacitive Touch

A capacitive sensing system can detect changes in capacitance caused by touch or proximity.

In a plushie application, this could introduce a touch-sensitive interaction.

The laboratory should explain that capacitive sensing depends on electrode geometry, environmental conditions, controller design, and the sensing method.

## 9.6 Sensor-to-Action Mapping

| Input | Measured quantity | Potential action |
|---|---|---|
| Push button | Digital state | Turn on LED |
| Photoresistor | Resistance / voltage | Adjust brightness |
| Thermistor | Temperature-dependent resistance | Change indicator |
| Touch sensor | Capacitance change | Activate response |
| Pressure sensor | Pressure-dependent signal | Trigger lighting |
| Tilt sensor | Orientation or movement state | Change behaviour |

Sensor activities should demonstrate actual electrical signal relationships instead of simply playing unrelated animations.

---

# 10. 🤖 Embedded Systems and Microcontroller Architecture

## 10.1 What Is an Embedded System?

An embedded system is a computing system designed to perform a particular function within a larger device.

In a physical plushie circuit, the embedded system could monitor inputs and control outputs.

A microcontroller may manage:

- LED illumination.
- Button inputs.
- Sensor measurements.
- Timing.
- Lighting patterns.
- State transitions.
- Power-saving behaviour.

## 10.2 Reference Microcontroller Architecture

```mermaid
flowchart TB
    subgraph INPUTS["Inputs"]
        A["Push Button"]
        B["Touch Sensor"]
        C["Light Sensor"]
        D["Temperature Sensor"]
    end

    subgraph MCU["Microcontroller"]
        E["GPIO"]
        F["ADC"]
        G["Control Logic"]
        H["PWM"]
    end

    subgraph OUTPUTS["Outputs"]
        I["LED Driver"]
        J["Status LED"]
        K["Light Pattern"]
    end

    A --> E
    B --> E
    C --> F
    D --> F

    E --> G
    F --> G
    G --> H
    H --> I
    I --> J
    I --> K
```

This is a proposed reference architecture rather than an assertion that the repository currently communicates with physical microcontroller hardware.

## 10.3 GPIO Concepts

General-purpose input/output pins can be configured as either:

- Digital inputs.
- Digital outputs.

A digital input reads a logic state.

A digital output drives an electrical signal subject to the microcontroller's specified electrical limits.

The laboratory should explain the distinction between a signal pin and a power-output stage.

A GPIO pin should not automatically be treated as a suitable power supply for an external load.

## 10.4 PWM and LED Brightness

Pulse-width modulation (PWM) controls the average power delivered to a load by switching a signal on and off.

Duty cycle:

\[
D=\frac{t_{\text{ON}}}{T}\times100\%
\]

Where:

- \(t_{\text{ON}}\): time spent at the active level.
- \(T\): total period.

For example, a 25% duty cycle means the signal is active for one quarter of its period.

For an LED, PWM can be used for brightness control when implemented with an appropriate current-limited output circuit.

## 10.5 Output Driver Architecture

For loads that exceed the microcontroller's safe output capability, a suitable external driver is required.

A common low-side switching reference design uses a logic-level N-channel MOSFET.

```text
                LOAD SUPPLY
                    |
                  [ LED
                   LOAD ]
                    |
                    |
                 DRAIN
                    |
                 MOSFET
                    |
                 SOURCE
                    |
                   GND

MCU GPIO --[Gate Resistor]-- GATE
                                |
                              [100kΩ]
                                |
                               GND
```

The gate pulldown keeps the MOSFET off when the controller is not actively driving it.

Actual MOSFET selection must consider gate-drive voltage, load current, thermal limits, and switching requirements.

If an inductive load is introduced, appropriate transient suppression must be designed into the circuit.

## 10.6 Embedded Software State Model

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> InputDetected: Touch or Button
    InputDetected --> ValidateInput
    ValidateInput --> OutputActive: Valid Signal
    ValidateInput --> Idle: Invalid Signal
    OutputActive --> Timing
    Timing --> OutputActive: Pattern Continues
    Timing --> Idle: Timeout
    OutputActive --> Fault: Electrical Fault
    Fault --> Recovery
    Recovery --> Idle: Fault Cleared
```

This model can be used to teach control logic independently of a particular microcontroller platform.

---

# 11. 🔋 Electrical Power Management

Power design is essential because a circuit must operate within the voltage, current, energy, and thermal limits of its components.

## 11.1 Power System Architecture

```mermaid
flowchart TD
    A["Low-Voltage DC Source"] --> B["Protection and Power Input"]
    B --> C["Power Distribution"]
    C --> D["Microcontroller"]
    C --> E["LED Branches"]
    C --> F["Sensor Circuits"]
    D --> G["Control Signals"]
    G --> E
    G --> F
```

The system should have a defined voltage reference and common electrical ground where required.

## 11.2 Current Budget

Total system current can be estimated by summing the individual branch currents.

\[
I_{\text{total}}=
I_{\text{controller}}+
I_{\text{LEDs}}+
I_{\text{sensors}}+
I_{\text{other loads}}
\]

For example, a design with three independently current-limited LEDs, each using approximately 5 mA, has an LED load current of:

\[
I_{\text{LED total}}=3\times5mA
\]

\[
I_{\text{LED total}}=15mA
\]

The controller and other electronics must be included in the overall power budget.

## 11.3 Battery Runtime Estimation

A simplified runtime estimate is:

\[
t\approx\frac{C_{\text{effective}}}{I_{\text{average}}}
\]

Where:

- \(t\): approximate operating time in hours.
- \(C_{\text{effective}}\): usable battery capacity in mAh.
- \(I_{\text{average}}\): average system current in mA.

For example, a hypothetical usable capacity of 500 mAh and an average load of 20 mA gives:

\[
t\approx\frac{500}{20}=25\text{ hours}
\]

This is an idealized estimate. Actual operating time is affected by battery chemistry, discharge conditions, regulator losses, temperature, cell age, load profile, and cutoff voltage.

## 11.4 Low-Power Engineering

Potential optimizations:

- Reduce unnecessary LED current.
- Use efficient components.
- Turn off unused outputs.
- Use sleep modes where appropriate.
- Reduce unnecessary sensor sampling.
- Apply duty-cycled illumination.
- Measure actual average operating current.
- Avoid inefficient power conversion.

## 11.5 Power Budget Table

| Subsystem | Design parameter | Verification |
|---|---|---|
| Battery | Voltage and usable capacity | Measure loaded voltage |
| Microcontroller | Supply and operating current | Datasheet and measurement |
| LEDs | Branch current | Current measurement |
| Sensors | Operating voltage/current | Datasheet |
| Regulator | Efficiency and thermal limits | Power calculation |
| Textile paths | Resistance and voltage drop | Continuity and voltage tests |

---

# 12. 🛠️ Circuit Failure Analysis and Diagnostics

A major learning objective is to understand that engineering involves identifying and correcting faults.

The laboratory should encourage diagnostic reasoning rather than simply announcing that a circuit is wrong.

## 12.1 Fault Classification

| Fault | Electrical effect | Possible symptom |
|---|---|---|
| Open circuit | Interrupted current path | LED does not illuminate |
| Short circuit | Unintended low-resistance path | Excessive current |
| Reversed LED | Incorrect polarity | LED does not conduct normally |
| Missing resistor | Uncontrolled LED current | Potential LED damage |
| Excessive resistance | Reduced branch current | Dim LED |
| Loose connection | Intermittent continuity | Flickering |
| Depleted battery | Reduced source voltage | Weak or failed output |
| Incorrect ground | Missing return reference | Unstable or nonfunctional circuit |
| Sensor wiring fault | Incorrect input signal | Unexpected response |
| Overloaded GPIO | Excessive pin current | Unreliable operation or damage |

## 12.2 Fault Diagnosis Process

```mermaid
flowchart TD
    A["Observe Circuit Behaviour"] --> B["Check Power Source"]
    B --> C["Inspect Positive and Ground Rails"]
    C --> D["Check Circuit Continuity"]
    D --> E["Verify Component Polarity"]
    E --> F["Measure Voltage Drops"]
    F --> G["Measure Branch Current"]
    G --> H["Compare With Expected Values"]
    H --> I{"Fault Identified?"}
    I -->|Yes| J["Correct Design"]
    I -->|No| K["Inspect Component Ratings and Connections"]
    K --> H
    J --> L["Repeat Electrical Test"]
```

## 12.3 Engineering Troubleshooting Scenarios

### Scenario A: LED Does Not Illuminate

Potential causes:

- Open circuit.
- Reversed LED.
- Missing supply.
- Incorrect resistor placement.
- Broken conductive thread.
- Poor component contact.

The learner should investigate each possible cause systematically.

### Scenario B: LED Is Too Dim

Potential causes:

- Excessive series resistance.
- Large textile-path resistance.
- Low supply voltage.
- Poor connections.
- Incorrect LED specification.

The learner should calculate expected branch current before changing components.

### Scenario C: LED Flickers During Movement

Potential causes:

- Intermittent stitching.
- Unreliable component contacts.
- Conductive material fatigue.
- Mechanical strain on the electrical connection.

The learner should compare electrical measurements while the circuit is stationary and during controlled movement.

### Scenario D: Excessive Current

Potential causes:

- Missing current-limiting resistance.
- Incorrect resistor value.
- Short circuit.
- Incorrect component connection.

The system should flag potentially unsafe designs before simulated activation.

## 12.4 Diagnostic Output Structure

An engineering diagnostic should explain:

1. What was detected.
2. Which circuit element is involved.
3. Which electrical rule was violated.
4. Why the observed behaviour occurs.
5. Which measurement could verify the fault.
6. What design change could correct it.

Example:

```json
{
  "faultCode": "LED_CURRENT_LIMITING_MISSING",
  "severity": "critical",
  "componentId": "led-red-001",
  "observation": "LED branch has no current-limiting element.",
  "engineeringReason": "The LED branch has not established a safe current-limiting resistance.",
  "recommendedAction": "Calculate and add an appropriate series resistor.",
  "requiresRetest": true
}
```

---

# 13. 🧮 Electrical Simulation Engine

The electrical simulation engine is the engineering core of the experience.

It should transform a learner's component arrangement into a model that can be evaluated using electrical equations.

## 13.1 Simulation Pipeline

```mermaid
flowchart TD
    A["Circuit Canvas"] --> B["Build Electrical Graph"]
    B --> C["Identify Electrical Nodes"]
    C --> D["Validate Component Connections"]
    D --> E{"Topology Valid?"}
    E -->|No| F["Return Structural Error"]
    E -->|Yes| G["Build Circuit Equations"]
    G --> H["Solve Electrical Network"]
    H --> I["Calculate Branch Currents"]
    I --> J["Calculate Voltage Drops"]
    J --> K["Calculate Power"]
    K --> L["Check Component Ratings"]
    L --> M["Generate Results"]
    M --> N["Visualize Circuit Behaviour"]
```

## 13.2 Electrical Graph Representation

A simulated circuit consists of:

- Nodes.
- Components.
- Connections.
- Source definitions.
- Reference ground.
- Component models.

Every connection should have a stable identifier.

Visual coordinates should not determine whether two electrical connections are electrically equivalent. Explicit graph connections should.

## 13.3 Nodal Analysis

For a network of linear resistors and current sources, nodal analysis can construct a conductance matrix.

\[
G\mathbf{V}=\mathbf{I}
\]

Where:

- \(G\): conductance matrix.
- \(\mathbf{V}\): unknown node voltages.
- \(\mathbf{I}\): current injection vector.

Conductance is:

\[
g=\frac{1}{R}
\]

The solver determines node voltages relative to the selected reference node.

Branch current can then be calculated using:

\[
I=\frac{V_1-V_2}{R}
\]

## 13.4 LED Simulation Model

An LED is nonlinear.

For an introductory educational simulation, a simplified forward-voltage model may be used:

\[
I_{LED}\approx
\frac{V_S-V_F}{R}
\]

When the available voltage is insufficient to forward-bias the LED in the simplified model, the simulated branch current can be treated as approximately zero.

This approximation is useful for teaching, but it is not a complete semiconductor device model.

A more advanced implementation could use a piecewise approximation or a diode-equation model.

## 13.5 Electrical Rule Validation

The simulator should check:

- Whether a supply exists.
- Whether the electrical circuit has a return path.
- Whether component terminals are connected correctly.
- Whether the LED has the correct polarity.
- Whether the LED is current-limited.
- Whether power ratings are exceeded.
- Whether supply rails are unintentionally shorted.
- Whether the circuit contains unreachable components.
- Whether the selected power source is compatible with component requirements.

## 13.6 Simulation Output

An evaluated circuit can return:

```json
{
  "circuitId": "plushie-heart-light",
  "status": "valid",
  "measurements": {
    "supplyVoltage": 3.3,
    "ledForwardVoltage": 2.0,
    "branchCurrentMilliAmps": 4.81,
    "resistorOhms": 270,
    "resistorPowerMilliWatts": 6.25
  },
  "validation": {
    "topologyValid": true,
    "ledPolarityValid": true,
    "currentLimited": true
  }
}
```

This is an illustrative result generated from the calculation above, not a live measurement of physical hardware.

## 13.7 Simulator Accuracy Levels

The project can distinguish different simulation levels.

| Level | Capability |
|---|---|
| Level 1 | Basic circuit completeness |
| Level 2 | Ohm's law and resistor calculations |
| Level 3 | Series and parallel networks |
| Level 4 | LED forward-voltage model |
| Level 5 | Branch current and voltage visualization |
| Level 6 | Conductive textile path resistance |
| Level 7 | Sensor voltage-divider models |
| Level 8 | Dynamic input/output behaviour |
| Level 9 | Advanced semiconductor models |

Educational approximations should be visibly distinguished from measurements and hardware-accurate simulations.

## 13.8 Simulator Design Principles

1. Use deterministic calculations for fixed circuit inputs.
2. Separate electrical models from user-interface components.
3. Keep component parameters explicit.
4. Explain calculation results.
5. Validate inputs before solving.
6. Handle invalid and disconnected circuits.
7. Avoid treating every failure as a generic error.
8. Include unit-aware calculations.
9. Preserve a record of circuit revisions.
10. Provide repeatable simulation tests.

---

# 14. 🧪 Interactive Engineering Laboratories

The laboratory experience should connect specific engineering objectives with interactive experiments.

## 14.1 Laboratory 1 — Build Your First Circuit

**Objective:** Create a complete low-voltage DC circuit.

Components:

- DC supply.
- Resistor.
- LED.
- Return connection.

Learning outcomes:

- Identify voltage source.
- Identify current path.
- Understand LED polarity.
- Understand current limiting.
- Calculate expected branch current.

## 14.2 Laboratory 2 — The Resistance Challenge

**Objective:** Understand how resistor values change current.

Experiment:

1. Select a supply voltage.
2. Choose an LED.
3. Change resistor values.
4. Calculate expected current.
5. Compare current values.
6. Determine which resistor satisfies the selected operating limits.

## 14.3 Laboratory 3 — Series Versus Parallel

**Objective:** Build and compare two electrical topologies.

Experiments:

- Add multiple loads in series.
- Add separate branches in parallel.
- Interrupt one branch.
- Compare branch behaviour.
- Calculate equivalent resistance.

## 14.4 Laboratory 4 — Conductive Stitch Engineering

**Objective:** Design an electrical pathway using conductive thread.

Experiments:

- Create a route.
- Add path length.
- Introduce contact resistance.
- Test continuity.
- Compare voltage drops.
- Diagnose a broken stitch.

## 14.5 Laboratory 5 — Sensor-Controlled Plushie

**Objective:** Create an input-controlled lighting system.

Example:

```mermaid
flowchart LR
    A["Button Input"] --> B["Microcontroller"]
    B --> C["Control Logic"]
    C --> D["LED Driver"]
    D --> E["LED Output"]
```

Learning outcomes:

- Digital input.
- Pull-up resistor.
- Input state detection.
- Output control.
- Basic embedded-system logic.

## 14.6 Laboratory 6 — Circuit Debugging

**Objective:** Diagnose a deliberately damaged circuit.

Faults:

- Open connection.
- Reversed LED.
- Missing resistor.
- Incorrect supply connection.
- Excessive textile resistance.

Learners must identify the cause and justify the correction.

## 14.7 Laboratory Completion Criteria

A laboratory should be considered complete only when the learner demonstrates the specified engineering outcome.

Possible criteria:

- Circuit topology is correct.
- Component specifications are respected.
- Electrical calculations are accurate.
- Faults are identified.
- Expected behaviour matches simulated behaviour.
- A written explanation describes the engineering decision.

---

# 15. 📊 Scientific Instrumentation and Visualization

An electrical laboratory should make invisible electrical quantities understandable.

## 15.1 Virtual Multimeter

A virtual multimeter can teach:

- DC voltage measurement.
- Resistance measurement.
- Continuity testing.
- Current measurement concepts.

The display should include measurement units.

For example:

```text
+--------------------------------+
|          MULTIMETER            |
|                                |
|          3.30 V                |
|                                |
|        MODE: DC VOLTAGE        |
|                                |
|     PROBE A       PROBE B      |
|       +              -         |
+--------------------------------+
```

In a physical measurement scenario, a current meter must be inserted in series with the measured branch, whereas a voltmeter is connected across the two measurement points.

Resistance and continuity measurements should be performed on de-energized circuits.

## 15.2 Voltage Visualization

The learner should be able to inspect voltage at different nodes.

A recommended visualization shows:

- Supply voltage.
- Resistor voltage drop.
- LED forward voltage.
- Ground reference.
- Remaining node voltage.

## 15.3 Current Visualization

Current visualization can demonstrate:

- Direction of conventional current.
- Magnitude of branch current.
- Current distribution in parallel branches.
- Changes caused by resistance.

Animations should communicate conventional current direction rather than implying that animated particles accurately reproduce all physical charge behaviour.

## 15.4 Engineering Dashboard

Suggested dashboard:

| Measurement | Value |
|---|---:|
| Supply voltage | 3.30 V |
| LED forward voltage | 2.00 V |
| Resistor voltage drop | 1.30 V |
| Series resistance | 270 Ω |
| LED current | 4.81 mA |
| Resistor power | 6.25 mW |
| Topology | Series |
| Electrical validation | Pass |

This table represents the illustrative LED circuit calculation in Section 06.

## 15.5 Measurement Visualization Pipeline

```mermaid
flowchart TD
    A["Circuit Model"] --> B["Electrical Calculations"]
    B --> C["Measurement Dataset"]
    C --> D["Voltage Meter"]
    C --> E["Current Meter"]
    C --> F["Power Display"]
    C --> G["Topology Visualization"]
    C --> H["Diagnostic Explanation"]
```

---

# 16. 💾 Application Data Architecture

The project needs a way to represent engineering activities independently of their visual presentation.

## 16.1 Core Data Entities

| Entity | Purpose |
|---|---|
| Plushie | Represents the engineering learning partner |
| Challenge | Defines the electrical problem |
| Component | Defines an electrical component |
| Circuit | Contains the electrical design |
| Node | Defines an electrical connection point |
| Connection | Links electrical terminals |
| TextilePath | Represents a physical conductive route |
| Simulation | Stores calculation results |
| Diagnostic | Stores detected errors |
| Experiment | Stores a learner's test |
| Progress | Stores completed learning objectives |

## 16.2 Conceptual Data Relationship

```mermaid
erDiagram
    PLUSHIE ||--o{ CHALLENGE : receives
    CHALLENGE ||--o{ CIRCUIT : defines
    CIRCUIT ||--o{ COMPONENT : contains
    CIRCUIT ||--o{ CONNECTION : contains
    CIRCUIT ||--o{ TEXTILE_PATH : contains
    CIRCUIT ||--o{ SIMULATION : evaluated_by
    SIMULATION ||--o{ DIAGNOSTIC : produces
    CHALLENGE ||--o{ EXPERIMENT : generates
    EXPERIMENT ||--o{ PROGRESS : updates
```

## 16.3 Saving Engineering Work

A saved experiment should preserve:

- Circuit identifier.
- Component definitions.
- Electrical parameters.
- Connection topology.
- Textile route definitions.
- Simulation configuration.
- Measured or calculated values.
- Detected diagnostics.
- Date of experiment.
- Version of the circuit.

## 16.4 Versioned Circuit History

The learner should be able to compare revisions.

Example:

```text
Circuit Revision 1
  LED connected directly to supply
  Validation: Current limiting missing

Circuit Revision 2
  Added 270 Ω resistor
  Validation: Current limiting established

Circuit Revision 3
  Added second LED branch
  Validation: Separate branch resistor required
```

The objective is to teach design improvement through recorded engineering decisions.

---

# 17. 💻 Software Architecture and Development

## 17.1 Engineering Software Principles

The frontend should coordinate the learning experience while the engineering model performs circuit-related computations.

Recommended software boundaries:

```mermaid
flowchart TB
    A["Application UI"] --> B["Learning Experience"]
    A --> C["Circuit Designer"]
    C --> D["Circuit Data Model"]
    D --> E["Electrical Validation"]
    E --> F["Calculation Engine"]
    F --> G["Results and Diagnostics"]
    G --> H["Engineering Visualizations"]
    B --> I["Progress and Experiments"]
    D --> I
    G --> I
    I --> J["Persistence Layer"]
```

## 17.2 Suggested Module Responsibilities

These are suggested module boundaries, not confirmed source-file names.

```text
src/
├── application/
│   ├── navigation/
│   ├── state/
│   └── configuration/
│
├── plushies/
│   ├── characters/
│   ├── profiles/
│   └── challenges/
│
├── engineering/
│   ├── components/
│   ├── circuits/
│   ├── nodes/
│   ├── connections/
│   ├── textile-paths/
│   ├── validation/
│   ├── simulation/
│   └── diagnostics/
│
├── laboratories/
│   ├── led-lab/
│   ├── resistance-lab/
│   ├── series-parallel-lab/
│   ├── textile-lab/
│   └── sensor-lab/
│
├── visualization/
│   ├── schematics/
│   ├── measurements/
│   └── dashboards/
│
├── learning/
│   ├── progression/
│   ├── explanations/
│   └── assessments/
│
└── persistence/
    ├── experiments/
    ├── circuits/
    └── progress/
```

## 17.3 Technology Stack

The exact production stack should be verified against the source code before documenting specific package versions or deployment dependencies.

The engineering design is intentionally technology-independent.

| Layer | Responsibility |
|---|---|
| Frontend | Interactive educational experience |
| Circuit renderer | Display components and connections |
| Electrical model | Represent circuits and component parameters |
| Validation layer | Evaluate circuit structure |
| Calculation engine | Solve supported circuit equations |
| Visualization layer | Display measurements |
| Persistence | Store circuits and experiments |
| Deployment | Publish the interactive experience |

## 17.4 Development Priorities

The most important software engineering requirement is that the circuit functionality should be integrated into the existing experience.

The circuit designer, component system, textile routing interface, simulation engine, and diagnostic system should work together as a single workflow.

Adding isolated screens without shared circuit state would not provide a complete engineering laboratory.

---

# 18. 🛡️ Electrical Safety and Accessibility

Safety must be treated as part of the engineering design.

## 18.1 Low-Voltage Educational Design

The physical reference designs in this project should use appropriately protected low-voltage DC electronics.

**Mains electricity must never be used in plushie or conductive-textile activities.**

Learners should not experiment with exposed mains conductors, wall outlets, household wiring, or mains-powered circuits.

## 18.2 Current Limiting

Every LED branch must have an appropriately designed current-limiting method.

Every powered component must operate within its documented electrical ratings.

A simulation should flag a missing resistor or other unsuitable current-limiting arrangement rather than silently presenting it as a successful design.

## 18.3 Battery Protection

Physical designs should include suitable battery protection and secure enclosures.

Important considerations:

- Prevent accidental short circuits.
- Keep batteries away from accessible conductive thread.
- Avoid damaged or swollen battery cells.
- Use manufacturer-approved charging arrangements.
- Do not embed non-removable battery systems in washable fabric.
- Remove electronic modules before washing the plushie.
- Keep small batteries inaccessible to young children.

Coin cells require particular care because accidental ingestion can cause severe injury.

## 18.4 Textile Construction Safety

- Disconnect power before sewing or modifying electrical pathways.
- Prevent exposed conductors from touching unintentionally.
- Inspect stitching for damaged conductors.
- Protect electronics from moisture.
- Keep circuit modules mechanically secure.
- Provide access for inspection and repair.
- Avoid using damaged cables or components.

## 18.5 Digital Accessibility

The interactive laboratory should provide:

- Keyboard-accessible navigation.
- Clearly labelled controls.
- Readable measurement units.
- High-contrast electrical indicators.
- Text descriptions for visual states.
- Multiple ways to identify faults.
- Explanations that do not rely exclusively on colour.
- Adjustable animation and motion preferences.

For example, an electrical fault should be indicated by a text label and diagnostic description, not solely by changing a wire from green to red.

---

# 19. 🧪 Testing and Engineering Verification

Testing should cover both software correctness and electrical engineering correctness.

## 19.1 Electrical Calculation Tests

A simple 3.3 V LED circuit can be used as a deterministic test.

Inputs:

- \(V_S=3.3V\)
- \(V_F=2.0V\)
- \(R=270\Omega\)

Expected current:

\[
I=\frac{3.3-2.0}{270}
\]

\[
I\approx4.81mA
\]

Expected resistor power:

\[
P=I^2R
\]

\[
P\approx6.25mW
\]

The calculation engine should return values consistent with these equations within an explicitly defined numerical tolerance.

## 19.2 Circuit Validation Tests

| Test case | Expected result |
|---|---|
| Complete LED circuit | Valid topology |
| Reversed LED | Polarity diagnostic |
| No current-limiting resistor | Unsafe circuit diagnostic |
| Disconnected return path | Open circuit |
| Two separate LED branches | Parallel topology |
| Excessive series resistance | Reduced current |
| Broken textile route | Continuity fault |
| Direct rail connection | Short-circuit detection |
| Missing ground reference | Reference-node diagnostic |
| Unconnected component | Unused component warning |

## 19.3 Unit Testing

Recommended unit tests:

- Ohm's law calculations.
- Resistor power calculations.
- Equivalent series resistance.
- Equivalent parallel resistance.
- LED current calculations.
- LED polarity validation.
- Circuit graph connectivity.
- Node identification.
- Textile path resistance.
- Voltage-divider calculations.
- Fault-code generation.

## 19.4 Integration Testing

Integration tests should verify that:

1. A component can be selected.
2. It can be inserted into a circuit.
3. Its terminals can be connected.
4. The circuit model updates.
5. Validation receives the current circuit state.
6. Simulation calculates results.
7. Diagnostics appear in the interface.
8. The experiment can be saved.
9. Restoring the experiment restores its circuit topology.

## 19.5 Engineering Regression Tests

Previous working circuit configurations should remain valid after changes to the simulator.

For example, changing the user interface must not change the calculated current of an existing circuit.

The same saved circuit should produce the same result under the same simulation assumptions.

## 19.6 Physical Verification

A simulated circuit is not proof that a physical textile circuit is safe or functional.

Physical prototypes require independent checks:

- Continuity measurements.
- Voltage measurements.
- Current measurements.
- Component datasheet verification.
- Power dissipation checks.
- Mechanical connection inspection.
- Battery and enclosure checks.

---

# 20. 🚀 Development Roadmap and Contributions

## 20.1 Engineering Development Roadmap

### Phase 1 — Circuit Foundations

- [ ] Define a reusable electrical component library.
- [ ] Implement resistor and LED models.
- [ ] Support explicit electrical nodes.
- [ ] Support circuit connections.
- [ ] Implement Ohm's law calculations.
- [ ] Validate current-limiting resistors.
- [ ] Display basic voltage and current values.

### Phase 2 — Circuit Topology

- [ ] Implement series circuit analysis.
- [ ] Implement parallel circuit analysis.
- [ ] Detect open circuits.
- [ ] Detect unintended short circuits.
- [ ] Add circuit topology visualization.
- [ ] Add independent LED branches.
- [ ] Add Kirchhoff's law explanations.

### Phase 3 — Conductive Textile Engineering

- [ ] Introduce conductive thread as a component.
- [ ] Model textile resistance.
- [ ] Implement physical route mapping.
- [ ] Add contact-resistance parameters.
- [ ] Detect broken or incomplete textile paths.
- [ ] Teach textile routing and strain relief.
- [ ] Visualize voltage drop along conductive paths.

### Phase 4 — Embedded Systems

- [ ] Add push-button input models.
- [ ] Add sensor input models.
- [ ] Introduce digital and analog signals.
- [ ] Add microcontroller input/output concepts.
- [ ] Introduce PWM.
- [ ] Add external output driver lessons.
- [ ] Demonstrate input-controlled LED systems.

### Phase 5 — Engineering Diagnostics

- [ ] Implement detailed fault classification.
- [ ] Add virtual voltage measurements.
- [ ] Add virtual current measurements.
- [ ] Add component rating checks.
- [ ] Create repair challenges.
- [ ] Preserve circuit revision history.
- [ ] Add engineering test reports.

### Phase 6 — Advanced Circuit Engineering

- [ ] Introduce capacitor models.
- [ ] Introduce RC time constants.
- [ ] Add transient circuit simulations.
- [ ] Explore nonlinear diode behaviour.
- [ ] Add advanced power management lessons.
- [ ] Investigate physically measured textile parameters.
- [ ] Compare simulated and measured hardware results.

## 20.2 Future Engineering Extensions

Potential future directions include:

**Wearable electronics:** Explore flexible sensors, stitched circuits, and textile-integrated electronic systems.

**Physical computing:** Connect the virtual circuit design experience with real microcontroller-based prototypes.

**Advanced electrical simulation:** Introduce capacitor dynamics, transient analysis, and more detailed semiconductor models.

**Engineering instrumentation:** Add virtual oscilloscopes, multimeters, signal generators, and measurement experiments.

**Textile reliability:** Study conductor fatigue, repeated bending, contact degradation, and the relationship between mechanical movement and electrical performance.

**Circuit optimization:** Compare multiple designs according to current consumption, component count, reliability, textile path length, and functionality.

## 20.3 Contribution Guidelines

Engineering contributions should prioritize correctness, clarity, reproducibility, and safety.

Suggested contribution areas:

- Component definitions.
- Electrical calculation models.
- Circuit validation.
- Simulation algorithms.
- Textile conductor modeling.
- Sensor models.
- Diagnostic explanations.
- Educational experiments.
- Engineering diagrams.
- Accessibility improvements.
- Testing and documentation.

For circuit-related changes, contributors should include:

1. The electrical problem being addressed.
2. The relevant component specifications.
3. The governing equations.
4. A reference circuit diagram.
5. Expected simulation values.
6. Tests covering normal operation.
7. Tests covering invalid circuit configurations.

## 20.4 Engineering Documentation Standard

Every new simulated component should document:

- Electrical symbol.
- Component terminals.
- Component polarity.
- Nominal parameters.
- Operating limits.
- Supported circuit model.
- Applicable equations.
- Known simulation limitations.
- Test scenarios.

This makes the component library extensible without turning the simulation engine into a collection of disconnected special cases.

---

# 🧸 Final Engineering Vision

Plushie Physics Lab brings together traditional electrical engineering and creative textile-based physical computing.

Its central idea is that learners should be able to move between three different representations of the same engineering system:

**1. The schematic:** What components are electrically connected?

**2. The physical textile construction:** How are the conductive pathways actually built?

**3. The electrical measurements:** What happens to voltage, current, resistance, and power when the system operates?

These three representations should remain connected throughout the learning experience.

A circuit should not merely look correct. Its topology should be valid, its electrical calculations should be explainable, and its physical construction should account for real-world resistance and connection reliability.

The long-term goal is to create an interactive engineering laboratory where learners can design, simulate, diagnose, and improve electrical systems through the world of plushies, conductive textiles, LEDs, sensors, and embedded electronics.

**Discover. Design. Stitch. Simulate. Measure. Diagnose. Engineer.**

---

## Project Links

- **GitHub Repository:** https://github.com/lucylow/plushie-physics-led-circuits-cuddle
- **Live Application:** https://plushie-physics-lab-cuddle.vercel.app/

