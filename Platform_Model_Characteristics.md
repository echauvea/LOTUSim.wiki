# Platform Model Characteristics

This document provides a list of all platform models currently available in LOTUSim.
 Please note that these platforms are in the prototype stage and have not yet been fully validated. Any known limitations for each model are indicated in the tables below.

This document will be updated regularly as the team continues to advance the implementation of these platforms. Some models are currently used for visual purposes only and do not include physics or dynamic characteristics. This is indicated in the tables, specifying whether each model supports dynamics, visuals, or both.

Models available:

- [BlueROV2](#BlueROV2)
- [Commando](#commando)
- [dtmb hull](#dtmb-hull--platform-model-characteristics)
- [FREMM](#fremm)
- [wamv](#wam-v)
- [LRAUV](#lrauv)
- [PHA](#pha)

---

# BlueROV2

## Identity & Governance

| Name | BlueROV2 bluerov2_heavy |
|------|------------------------|
| Family type | Submarine |
| Use goal for the model | Algorithm tests |
| Model version | 1.0 |
| Repo link | [LOTUSim model](https://github.com/naval-group/LOTUSim/tree/main/assets/models/bluerov2_heavy)<br>Derived from: [UUVControl/bluerov2](https://github.com/UUVControl/bluerov2) |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual + Dynamics |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Parameters and source<br /> | Partially from the blue robotics repo and partially internal |


## Controlling the Model

| Field | Value |
|---|---|
| Actuators | Thrusters |
| Modelled actuators | 8 Thrusters<br>wageningen B-series |
| Commands entry | RPM |
| Control system implemented | No |
| Limits | Thrusters:<br>wake coefficient = 0.2<br>relative rotative efficiency = 0.8<br>thrust deduction factor = 0.2<br>blade area ratio = 0.3 |
| Noise implemented on controller | thrust_deduction-integrated factor = 0.2 |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | most CAD defaults: X = forward, Y = Left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS 2 Integration

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | nan |
| Major dependencies | nan |
| Known integration issues | nan |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Environment & Physics

| Field | Value |
|---|---|
| Environment variables & simplifications | Ekman current<br>No waves, no wind, constant sea elevation at 0 m |
| External Forces | Gravity<br>Basic buoyancy<br>Quadratic damping<br>Custom YAML forces & environment constants possible |
| Constants assumptions | g = 9.81 m/s²<br>ρ = 1025 kg/m³<br>ν = 1.18e-6 m²/s |
| Hydrodynamic models being used | via xdyn |
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance & Robustness

| Field | Value |
|---|---|
| Computing cost | Low |
| Known scalability issues | Not known until fully tested |
| Repeatability / Reproductibility | Not known until fully tested |
| Logs | Not known until fully tested |

## Validation & Fidelity

| Field | Value |
|---|---|
| Validity environment | Initial tests with Ekman current<br>body frame position relative to mesh defaulted at z = 5 m |
| Validation scenarios | Initial functional test underwater |
| Criteria acceptance | Not yet fully tested |
| Verification test | Not yet fully tested |
| Known scenarios issues | Not yet fully tested |
| Visual fidelity of the platform | Advanced<br>Note: model scale is 0.025 |
| Navigation fidelity status of the platform | Prototype:<br>not actuated, relying on LOTUSim msg through Waypoint follower |
| Parameters calibrated? | Partially |

---

# Commando

## Identity & Governance

| Name | Commando |
|---|---|
| Family type | Surface |
| Use goal for the model | Algorithm tests |
| Model version | 1.0 |
| Repo link | https://github.com/naval-group/LOTUSim/tree/main/assets/models/commando |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual + Dynamics |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Parameters and source<br /> | not implemented |

## Controlling the Model

| Field | Value |
|---|---|
| Actuators | No |
| Modelled actuators | None |
| Commands entry | via LOTUSim, waypoint follower |
| Control system implemented  | No |
| Limits | Not implemented |
| Noise implemented on controller | No |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | X = forward, Y = left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS 2 Integration

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | nan |
| Major dependencies | nan |
| Known integration issues | nan |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Environment & Physics

| Field | Value |
|---|---|
| Environment variables & simplifications | No waves, no wind, constant sea elevation at 0 m |
| External Forces | Gravity<br>Quadratic damping |
| Constants assumptions | g = 9.81 m/s² |
| Hydrodynamic models being used | via xdyn |
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance & Robustness

| Field | Value |
|---|---|
| Computing cost | Low |
| Known scalability issues | Not tested |
| Repeatability / Reproductibility | Not tested |
| Logs | Not known until fully tested |

## Validation & Fidelity

| Field | Value |
|---|---|
| Validity environment | Demonstration scenarios |
| Validation scenarios | Functional demo |
| Criteria acceptance | Not formally defined |
| Verification test | Not implemented |
| Known scenarios issues | None identified |
| Visual fidelity of the platform | Medium |
| Navigation fidelity status of the platform | Prototype |
| Parameters calibrated? | No |

---

# DTMB Hull

## Identity & Governance

| Name | DTMB |
|---|---|
| Family type | Surface |
| Use goal for the model | Algorithm tests |
| Model version | 1.0 |
| Repo link | dtmb_hull. Model: DTMB 5415 boat hull<br>https://www.simman2008.dk/5415/5415.php |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual + Dynamics |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Source of Parameters | Internal<br>Propeller + thruster:<br>wake coefficient: 0.15<br>relative rotative efficiency: 0.8<br>thrust deduction factor: 0.2<br>blade area ratio: 0.3 |

## Controlling the Model

| Field | Value |
|---|---|
| Actuators | Rudder + Propellers |
| Modelled actuators | 5 rudder, propellers |
| Commands entry | commands: chose PSPropRudd or SBPropRudd, then set RPM |
| Control system implemented | No |
| Limits | max speed 30 m/s; P/D 0.79 |
| Noise implemented on controller | No |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | most CAD defaults: X = forward, Y = Left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS2 Interface specific to the Platform

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | sensor contact always on |
| Major dependencies | nan |
| Known integration issues | No |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Sensors

| Sensor Name | Specifications |
|---|---|
| AIS sensor – internal NG sensor | Update rate: 1 Hz<br>Noise sigma: 0.01<br>Noise amplitude: 0.1 |

## Environment & Interaction

| Field | Value |
|---|---|
| Environment variables & simplifications | For dtmb-xdyn.yml: waves<br>For dtmb-xdyn-faster.yml: no waves |
| External Forces | For both yml files:<br>gravity, non-linear hydrodynamics |
| Constants assumptions | gravity g = 9.81 m/s²<br>sea water density ρ = 1025 kg/m³ |
| Hydrodynamic models being used | via xdyn |
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance, Scalability, Repeatability

| Field | Value |
|---|---|
| Computing cost | Low |
| Known scalability issues | Not known until fully tested |
| Repeatability / Reproductibility | Not known until fully tested |
| Logs | Not known until fully tested |

## Quality, Validity & Validation

| Field | Value |
|---|---|
| Validity environment & simplifications | Circling ship example: at surface with linear current |
| Validation scenarios | used in these scenarios:<br>circling_ship_example |
| Criteria acceptance | Not yet fully tested |
| Verification test | Not yet fully tested |
| Known scenarios issues | Not yet fully tested |
| Visual fidelity of the platform | Stable |
| Navigation fidelity status of the platform | Prototype:<br>not actuated, relying on LOTUSim msg through Waypoint follower |
| Parameters calibrated? | Yes<br>Source: http://www.simman2008.dk/5415/5415.php |

---

# FREMM

## Identity & Governance

| Name | FREMM |
|---|---|
| Family type | Surface |
| Use goal for the model | Demonstration |
| Model version | 1.0 |
| Repo link | https://github.com/naval-group/LOTUSim/tree/main/assets/models/fremm |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual + Dynamics |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Parameters and source<br /> | Internal<br>Depends on propulsion and rudder configuration |

## Controlling the Model

| Field | Value |
|---|---|
| Are actuators used to move the model | Yes |
| Modelled actuators | Propellers, rudders |
| Commands entry | via LOTUSim, waypoint follower |
| Control system implemented | No |
| Limits | Not formally specified |
| Noise implemented on controller | No |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | X = forward, Y = left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS 2 Integration

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | nan |
| Major dependencies | nan |
| Known integration issues | nan |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Environment & Physics

| Field | Value |
|---|---|
| Environment variables & simplifications | No waves, no wind, constant sea elevation at 0 m |
| External Forces | Gravity<br>Quadratic damping |
| Constants assumptions | g = 9.81 m/s²<br>ρ = 1025 kg/m³ |
| Hydrodynamic models being used | via xdyn |
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance & Robustness

| Field | Value |
|---|---|
| Computing cost | Medium |
| Known scalability issues | Not tested |
| Repeatability / Reproductibility | Not tested |
| Logs | Not tested |

## Validation & Fidelity

| Field | Value |
|---|---|
| Validity environment | Demonstration scenarios |
| Validation scenarios | Functional demo |
| Criteria acceptance | Not formally defined |
| Verification test | Not implemented |
| Known scenarios issues | None identified |
| Visual fidelity of the platform | High |
| Navigation fidelity status of the platform | Prototype |
| Parameters calibrated? | Partially |

---

# WAM-V

## Identity & Governance

| Name | WAM-V |
|---|---|
| Family type | Surface |
| Use goal for the model | Demonstration |
| Model version | 1.0 |
| Repo link | https://github.com/naval-group/LOTUSim/tree/main/assets/models/wamv |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Parameters and source<br /> | Internal<br>Depends on propulsion configuration |

## Controlling the Model

| Field | Value |
|---|---|
| Are actuators used to move the model | Yes |
| Modelled actuators | Propellers |
| Commands entry | via LOTUSim, waypoint follower |
| Control system implemented | No |
| Limits | Not formally specified |
| Noise implemented on controller | No |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | X = forward, Y = left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS 2 Integration

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | nan |
| Major dependencies | nan |
| Known integration issues | nan |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Environment & Physics

| Field | Value |
|---|---|
| Environment variables & simplifications | No waves, no wind, constant sea elevation at 0 m |
| External Forces | Gravity<br>Quadratic damping |
| Constants assumptions | g = 9.81 m/s²<br>ρ = 1025 kg/m³ |
| Hydrodynamic models being used | via xdyn|
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance & Robustness

| Field | Value |
|---|---|
| Computing cost | Medium |
| Known scalability issues | Not tested |
| Repeatability / Reproductibility | Not tested |
| Logs | Not tested |

## Validation & Fidelity

| Field | Value |
|---|---|
| Validity environment | Demonstration scenarios |
| Validation scenarios | Functional demo |
| Criteria acceptance | Not formally defined |
| Verification test | Not implemented |
| Known scenarios issues | None identified |
| Visual fidelity of the platform | High |
| Navigation fidelity status of the platform | Prototype |
| Parameters calibrated? | No |

---

# LRAUV

## Identity & Governance

| Name | LRAUV |
|---|---|
| Family type | Submarine |
| Use goal for the model | Demonstration |
| Model version | 1.0 |
| Repo link | https://github.com/naval-group/LOTUSim/tree/main/assets/models/lrauv |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual + Dynamics |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Parameters and source<br /> | Internal<br>Depends on propulsion configuration |

## Controlling the Model

| Field | Value |
|---|---|
| Are actuators used to move the model | Yes |
| Modelled actuators | Propeller, control fins |
| Commands entry | via LOTUSim, waypoint follower |
| Control system implemented | No |
| Limits | Not formally specified |
| Noise implemented on controller | No |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | X = forward, Y = left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS 2 Integration

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | nan |
| Major dependencies | nan |
| Known integration issues | nan |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Environment & Physics

| Field | Value |
|---|---|
| Environment variables & simplifications | No waves, no wind, constant sea elevation at 0 m |
| External Forces | Gravity<br>Buoyancy<br>Quadratic damping |
| Constants assumptions | g = 9.81 m/s²<br>ρ = 1025 kg/m³ |
| Hydrodynamic models being used | via xdyn |
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance & Robustness

| Field | Value |
|---|---|
| Computing cost | Medium |
| Known scalability issues | Not tested |
| Repeatability / Reproductibility | Not tested |
| Logs | Not tested |

## Validation & Fidelity

| Field | Value |
|---|---|
| Validity environment | Demonstration scenarios |
| Validation scenarios | Functional demo |
| Criteria acceptance | Not formally defined |
| Verification test | Not implemented |
| Known scenarios issues | None identified |
| Visual fidelity of the platform | Medium |
| Navigation fidelity status of the platform | Prototype |
| Parameters calibrated? | No |

---

# PHA

## Identity & Governance

| Name | PHA |
|---|---|
| Family type | Surface |
| Use goal for the model | Demonstration |
| Model version | 1.0 |
| Repo link | https://github.com/naval-group/LOTUSim/tree/main/assets/models/pha |
| Maintainer | Naval Group |
| Maintainer contact | lotusim_support@navalgroup.com |

## Simulation Capabilities

| Field | Value |
|---|---|
| Supported Simulation Modes| Visual |
| Degrees of Freedom (DoF) | 6DoF |
| Recommended time step | default dt = 0.001 s<br>default real_time_factor = 1.0 |
| Parameters and source<br /> | Depends on propulsion configuration |

## Controlling the Model

| Field | Value |
|---|---|
| Are actuators used to move the model | Yes |
| Modelled actuators | Propellers, rudders |
| Commands entry | via LOTUSim, waypoint follower |
| Control system implemented | No |
| Limits | Not formally specified |
| Noise implemented on controller | No |

## Platform Conventions

| Field | Value |
|---|---|
| Platform Model convention | NED |
| Platform Axes definition | X = forward, Y = left, Z = up |
| Gravity direction | Orientation: -Z |
| Is the model convention the same as the chosen simulator? | Gazebo and most CAD tools use right-handed (X forward, Z up).<br>LOTUSim applies a coordinate transform (Z → -Y) for consistency. |

## ROS 2 Integration

| Field | Value |
|---|---|
| Primary Nodes | nan |
| Base frame link | base_link |
| Actuator link | nan |
| Published Topics / Services / Actions | nan |
| Subscribed Topics / Services / Actions | nan |
| Customizable parameters | nan |
| Major dependencies | nan |
| Known integration issues | nan |
| Use of /use_sim_time ? | via lotusim_msgs<br>builtin_interfaces/Time possible: sim and real time<br>https://design.ros2.org/articles/clock_and_time.html |

## Environment & Physics

| Field | Value |
|---|---|
| Environment variables & simplifications | No waves, no wind, constant sea elevation at 0 m |
| External Forces | Gravity<br>Quadratic damping |
| Constants assumptions | g = 9.81 m/s²<br>ρ = 1025 kg/m³ |
| Hydrodynamic models being used | via xdyn |
| Communication constraints | Send commands & check position via LOTUSim msgs |
| Is this model supported for multi-agents interaction | Not implemented |

## Performance & Robustness

| Field | Value |
|---|---|
| Computing cost | Medium |
| Known scalability issues | Not tested |
| Repeatability / Reproductibility | Not tested |
| Logs | Not tested |

## Validation & Fidelity

| Field | Value |
|---|---|
| Validity environment | Demonstration scenarios |
| Validation scenarios | Functional demo |
| Criteria acceptance | Not formally defined |
| Verification test | Not implemented |
| Known scenarios issues | None identified |
| Visual fidelity of the platform | High |
| Navigation fidelity status of the platform | Prototype |
| Parameters calibrated? | No |