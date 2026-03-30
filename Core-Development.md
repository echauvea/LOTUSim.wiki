[[_TOC_]]

# Overview

## Architecture

![Architecture](images/lotusim-architecture.svg)
Note: The gear icon indicates that these are under-development.

Gazebo is used as the core simulation framework to reduce development and maintenance effort. By leveraging Gazebo’s existing libraries—such as SDF/text parsing, time management, and physics solvers—we avoid reinventing common infrastructure and can focus on simulation-specific functionality.

On top of Gazebo’s core libraries, we implement a set of plugins/modules that are invoked by Gazebo’s time management system during each update loop.

The available modules are as follows:

- Multi-agent system
- Physics plugin
- Render plugin
- Sensor plugin

Each plugin has a corresponding base class responsible for handling Gazebo update callbacks. Common functionality is implemented in these base classes to abstract Gazebo-specific details and simplify plugin development and customization.

If you are interested in extending or customizing the simulation behavior, please refer to the Doxygen documentation for the following base classes mentioned:

- Multi-agent system: EntityManager
- Physics plugin: PhysicsInterfacePlugin, PhysicsInterfaceBase
- Render plugin: RenderPlugin, RenderInterfaceBase
- Sensor plugin: LotusimSensorPlugin, CustomSensor

For more information about the architecture, design and each part of the architecture, please read the [architecture page](LOTUSim-Architecture)

## Param settings

Models that interact with LOTUSim must include a `<lotusim_param>` block in their SDF definition. Modules will only process models containing this block.

```xml
<lotusim_param>
  <render_interface>
    <publish_render>true</publish_render>
    <renderer_type_name>frigate</renderer_type_name>
  </render_interface>
  <physics_engine_interface>
    <surface>
      <connection_type>XDynWebSocket</connection_type>
      <uri>ws://127.0.0.1:12345</uri>
      <thrusters>
        <thruster name="PSPropRudd"/>
        <thruster name="SBPropRudd"/>
      </thrusters>
    </surface>
    <init_state>Surface</init_state>
  </physics_engine_interface>
</lotusim_param>
```

## Definitions

- **Renderer**: A software component that generates the visual representation of the simulated environment.
- **Real-time factor (RTF)**: The ratio of simulated time to wall-clock time.
- **Environment**: The overall setting or world in which the simulation takes place.
- **Scene**: A specific configuration of the environment and entities for a simulation run.
- **Agent**: An entity that perceives its environment (via sensors) and acts upon it (via actuators), following the definition in _Artificial Intelligence: A Modern Approach_ (Russell & Norvig).

## Environment variable

