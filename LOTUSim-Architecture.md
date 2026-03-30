# LOTUSim Architecture

## 1. Intro

This document outlines the high-level software architecture of LOTUSim, including its design principles, system structure, component interactions, and key architectural decisions.  
It is not a replacement for implementation-level documentation; developers should refer to the wiki docs and source code for details.  
This document covers core architectural details only. For full documentation, contact [LOTUSim support email](mailto:lotusim_support@naval-group.com) `lotusim_support@naval-group.com`.

---

<details>
<summary><strong>1.1 Key Concepts and Terminology</strong></summary>

**Entity**: Any object within the simulation world (e.g. vessel, sensor, mesh). Managed by the Gazebo Simulation Core. Each entity is assigned a unique identifier by Gazebo and may include configuration in `lotus_params`. Not all entities are agents, an entity is only considered an agent if it has an associated external system that controls the entity.

**Agent**: An entity within the simulation that is controlled by an external system (autonomy stack, fleet management system...) via the defined ROS 2 interface. For example, a vessel whose navigation is driven by a Nav2 autonomy stack is an agent, whereas a static obstacle or environmental object in the simulation world is an entity but not an agent.

**Multi-Agent Simulation**: A simulation mode in which multiple agents operate simultaneously within the same environment, each controlled independently by its own external system.

**Subsystem**: A cohesive functional domain within LOTUSim that encapsulates a major simulation responsibility, such as physics, sensing, power, or rendering. A Subsystem is implemented as a Gazebo plugin and can be independently enabled or disabled without affecting other parts of the system.

**Plugin**: A software component that is dynamically loaded into LOTUSim Core to provide a Subsystem's functionality. Plugins can be added or removed without modifying the core system.

**Component**: A logical, replaceable unit of functionality within a Subsystem that implements a specific responsibility. Components are the individual functional models, such as a radar model, that can be independently swapped or reconfigured within a Subsystem.

**Interface**: C++ abstract base class provided by LOTUSim that defines the communication contract between a Subsystem and an external Engine. Multiple Interface instances can be active simultaneously within a single Subsystem.

**User External Application**: Any software system that runs outside of LOTUSim and interacts with the simulation through the defined ROS 2 interface. User External Applications are not part of the simulation core and do not participate in the simulation loop directly.

**Engine**: A user-operated external server that hosts mathematical models and performs computation on behalf of a LOTUSim Subsystem. The Engine receives simulation state from its corresponding Interface, executes the relevant models, and returns computed results. Engines are entirely external to LOTUSim, examples include a Physics Engine running hydrodynamic models.

**Server**: In the context of LOTUSim, servers refer to the processes hosting Engines or other external services. A single server may host one or more Engines, and multiple servers may be used in parallel to distribute computational load across a deployment.

**Model**: A computational representation of a physical system or behaviour within an Engine. Models define how a simulated entity responds to inputs, for example, a hydrodynamic model defines how a vessel's velocity and heading change in response to thruster forces and environmental conditions.

**Simulation Time**: Internal clock of the simulation, expressed in simulated seconds. Simulation time may run faster or slower than real time and can be paused or adjusted.

**Deterministic Simulation**: A simulation mode in which the same initial conditions always produce the same outputs across runs.

**Stochastic Simulation**: A simulation mode in which randomness is introduced, through noise models, randomness, or environmental disturbances, to better approximate real-world variability.

**lotus_params**: Custom LOTUSim XML configuration block embedded within a Gazebo SDF model definition. Each Subsystem plugin reads the relevant section of lotus_params on entity spawn to configure its behaviour and instantiate the appropriate Interface objects for that entity.

**Operational Domain**: The physical environment in which a simulated platform is operating. LOTUSim supports three operational domains: aerial (airborne), surface (on the water surface), and underwater (submerged). A platform may transition between domains during a simulation.

**Actuator**: A hardware component (thrusters, rudders…) on a simulated platform that produces physical force or motion. Actuator commands are sent to LOTUSim by User External Applications via ROS 2 and are processed by the Physics Subsystem.

**Proprioceptive Sensor**: A sensor that measures the internal state of the platform itself, such as its position, velocity, or orientation.

**Exteroceptive Sensor**: A sensor that measures the external environment or detects other entities. Examples include sonar and radar.

</details>

---

## 2. Architecture

### 2.1 High-Level System Diagram

![Architecture](images/lotusim-architecture.svg)
Note: The gear icon indicates that these are under-development.

The LOTUSim Core Layer is built on Gazebo (made by OSRF), providing physics stepping, entity management, and the simulation loop.
It includes six Subsystems: Physics, Sensor, Power, Rendering, Multi-agent, and Environment. Each is a Gazebo plugin operating alongside the Simulation core and interacting with it via a query-based update model.

The **Internal Interface Layer** provides the communication bridge between LOTUSim and external computation servers.
The **Internal Computation Layer** hosts user-operated Engines (Physics, Sensor, Energy). Each Engine is a standalone server that receives state data from its corresponding Interface, executes the relevant mathematical models, and returns results. This layer is entirely external to LOTUSim and can be deployed on dedicated hardware or scaled across multiple machines as required.
The **External Interface Layer** manages communication between the LOTUSim Core and User External Applications. It comprises the ROS 2 Interface Layer, which uses DDS-based communication to expose simulation state and accept control inputs.

---

### 2.2 Design Principles

LOTUSim decentralises the computational load for large-scale simulation by distributing workloads across multiple servers using a client-server architecture, instead of relying on a single machine. This removes the single-machine bottleneck and allows the simulation to scale with available computing resources, supporting hundreds of simulated vessels distributed across environments.
Communication is handled through standardised mechanisms, ROS 2 with FastDDS for internal communication and user-implemented interfaces for external integration, enabling loosely coupled components to operate across network boundaries.
Subsystems, Interfaces, and Engines can each be independently enabled, disabled, or replaced without impacting the rest of the system.