During the [installation process](Getting-started#add-environment-variables), environment variables are added to `.bashrc`. LOTUSim uses these variables to resolve directory paths.

During development, use these environment variables when referencing file paths.

## Build LOTUSim in Debug Mode

```bash
lotusim --debug clean_build
```

## Logging of components

Automated logging is enabled for all subsystems. Logs are written to the `logs` directory under the path specified by the `LOTUSIM_PATH` environment variable.

## World plugins

All subsystems in LOTUSim are configured via the `<lotusim_param>` block in model SDF files.

```xml
<lotusim_param>
  <render_interface>
    <publish_render>true</publish_render>
    <renderer_type_name>lrauv</renderer_type_name>
  </render_interface>
  <physics_engine_interface>
    <underwater>
      <connection_type>XDynWebSocket</connection_type>
      <uri>ws://127.0.0.1:12346</uri>
      <thrusters>
        <thruster name="thruster1"/>
      </thrusters>
    </underwater>
    <surface>
      <connection_type>XDynWebSocket</connection_type>
      <uri>ws://127.0.0.1:12345</uri>
      <thrusters>
        <thruster name="thruster1"/>
      </thrusters>
    </surface>
    <init_state>Underwater</init_state>
  </physics_engine_interface>
</lotusim_param>
```

As LOTUSim is built on Gazebo, it inherits Gazebo’s simulation framework.

### Time management

Simulation time in LOTUSim is governed by Gazebo’s discrete time-stepping model.

Two key parameters control the simulation timestep in the world SDF:

1. `max_step_size`: Duration of each simulation step (default: 0.001 s)
2. `real_time_factor`: Target ratio of simulation time to real time (default: 1.0)

During each timestep, all registered plugins are invoked once in the following order:

- `PreUpdate`
- `Update`
- `PostUpdate`

Each plugin implements up to four lifecycle methods:

- `Configure`: Called once during plugin initialization. Receives the plugin’s SDF configuration.
- `PreUpdate`:
  - Has read-write access to entity states.
  - Used to apply controls, synchronize external data, or modify state before physics evaluation.
- `Update`:
  - Has read-write access.
  - Performs physics integration (e.g., force application, collision resolution).
- `PostUpdate`:
  - Has read-only access.
  - Used to publish sensor data, log results, or trigger post-physics logic.

For example, the `AISPlugin` inherits from the appropriate Gazebo system interfaces, with its `Update` method invoked once per step. Its SDF configuration dictates runtime behavior.

### Physics engine

This plugin connects models to external physics engines. To enable it, add the following to the world file:

```xml
<plugin filename="physics_interface_plugin"
    name="lotusim::gazebo::PhysicsInterfacePlugin">
</plugin>
```

The plugin scans all models for `<physics_engine_interface>` in `<lotusim_param>` and initializes connections according to the specified `connection_type`.

### Multi-agent system

This plugin enables the multi-agent system. To activate it, include:

```xml
<plugin filename="entity_manager_plugin"
    name="lotusim::gazebo::EntityManager">
</plugin>
```

The MAS publishes entity poses to the `/poses` topic and services the `mas_cmd` action interface.

### Rendering system

This plugin enables external rendering backends. Enable it with:

```xml
<plugin filename="render_plugin" name="lotusim::gazebo::RenderPlugin">
    <connection_protocol>TCPUDP</connection_protocol>
    <ip>127.0.0.1</ip>
    <udp_port>23456</udp_port>
    <tcp_port>23457</tcp_port>
</plugin>
```

See Developer guide for implementation details.

# Sensors

**To be confirmed**: Development has not yet started.

Sensors such as LiDAR rely on Gazebo’s built-in sensor systems. Custom sensors must be implemented by the user following provided tutorials.

# Renderer

LOTUSim supports modular renderer backends. Currently supported:

- Gazebo (default)
- Unity

The renderer plugin communicates via ROS 2 messages or TCP/UDP. Custom protocols can be added via extension.

```xml
<plugin filename="render_plugin" name="lotusim::gazebo::RenderPlugin">
    <connection_protocol>TCPUDP</connection_protocol>
    <ip>127.0.0.1</ip>
    <udp_port>23456</udp_port>
    <tcp_port>23457</tcp_port>
</plugin>
```

## Parameters

- `connection_protocol`: Protocol identifier (e.g., `TCPUDP`). The system maps this to a registered protocol handler.
- Remaining parameters are protocol-specific (e.g., ports, IP, serialization format).

## Unity

Unity uses a left-handed coordinate system (Z forward, Y up), whereas Gazebo and most CAD tools use right-handed (X forward, Z up). LOTUSim applies a coordinate transform (Z → -Y) for consistency.

**To do**: Julien to update HDRP wave customization parameters.

**To be confirmed**: Final packaging and deployment of the Unity application.

## Gazebo

Gazebo’s renderer uses Qt and the OGRE engine.

This backend is not recommended for high-fidelity visualization or large-scale environments.

## Other Interface

Refer to the tutorial documentation for instructions on implementing a custom renderer.

# Multi-Agent System

## Overview

The Multi-Agent System is responsible for managing all entities in the simulation, including creation, deletion, and state updates.

Currently, Gazebo’s entity system is used internally, with a wrapper providing integration with the ROS 2 DDS network.

## Parameters

The system is enabled by including the following plugin:

```xml
<plugin filename="entity_manager_plugin"
  name="lotusim::gazebo::EntityManager">
</plugin>
```

## ROS2 Topics

### Simulation commands for vessels

Two action interfaces are provided: `mas_cmd` and `mas_cmd_array`, using the following message definition:

```msg
# Built-in command types
int8 CREATE_CMD = 0
int8 DELETE_CMD = 1
int8 MOVE_CMD   = 2
uint8 cmd_type

string sdf_string
string vessel_name
uint16 entity
geometry_msgs/Pose vessel_position
geographic_msgs/GeoPoint geo_point
float32 heading
```

The `sdf_string` field contains a full SDF description of the model to be instantiated. Encoding it as a string permits runtime modification of model parameters without requiring pre-registered templates.

### Publishing model positions

The system publishes all active entity poses to the `/poses` topic (type: `geometry_msgs/PoseArray`).

## Custom behaviours

The MAS provides a base class for extension. Developers may inherit from it and override the following virtual methods:

- `customUserPreUpdate`
- `customUserPostUpdate`
- `customUserAddEntity`
- `customUserDeleteEntity`

# User application interface

![Lotusim UI Home](images/lotusim_ui_home.png)

The LOTUSim user interface is a web application designed to assist in launching and managing simulations.

The frontend stack is built using React, Vite, and Node.js. It is accessible from any device with a modern web browser.

LOTUSim simulates hardware and environmental dynamics. User applications (e.g., navigation algorithms, fleet coordinators) should be implemented as external processes interfacing via ROS 2, mirroring real-world deployment architecture.

For additional guidance, refer to the tutorial guide.

## Features

1. **Home**: Displays a geographic world map, simulating a large open operational area.
2. **Models**: Provides an interface to add, remove, and edit simulation models in the database.

- All control requests are handled via a REST API.
- Real-time position updates are streamed using WebSocket.

## Models

![Lotusim UI Models](images/lotusim_ui_models.png)

The model creation interface is under active development. The long-term goal is to provide a unified UI where users can input high-level specifications, and the system automatically generates the required configuration files for xdyn, Gazebo, and Unity.

Currently, the generated xdyn YAML files do not include support for underwater current modeling.

# Waypoint following system

This is a simplified 2D kinematic controller for rapid validation of waypoint tracking. It does not incorporate vessel dynamics. A PID controller regulates angular velocity, while a bang-bang controller governs linear velocity.

Multiple trajectory types are supported. Select exactly one per model.

Include the plugin in the world file:

```xml
<plugin filename="waypoint_plugin"
 name="lotusim::gazebo::WaypointFollowerPlugin">
</plugin>
```

And add the desired follower configuration to the model’s `<lotusim_param>` block:

```xml
<lotusim_param>

<!-- Only one <follower> block should be active -->
<follower>
  <loop>true</loop>
  <linear_accel_limit>0.5</linear_accel_limit>
  <angular_accel_limit>0.005</angular_accel_limit>
  <angular_velocity_limit>0.01</angular_velocity_limit>
  <range_tolerance>2</range_tolerance>
  <waypoints>
    <waypoint>25 0</waypoint>
    <waypoint>15 0</waypoint>
  </waypoints>
</follower>

<!--
<follower>
  <loop>true</loop>
  <linear_accel_limit>0.5</linear_accel_limit>
  <angular_accel_limit>0.005</angular_accel_limit>
  <angular_velocity_limit>0.01</angular_velocity_limit>
  <range_tolerance>2</range_tolerance>
  <line>
    <direction>0</direction>
    <length>5</length>
  </line>
</follower>

<follower>
  <loop>true</loop>
  <linear_accel_limit>0.5</linear_accel_limit>
  <angular_accel_limit>0.005</angular_accel_limit>
  <angular_velocity_limit>0.01</angular_velocity_limit>
  <range_tolerance>2</range_tolerance>
  <circle>
    <radius>2</radius>
  </circle>
</follower>
-->

</lotusim_param>
```