---

## 2.3 Component Architecture

<details>
<summary><strong>2.3.1 LOTUSim Core Layer</strong></summary>

| Element                     | Responsibility                                                                                         | Notes                                                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Simulation Core (Gazebo)    | Advances simulation time, manages entities,coordinates subsystem update loop                           | Built on Gazebo by OSRF. Planned replacement with internal library in future iteration.                                                                     |
| Multi-agent Subsystem       | Coordinates agent registration, state tracking, and inter-agent events                                 | Central registry for all simulated entities.                                                                                                                |
| Physics Subsystem           | Manages physics computation and forwards state to Physics Interfaces. The implemented default is xdyn. | Implemented as a Gazebo plugin; removable. Connects to user-operated Physics Engines.                                                                       |
| Waypoint Follower Subsystem | Provides lightweight kinematic motion for entities that do not require dynamic physics modeling        | Implemented as a Gazebo plugin; removable. Operates entirely locally with no external Engine. Alternative to the Physics Subsystem for low-fidelity motion. |
| Sensor Subsystem            | Manages sensor simulation and forwards state to Sensor Interfaces                                      | Under development. To be implemented as a Gazebo plugin; removable. Connects to user-operated Sensor Engines.                                               |
| Rendering Subsystem         | Provides visual representation of the simulation world                                                 | Implemented as a Gazebo plugin; removable. Supports multiple renderers via Rendering Interface.                                                             |
| Power Subsystem             | Models energy generation, storage, and consumption across simulated platforms                          | Under development. To be implemented as a Gazebo plugin; removable. Connects to user-operated Energy Engines.                                               |
| Environment Subsystem       | Maintains and serves environment state variables                                                       | Under development. Publishes environment changes to ROS 2. Read by Physics, Sensor, and Rendering Subsystems.                                               |

</details>

---

<details>
<summary><strong>2.3.2 Internal Interface Layer</strong></summary>

| Element             | Responsibility                                                                                | Notes                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Physics Interface   | Forwards entity state to the Physics Engine and returns computed dynamics                     | Multiple instances per entity (one per domain). Instantiated via factory method.          |
| Sensor Interface    | Forwards entity and environment state to the Sensor Engine and returns sensor outputs         | Under development. Multiple instances supported per Sensor Subsystem.                     |
| Energy Interface    | Forwards power draw and generation state to the Energy Engine and returns updated power state | Under development. Multiple instances supported per Power Subsystem.                      |
| Rendering Interface | Forwards simulation state to external rendering backends                                      | Single instance per Rendering plugin. Connection defined at plugin level, not per entity. |

</details>

---

<details>
<summary><strong>2.3.3 Internal Interface Layer</strong></summary>

| Element           | Responsibility                                                                                | Notes                                                                            |
| ----------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Physics Interface | Forwards entity state to the Physics Engine and returns computed dynamics                     | Multiple instances per entity (one per domain). Instantiated via factory method. |
| Sensor Interface  | Forwards entity and environment state to the Sensor Engine and returns sensor outputs         | Under development. Multiple instances supported per Sensor Subsystem.            |
| Energy Interface  | Forwards power draw and generation state to the Energy Engine and returns updated power state | Under development. Multiple instances supported per Power Subsystem.             |

</details>

---

<details>
<summary><strong>2.3.4 External Interface Layer</strong></summary>

| Element               | Responsibility                                                             | Notes                                                                                     |
| --------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| ROS 2 Interface Layer | Publishes simulation state and receives commands from external ROS 2 nodes | Primary integration mechanism. Uses FastDDS for distributed, peer-to-peer communication.  |
| WebSocket Interface   | Provides lightweight access to selected simulation data                    | Designed for dashboards, monitoring tools, and browser-based clients.                     |
| Rendering Interface   | Forwards simulation state to external rendering backends                   | Single instance per Rendering plugin. Connection defined at plugin level, not per entity. |

</details>

---

## 2.4 Communication Architecture

<details>
<summary><strong>2.4.1 ROS2 Node Architecture</strong></summary>

| Node                       | Direction                      | Responsibility                                                                                                       |
| -------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| Multi-agent Subsystem node | Publisher & Action server      | Publishes entity state and simulation state. Action Server to provide service to entity spawn and deletion commands. |
| Physics Subsystem node     | Subscriber                     | Subscribes to vessel actuator commands and forwards them to the Physics Interface for processing.                    |
| Waypoint Follower node     | Publisher/ Subscriber/ Service | Subscribes to waypoint topic. Publishes waypoint status updates. Provides stop service.                              |
| Sensor Subsystem node      | Publisher & Subscriber         | Publishes sensor data outputs. Subscribes to Environment Subsystem topic. Under development.                         |
| Power Subsystem node       | Publisher                      | Publishes power and energy state for all simulated platforms. Under development.                                     |
| Environment Subsystem node | Publisher & Server             | ublishes environment state changes and provide Service for environment changes. Under development.                   |
| Rendering Subsystem node   | Subscriber                     | Subscribes to Environment Subsystem topic. Communicates with renderers via Rendering Interface only.                 |
| WebSocket Bridge node      | Bridge                         | Subscribes to selected ROS 2 topics and forwards data to connected WebSocket clients.                                |

</details>

---

## 3. Conclusion

This document will evolve as the development progress. For more details about LOTUSim architecture, including technical constraints, time management, subsystem node details, please contact [LOTUSim support email](mailto:lotusim_support@naval-group.com) `lotusim_support@naval-group.com` for the full documentation.
