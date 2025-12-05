Xdyn is a simulator for the mechanical behavior of rigid bodies in a fluid environment. Its main purpose is to solve the equations of motion of one or more bodies in the time domain.
These equations are built from external forces, which are either calculated by models included in the software or added by the user. Each model uses its own set of data.

In principle, the simulator can handle any rigid body motion problem. The first force models implemented and provided mainly concern the behavior of ships in waves.

The software is a command line tool designed for flexibility. The configuration is divided into two parts: the physical problem is described in one or more input files, and the simulation parameters (time step, solver, etc.) are defined in the command line. This makes it possible to run simulations of the same problem with different solvers and over different time periods without modifying the input files.

The simulator can generate a CSV output file containing all the states of the bodies.


# Command Line

The following examples can be run from the `demos` directory:

Example with a 4th order Runge-Kutta solver starting at $t=0$:
```bash
./xdyn tutorial_01_falling_ball.yml --dt 0.1 --tend 1
```
By adding the `-o` csv option, the outputs are sent to the standard output (the terminal). This allows you to chain processes (UNIX pipe), for example:
```bash
./xdyn tutorial_01_falling_ball.yml --dt 0.1 --tend 1 -o csv| python plot.py test 0 3
```
The previous command launches the simulation and generates a plot (SVG format) using the [post-processing Python script](https://gitlab.sirehna.com/root/xdyn/blob/master/postprocessing/Python/plot.py) provided with the simulator. Post-processing scripts are provided with post-processing scripts are provided with the simulator installation for [Matlab](https://gitlab.sirehna.com/root/xdyn/tree/master/postprocessing/MatLab), [Python](https://gitlab.sirehna.com/root/xdyn/tree/master/postprocessing/Python).

Example with an Euler solver starting at $t=1$:
```bash
./xdyn tutorial_01_falling_ball.yml -s euler --dt 0.1 --tstart 1 --tend 1.2
```

# Input data

The simulator input data is based on a [YAML](http://www.yaml.org/) file format that works with key-value pairs. This format has the advantage of being easy to read and edit. YAML parsers exist for many programming languages.

## List of sections

The YAML file comprises four high-level sections:
- the `rotations convention` section defines the angle convention used, 
- `environmental constants` gives the values for gravity and water density,
- environmental models are listed in `environment models`,
- `bodies` describes the simulated bodies.

## Notes on units

Lines such as the following are frequently found in the YAML file:
```yaml
key: {value: 65456, unit: km}
```

Units are not checked by the system: the parser simply converts all entries to international system units before simulation, without judging their consistency. This decoding is done by converting the unit into a multiplicative factor (using the list of units from the UNIX utility [units](http://heirloom.cvs.sourceforge.net/viewvc/heirloom/heirloom/units/)) and multiplying the original value by this multiplicative factor. For example:
```yaml
mass: {value: 10, unit: lb}
```
will be seen by xdyn as:
```cpp
mass = 4.5359237;
```
The previous example:
```yaml
key: {value: 65456, unit: km}
```
could just as easily have been written as:
```yaml
key: {value: 65456, unit: kW}
```
and we would have obtained exactly the same numerical value, even though the physical quantity is not the same: we therefore assume that the user enters data in a consistent manner. Internally, all calculations are performed in units of the International System.

## Outputs

Output generation in xdyn can be configured in two ways:
- either directly from the command line using the `-o` flag
- or in the YAML file, in the `output` section
These two modes can be used together.

### From the Command Line

The `-o <format>` flag allows you to easily generate output, either to a file or to standard output (the terminal) (to chain processes using UNIX pipes “`|`”).

When the user specifies only the extension (for example `-o csv`), the outputs are written to standard output (displayed on the screen). When a full path is given (for example `-o test.csv`), the outputs are written to a file at the specified path. Possible values for `<format>` are:

| `<format>`                  | Description |
|-----------------------------|-------------|
| `csv` or `<filename>.csv`   | Format [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) `-o csv` (to standard output) or `-o test.csv` (to a file)  |
| `tsv` or `<filename>.tsv`   | Format [TSV](https://en.wikipedia.org/wiki/Tab-separated_values) `-o tsv` (to standard output) or `-o test.tsv` (to a file)  |
| `json` or `<filename>.json` | Format [JSON](https://en.wikipedia.org/wiki/JSON) `-o json` (to standard output) or `-o test.json` (to file)  |
| `<filename>.hdf5` or `.h5`  | [HDF5](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) used by Matlab for example. Only writing to a file: `-o test.h5` or `-o test.hdf5` |
| `ws <address>`              | Serialization in JSON format on a websocket. xdyn connects to the address to send outputs (in client mode): see `xdyn-for-me` and `xdyn-for-cs`.  |

When using the command line, the output content cannot be configured, and xdyn writes all available output. For more control, you can use the YAML file, whose content can be configured.

### Via the YAML file

Outputs are specified in the YAML file using the `output` section at the root of the YAML file. Here is an example:
```yaml
output:
   - format: csv
     filename: test.csv
     data: [t, x(ball), ‘Fx(gravity,ball)’]
```
- `format`: `csv` for a text file with columns separated by commas, `tsv` for a text file with columns separated by tabs, or `hdf5` for MatLab .mat files (HDF5)
- `filename`: name of the output file
- `data`: list of columns to write (see below for full description)

### List of possible outputs

#### Time and states

Assuming that the name of the simulated body is `TestShip` (configurable in YAML, section `bodies[0]/name`), the time and states are accessible as follows:

| Var   | Description                                                                                     | Name in YAML    | Unit  |
| ----- | ----------------------------------------------------------------------------------------------- | --------------- | ----- |
| x     | Position of the body frame in the NED coordinate system (X axis, BODY/NED)                      | x(TestShip)     | m     |
| y     | Position of the body frame in the NED coordinate system (Y axis, BODY/NED)                      | y(TestShip)     | m     |
| z     | Position of the body frame in the NED coordinate system (Z axis, BODY/NED)                      | z(TestShip)     | m     |
| u     | Velocity of the ship in the NED coordinate system (X axis, BODY/NED)                            | u(TestShip)     | m/s   |
| v     | Velocity of the ship in the NED coordinate system (Y axis, BODY/NED)                            | v(TestShip)     | m/s   |
| w     | Velocity of the ship in the NED coordinate system (Z axis, BODY/NED)                            | w(TestShip)     | m/s   |
| p     | Angular velocity of the ship around the body X axis (BODY/NED)                                  | p(TestShip)     | rad/s |
| q     | Angular velocity of the ship around the body Y axis (BODY/NED)                                  | q(TestShip)     | rad/s |
| r     | Angular velocity of the ship around the body Z axis (BODY/NED)                                  | r(TestShip)     | rad/s |
| qr    | Real part of the quaternion defining the ship’s orientation in NED frame (BODY/NED)             | qr(TestShip)    | -     |
| qi    | First imaginary part of the quaternion defining the ship’s orientation in NED frame (BODY/NED)  | qi(TestShip)    | -     |
| qj    | Second imaginary part of the quaternion defining the ship’s orientation in NED frame (BODY/NED) | qj(TestShip)    | -     |
| qk    | Third imaginary part of the quaternion defining the ship’s orientation in NED frame (BODY/NED)  | qk(TestShip)    | -     |
| phi   | Roll (heel) angle of the ship relative to the ground (BODY/NED)                                 | phi(TestShip)   | rad   |
| theta | Pitch (trim) angle of the ship relative to the ground (BODY/NED)                                | theta(TestShip) | rad   |
| psi   | Yaw angle of the ship relative to the ground (BODY/NED)                                         | psi(TestShip)   | rad   |

A filtered version of these states is also available by adding the suffix `_filtered` (e.g., `q_filtered`). Note: quaternions are not filtered (but Euler angles are).

For example, to generate a CSV file containing the time, yaw (filtered), and pitch for the ship named `TestShip`, we would use the following section:
```yaml
output:   
  - format: csv     
    filename: example.csv     
    data: [t, y_filtered(TestShip), theta(TestShip)]
```

#### Additional observations from force models

When a force model declares additional observations (`extra_observations`), these are accessible from the `output` section of the xdyn YAML and can therefore be included in the output files. The models that define additional observations are:
* Hydrostatic force model: provides `Bx`, `By`, `Bz`.
* `GM` force model: provides `GM`, `GZ`.
* Hydrodynamic polar force model: provides `alpha`, `U`.
* gRPC models: can define external observations

An external Python gRPC model declaring the following `force` method:
```python
def force(self, states, commands, __):
    """Force model."""
    return {'Fx': 0,
            'Fy': 0,
            'Fz': 0,
            'Mx': 0,
            'My': 0,
            'Mz': 0,
            'extra_observations': {'k': 2, 'harmonic_oscillator_time': states.t[0]}}
```
will make `harmonic_oscillator_time` available.

We can then access these additional outputs as follows:
```yaml
output:
   - format: tsv
     filename: exemple.tsv
     data:
        - 'harmonic_oscillator_time(TestShip)'
```

#### Forces

Force outputs are specified as follows:
- `Fx(model,body,reference)` in N
- `Fy(model,body,reference)` in N
- `Fz(model,body,reference)` in N
- `Mx(model,body,reference)` in N.m
- `My(model,body,reference)` in N.m
- `Mz(model,body,reference)` in N.m

where `model` is the name of the force model (specified in the `model` key of each force model), `body` is the name of the body on which the force acts and `reference` is the reference frame (which can only be `NED`, the name of the body or the name of the force model if its parameterization includes a `frame` key, i.e. for `hydrodynamic polar`, `aerodynamic polar`,`maneuvering`, `wageningen B-series`, `propeller+rudder`, `Kt(J) & Kq(J)` and `grpc`). 

Forces and moments are always expressed at the origin of the relevant frame, including for local NED frames (centered at the ship's center of gravity but with fixed axes in the terrestrial frame) and BODY frames. The sum of the forces applied to the solid can be accessed via the following keys:
- `Fx(sum of forces,body,reference frame)`, for example `Fx(sum of forces,TestShip,NED)` or `Fx(sum of forces,TestShip,TestShip)`
- `Fy(sum of forces,body,reference frame)`, for example `Fy(sum of forces,TestShip,NED)` or `Fy(sum of forces,TestShip,TestShip)`
- `Fz(sum of forces,body,reference)`, for example `Fz(sum of forces,TestShip,NED)` or `Fz(sum of forces,TestShip,TestShip)`
- `Mx(sum of forces,body,reference)`, for example `Mx(sum of forces,TestShip,NED)` or `Mx(sum of forces,TestShip,TestShip)`
- `My(sum of forces,body,reference)`, for example `My(sum of forces,TestShip,NED)` or `My(sum of forces,TestShip,TestShip)`
- `Mz(sum of forces,body,reference frame)`, for example `Mz(sum of forces,TestShip,NED)` or `Mz(sum of forces,TestShip,TestShip)`

A `blocked states` output is also available (only in the reference frame linked to the body). It corresponds to the force required to maintain degrees of freedom in the event of forcing. It can be retrieved with `Fx(blocked states, body, body)` for example.

The sum of Coriolis forces and centripetal forces is referred to as `fictitious forces`. These are forces due to the non-Galilean nature of the reference frame linked to thebody (inertia and Coriolis forces). See Fossen book for details of the calculation. It can be retrieved with `Fx(fictitious forces, body, reference frame` for example.

### Example

To generate an HDF5 file containing the gravitational force acting ona body named `ball` projected in the body's coordinate system, as well as the sum of themoments around the X axis, we would use the following section:
```yaml
output:
   - format: hdf5
     filename: test.h5
     data: [Fx(gravity, ball, ball), Fy(gravity, ball, ball), Fz(gravity, ball, ball), Mx(sum of forces,ball,NED)]
```

#### Commands

The commands for the forces that have them (propeller+rudder, maneuvering,etc.) can also be included in the outputs. The syntax is as follows: `name(command)`. For example, suppose we are using a propeller and rudder model definedby the following YAML:

```yaml
external forces:
  - name: Prop. & rudder
    model: propeller+rudder
    ...
    ...
    ...
```
In this case, the propeller rotation speed and rudder angle can be retrievedusing the following `output` section:
```yaml
output:
   - format: csv
     filename: propRudd.csv
     data: [t, 'Prop. & rudder(rpm)', 'Prop. & rudder(beta)']
```

#### Additional outputs for the HDF5 format

When using the HDF5 format, xdyn allows the following additional outputs:
- `mesh`: the mesh (STL format) is written to the output file (inthe `/inputs/meshes` tree)
- `yaml`: concatenation of YAML files provided to xdyn (`/inputs/yaml/input`)
- `command line`: command line used to launch the simulation
- `matlab/python scripts`: Matlab/Python scripts for processing HDF5 files(in the `/scripts/` directory tree)
- `waves`: free surface elevations on the grid defined in the `outputs` section of the wave models.
- `spectra`: waves spectra (in the `/outputs/spectra/` tree)

For example, to save the mesh and command line (but notthe input YAML) to an output file in HDF5 format, use:
```yaml
output:
   - format: hdf5
     filename: test.h5
     data: [mesh, 'command line']
```
or
```yaml
output:
   - format: hdf5
     filename: test.h5
     data:
       - mesh
       - command line
```

# Xdyn as a server  

`xdyn` can be used as a [Docker](https://www.docker.com/) container, allowing it to be run on any platform. Furthermore, this is currently the only way to use the automatic report generation module described below. To use the `xdyn` image, you must first install Docker and then retrieve the `sirehna/xdyn` image by running:
```bash
docker pull sirehna/xdyn
```

## Description

`xdyn` can run as a server to integrate with other simulation environments.
Compared to a [MEX function](https://www.mathworks.com/help/matlab/matlab_external/introducing-mex-files.html) (MATLAB executable) or an [FMU](https://fmi-standard.org/) (Functional Mock-up Unit), using a server allows `xdyn` to run on a different machine and be accessed by multiple clients.

This setup corresponds to a model exchange** use case (as defined by the FMI standard), not a co-simulation one.
* In **co-simulation**, `xdyn` uses its own solver and returns integrated states at the next step $X(t+dt)$.
* In **model exchange**, `xdyn` only returns the state derivatives $\frac{dX}{dt}$; the client handles integration.

## Protocol

Both “model exchange” and “co-simulation” servers can run in:
* **JSON + WebSocket mode** (default). Uses JSON messages for readability and cross-language support. The protocol is lightweight and ensures each floating-point number is uniquely and accurately represented when converted to text.
* **gRPC mode** (enabled with `--grpc`). Uses a high-performance binary protocol based on `HTTP/2` and [Protocol Buffers](https://developers.google.com/protocol-buffers). It avoids WebSocket masking overhead and supports integration with many [languages and platforms](https://grpc.io/docs/languages/).


## Model Exchange server

In this mode, xdyn only computes the derivative of the 13 ship states but does not perform the numerical integration, which allows the use of an external solver, e.g. Matlab or Simulink.

The server is launched using the executable `xdyn-for-me` (xdyn for Model Exchange) with one or more YAML files as parameters: once launched, this server will therefore simulate only one configuration of the environment and the ship. In concrete terms, the server is launched as follows:
```bash
./xdyn-for-me --port 9002 tutorial_01_falling_ball.yml
```
where `--port` is used to define the port on which the websocket server listens. To launch this server in gRPC mode, replace the previous line with:
```bash
./xdyn-for-me --grpc --port 9002 tutorial_01_falling_ball.yml
```
The complete list of options with their descriptions can be obtained by launching the executable with the `-h` flag. You can then connect to the server address to query it.


## Co-Simulation

The server is launched using the `xdyn-for-cs` executable with one or more YAML files as parameters, a time step and a solver: once launched, this server will therefore only simulate a single configuration of the environment and the ship, using one solver and one time step. In concrete terms, the server is launched as follows:
```bash
./xdyn-for-cs --port 9002 tutorial_01_falling_ball.yml --dt 0.1
```
where `--port` is used to define the port on which the websocket server listens. The complete list of options with their descriptions can be obtained by launching the executable with the `-h` flag. To launch this server in gRPC mode, replace the previous line with:
```bash
./xdyn-for-cs --grpc --port 9002 tutorial_01_falling_ball.yml --dt 0.1
```
Then, you can connect to the server's address to query it.

Description of inputs/outputs for use in “Co-Simulation” $(x(t) -> [x(t), …,x(t+Dt)])$
| Entries            | Type                              | Details    |
| ------------------ | --------------------------------- | ---------- |
| `Dt`               | Strictly positive float           | Simulation horizon (in seconds). The simulation runs from $t0$ to $t0+Dt$, where $t0$ is last element date in the `states` list, in steps of `dt`, where `dt` is specified on the command line. The state t0 is present in both the inputs and outputs, with the same value.  |
| `states`           | List of elements of type "State"  | History of states up to the current time `t`. If the models used do not require a history, this list may have only one element.  |
| `commands`         | List of key-values (dictionary)   | Actuators state at time `t`. Controlled force models at time $t0$ (date of the last element in the `states` list). Most often, corresponds to the actuator model internal state (e.g. rudder or propeller) in xdyn, which dynamics we wish to simulate outside xdyn. |
| `requested_output` | List of character strings         | Values calculated by xdyn to be returned by the server (for example, the components of the forces, using the same syntax as for the ‘output’ section of the input YAML file) |

Example of input:
```json
{
  "Dt": 10,
  "states": [
    {
      "t": 0,
      "x": 0,
      "y": 8,
      "z": 12,
      "u": 1,
      "v": 0,
      "w": 0,
      "p": 0,
      "q": 1,
      "r": 0,
      "qr": 1,
      "qi": 0,
      "qj": 0,
      "qk": 0
    },
    {
      "t": 0,
      "x": 0.1,
      "y": -0.156,
      "z": 10,
      "u": 0,
      "v": 0,
      "w": 0,
      "p": 0,
      "q": 0,
      "r": 0,
      "qr": 0,
      "qi": 0,
      "qj": 0,
      "qk": 0,
    }
  ],
  "commands": {
    "beta": 0.1
  },
  "requested_output": [
    "Fz(gravity,body,NED)",
    "My(non-linear hydrostatic (exact),body,body)"
  ]
}
```

The output is a list of “augmented state” elements containing the state history from $t0$ to $t0+Dt$ in increments of $dt$.

| State   | Type  | Detail                                                                                              |
| ------- | ----- | ----------------------------------------------------------------------------------------------------|
| `t`     | Float | Augmented state date                                                                                |
| `x`     | Float | Position of the body frame in the NED coordinate system (X axis, BODY/NED)                          |
| `y`     | Float | Position of the body frame in the NED coordinate system (Y axis, BODY/NED)                          |
| `z`     | Float | Position of the body frame in the NED coordinate system (Z axis, BODY/NED)                          |
| `u`     | Float | Velocity of the vessel in the NED coordinate system (X axis, BODY/NED)                              |
| `v`     | Float | Velocity of the vessel in the NED coordinate system (Y axis, BODY/NED)                              |
| `w`     | Float | Velocity of the vessel in the NED coordinate system (Z axis, BODY/NED)                              |
| `p`     | Float | Angular velocity of the vessel around the body X axis (BODY/NED)                                    |
| `q`     | Float | Angular velocity of the vessel around the body Y axis (BODY/NED)                                    |
| `r`     | Float | Angular velocity of the vessel around the body Z axis (BODY/NED)                                    |
| `qr`    | Float | Real part of the quaternion defining the ship’s orientation in the NED frame (BODY/NED)             |
| `qi`    | Float | First imaginary part of the quaternion defining the ship’s orientation in the NED frame (BODY/NED)  |
| `qj`    | Float | Second imaginary part of the quaternion defining the ship’s orientation in the NED frame (BODY/NED) |
| `qk`    | Float | Third imaginary part of the quaternion defining the ship’s orientation in the NED frame (BODY/NED)  |
| `phi`   | Float | Roll (heel) angle of the vessel relative to the NED frame (BODY/NED)                                |
| `theta` | Float | Pitch (trim) angle of the vessel relative to the NED frame (BODY/NED)                               |
| `psi`   | Float | Yaw angle of the vessel relative to the NED frame (BODY/NED)                                        |

Example output:
```json
{
  "t": [10,10.1],
  "x": [0,0.0999968],
  "y": [8,8],
  "z": [12,12.0491],
  "u": [1,0.897068],
  "v": [0,0],
  "w": [0,1.07593],
  "p": [0,0],
  "q": [1,1],
  "r": [0,0],
  "qr": [1,0.99875],
  "qi": [0,0],
  "qj": [0,0.0499792],
  "qk": [0,0],
  "phi": [0,0],
  "theta": [0,0.1],
  "psi": [0,0],
  "extra_observations": {
    "Fz(gravity,body,NED)": [2.135e3, 2.135e3],
    "My(non-linear hydrostatic (exact),body,body)": [4.984e4, 5.247e4]
  }
}
```

The meaning of Euler angles depends on the angle convention defined in the `xdyn` input YAML file (see the documentation). This output is provided to assist client applications and is not used internally by `xdyn`. As in the “model exchange” mode, each floating-point number has a unique textual representation. This means:
* Different binary floats always produce different text strings.
* Converting text back to binary restores the original value exactly.

However, the reverse is not guaranteed: converting a text → binary → text sequence may not reproduce the exact same string, only the same numeric value.

The gRPC interface is [described](https://developers.google.com/protocol-buffers/docs/proto3) by :
~~~~{.protobuf}
include({{cosimulation.proto}})
~~~~

# References and conventions

## Reference points

In order to identify and describe the attitude of one or more bodies in space, it is necessary to position them in relation to a reference point.

### Reference point (NED)

The `NED` (North-East-Down) reference frame is used as the reference frame, with a reference point $O$ and a base pointing in the North-East-Down directions. It is used to express the movements of the bodies in the simulation.

### Ship reference frame (mobile or “body” or “resolution reference frame”)

The ship reference frame corresponds to the reference frame attached to the ship during the simulation. The reference point of this frame generally corresponds to the center of gravity
of the ship. The axes of the ship reference frame are as follows:
- $X$ forward
- $Y$ starboard
- $Z$ downward

![“Ship reference frame”](images/ShipFrame.svg)

The equations of motion (fundamental principle of dynamics) are solved at the center of gravity and in the BODY reference frame, i.e., all force vectors are moved to the center of gravity and expressed in the “body” reference frame. Similarly, the inertia and added mass matrices are moved to the center of gravity.

### Local NED reference frame

When exporting wave fields, neither the NED reference frame nor the ship reference frame are perfectly suited: in fact, if the mesh on which the swell is calculated is linked to NED, the ship will eventually leave this zone as it moves. If the wave heights are calculated in the ship reference frame, the area of the grid seen in the NED reference frame will vary depending on the attitude of the ship and, at the limit, for a vertical ship ($\theta=\pi/2$ for example), the projection of the grid is a segment.

We therefore define a “local” NED, i.e., a reference frame centered at the same point as the ship's reference frame but simply translated relative to NED:

![“Local NED reference frame (X,Y plane)](images/local_ned.svg) ![Local NED reference frame (X,Z plane)](images/local_ned2.svg)

This reference frame is named “NED(body)”. Thus, if the ship is called “nav1”, the local NED reference frame will be “NED(nav1)”.


### Ship attitude

The attitude of a body allows us to determine its orientation relative to a reference frame. The position is given by the triplet $\left(X,Y,Z\right)$ and the orientation by a triplet of angles $\left(\phi,\theta,\psi\right)$. The interpretation of this triplet in terms of rotations around the axes $x$, $y$, $z$ depends on the chosen rotation convention. The orientation can also be expressed in different ways, notably with quaternions (which is how it is expressed in the xdyn code).

## Orientation conventions

This section presents the notations used to define the orientation of an element in space from a triplet of angles $(\phi,\theta,\psi)$. By default, Xdyn has the order convention `Z/Y/X` `(3/2/1)`, which needs to be mentioned in every `yaml` file:
```yaml
rotations convention: [psi, theta', phi'']
```

To define the composition of rotations giving the orientation of an element in space from a triplet of angles $\left(\phi,\theta,\psi\right)$, several elements must be defined:
- an angle or axis convention. This allows us to define whether it is the angles or the axes that change for the notation used.
- an internal or external rotation composition. This defines whether the rotation composition is performed relative to a fixed axis system or relative to the newly modified axis system.
- an order in which the rotations are applied. This allows the rotation composition to be completely defined.

## Quaternions

The use of Euler angles poses two main problems:
- Cardan's blockage, on the one hand, which manifests itself as the loss of a degree of freedom when the axes of two of the three rotations defining the transformation from the NED reference frame to the ship reference frame are confused,
- The periodicity of angles, on the other hand, which introduces discontinuities in the states.

A common way to get around these problems is to use quaternions which, at the cost of adding an extra state, allow rotations to be defined unambiguously and uniquely, regardless of the angle convention adopted.

When calculating seakeeping (using a frequency formulation), a linearized reference frame is often used. This reference frame, which may be involved in the link with the hydrodynamic databases (#format-hdb-daqua) derived from the frequency, is calculated as follows. Assuming that the movements are small, a rotation expansion limited to the first order is performed, allowing them to be expressed independently of the main axes linked to the average position of the ship, in any order. This reference frame is not used in the current version of xdyn.

## Ship states

The simulator is multi-body in the sense that several bodies can be simulated at the same time. Thus, several mechanically independent bodies can be modeled, with their hydrodynamic interactions, provided that the interaction model (which can come from a multibody HDB file) is implemented. Currently, no interaction forces or kinematic links are implemented.
Each body has states that allow its movement to be reconstructed exactly. These states are as follows:
- The position of the body relative to the NED origin projected into the body coordinate system is denoted $p^n = [x,y,z]^T$ and is expressed in meters.
- The attitude of the body is denoted $\Theta = [\phi,\theta,\psi]^T$ and is defined in the previous paragraph. In practice, quaternions $q = [q_r, q_i, q_j, q_k]$ are used internally in the simulator for the integration the equations of motion, but the reasoning presented in this documentation can be easily transposed. 
- The translation velocity of the body relative to the fixed NED reference frame, projected into the body reference frame, is denoted $v^b = [u,v,w]^T$ and is expressed in m/s.
- The rotation velocity vector of the “body” reference frame relative to the NED reference frame, projected into the “body” reference frame, is denoted $\omega_{nb}^b = [p,q,r]^T$ and is expressed in rad/s.
- The forces applied to the ship and projected into the “body” reference frame are denoted: $f^b = [X,Y,Z]^T$. They are expressed in N.
- The moments applied to the ship and projected in the “body” reference frame are denoted: $m^b = [K,M,N]^T$. They are expressed in N.m.


## Defining simulated bodies

The `bodies` section of the YAML file contains a list of bodies, each beginning with a dash:
```yaml
bodies:
    - name: ....
      ...
    - name: ....
      ...
```

Each body includes:
- a name (`name` section), 
- optionally a mesh (`mesh` section),
- the position of the `body frame` relative to the mesh (`position of body frame relative to mesh` section),
- its initial conditions (sections `initial position of body frame relative to NED` and `initial velocity of body frame relative to NED`),
- data required for kinetic calculations (section `dynamics`),
- the list of forces to which it is subjected (sections `external forces`),
- optionally, forced states.

### Complete example

```yaml
bodies: # All bodies have NED as parent frame
  - name: TestShip
    mesh: test_ship.stl
    position of body frame relative to mesh:
        frame: mesh
        x: {value: 9.355, unit: m}
        y: {value: 0, unit: m}
        z: {value: -3.21, unit: m}
        phi: {value: 0, unit: rad}
        theta: {value: 0, unit: rad}
        psi: {value: 0, unit: rad}
    initial position of body frame relative to NED:
        frame: NED
        x: {value: 0, unit: m}
        y: {value: 0, unit: m}
        z: {value: -5, unit: m}
        phi: {value: 0, unit: deg}
        theta: {value: -.0058, unit: rad}
        psi: {value: 0, unit: deg}
    initial velocity of body frame relative to NED:
        frame: TestShip
        u: {value: 0, unit: m/s}
        v: {value: 0, unit: m/s}
        w: {value: 0, unit: m/s}
        p: {value: 0, unit: rad/s}
        q: {value: 0, unit: rad/s}
        r: {value: 0, unit: rad/s}
    dynamics:
        hydrodynamic forces calculation point in body frame:
            x: {value: 0.696, unit: m}
            y: {value: 0, unit: m}
            z: {value: 1.418, unit: m}
        centre of inertia:
            frame: TestShip
            x: {value: 0.258, unit: m}
            y: {value: 0, unit: m}
            z: {value: 0.432, unit: m}
        mass: {value: 253.31, unit: tonne} # Caution: 'ton' is the british ton which is 907.185 kg
        rigid body inertia matrix at the center of gravity and projected in the body frame:
            row 1: [253310,0,0,0,0,0]
            row 2: [0,253310,0,0,0,0]
            row 3: [0,0,253310,0,0,0]
            row 4: [0,0,0,1.522e6,0,0]
            row 5: [0,0,0,0,8.279e6,0]
            row 6: [0,0,0,0,0,7.676e6]
        added mass matrix at the center of gravity and projected in the body frame:
            row 1: [3.519e4,0,0,0,0,0]
            row 2: [0,3.023e5,0,0,0,0]
            row 3: [0,0,1.980e5,0,0,0]
            row 4: [0,0,0,3.189e5,0,0]
            row 5: [0,0,0,0,8.866e6,0]
            row 6: [0,0,0,0,0,6.676e6]
    external forces:
      - model: gravity
      - model: non-linear hydrostatic (fast)
    blocked dof:
       from CSV:
         - state: u
           t: T
           value: PS
           interpolation: spline
           filename: test.csv
       from YAML:
         - state: p
           t: [4.2]
           value: [5]
           interpolation: piecewise constant
```

### Naming the solid

The name of the solid is important because when defining a solid, you implicitly define the reference frame attached to it (the “body” reference frame, see [reference frame documentation](#Ship reference frame (mobile or “body”))). You can then refer to it, particularly for post-processing.

### Use of a mesh

For integrated forces on the hull (for example, nonlinear hydrostatic forces and Froude-Krylov forces), it is necessary to define a mesh.

#### Defining the mesh file

The `mesh` section is optional. If you choose to use it, it must contain an [STL](http://fr.wikipedia.org/wiki/Fichier_de_st%C3%A9r%C3%A9olithographie) file name containing the surface mesh of the ship. STL ASCII and STL binary formats are supported. This path must be given relative to the location where the simulator is launched.

For example, if the simulator executable is in the `A/B/C` directory, the `m.stl` mesh is in `A`, and the executable is launched from `B`, we would write:
```yaml
mesh: ../m.stl
```

#### Mesh orientation convention

Although the STL format contains the normal of each face, xdyn does not use this information. Instead, the normal is calculated using the “right-hand rule” (in accordance with the STL standard), i.e., the normal is oriented directly relative to the local basis formed by the vectors between the ordered points of the face.

Furthermore, xdyn assumes that the normals are oriented towards the fluid. A warning is issued if a significant portion of the faces are oriented towards the mesh's barycenter, but this can be the case even when the normals are correctly oriented towards the fluid with complex geometries (several shells, for example). It is therefore up to the user to verify that the normals are correctly oriented towards the fluid.

#### Switching from the mesh coordinate system to the body coordinate system

The origin of the “body” coordinate system (which is the coordinate system in which the force balance is performed) is specified relative to the mesh coordinate system. In practice, $x,y,z$ can define the position of the center of gravity in the mesh coordinate system, and $\phi,\theta,\psi$ define the rotation used to switch from the mesh coordinate system to the body coordinate system (according to the convention chosen in the section `rotations`).

```yaml
position of body frame relative to mesh:
    frame: mesh
    x: {value: 0, unit: m}
    y: {value: 0, unit: m}
    z: {value: -10, unit: m}
    phi: {value: 1, unit: rad}
    theta: {value: 3, unit: rad}
    psi: {value: 2, unit: rad}
```

### `dynamics` fields

The `dynamics` section is used to describe the inertia of the solid. It consists of five subsections:
- `hydrodynamic forces calculation point in body frame` is the `hydrodynamic force calculation point`,
- `center of inertia` (if the “body” reference frame is not at the center of mass),
- `mass` containing the mass of the body in question,
- `rigid body inertia matrix at the center of gravity and projected in the body frame` defining the inertia matrix,
- `added mass matrix at the center of gravity and projected in the body frame` for added masses.

#### Position of the center of inertia

The `center of inertia` section looks like this:
```yaml
center of inertia:
    frame: TestShip
    x: {value: 0, unit: m}
    y: {value: 0, unit: m}
    z: {value: 0, unit: m}
```
The `frame` field must contain either NED, a solid name, or `mesh(<solid name>)` depending on the reference frame chosen to express the coordinates of the center of gravity.

#### Definition of the solid mass

The `mass` section contains the mass of the solid, used in particular for the gravity model:
```yaml
mass: {value: 1000, unit: ton}
```
Please note: if `ton` is specified, the system will use the British ton, which is equal to 907.185 kg.

#### Inertia matrix

The inertia matrix is not normalized.
```yaml
rigid body inertia matrix at the center of gravity and projected in the body frame:
    row 1: [253310,0,0,0,0,0]
    row 2: [0,253310,0,0,0,0]
    row 3: [0,0,253310,0,0,0]
    row 4: [0,0,0,1.522e6,0,0]
    row 5: [0,0,0,0,8.279e6,0]
    row 6: [0,0,0,0,0,7.676e6]
```

The calculations are performed assuming that the terms $a_{ij}$ of the inertia matrix are in SI units, i.e.:
- in $\texttt{kg}$ for the terms $a_{ij}$ with $1\leq i,j \leq 3$,
- in $\texttt{kg}\times\texttt{m}^2$ for the terms $a_{ij}$ with $4\leq i,j \leq 6$,
- in $\texttt{kg}\times\texttt{m}$ for the two extra-diagonal 3x3 blocks representing the cross terms of the inertia matrix.

For this matrix, it is possible to declare the optional key `convention z down` with a Boolean value to indicate whether the matrix is declared in the coordinate system with z down or z up. By default, the xdyn convention of z down is used: `convention z down: true`.

#### Added inertias

The added mass matrix is defined in the same way:
```yaml
added mass matrix at the center of gravity and projected in the body frame:
    row 1: [3.519e4,0,0,0,0,0]
    row 2: [0,3.023e5,0,0,0,0]
    row 3: [0,0,1.980e5,0,0,0]
    row 4: [0,0,0,3.189e5,0,0]
    row 5: [0,0,0,0,8.866e6,0]
    row 6: [0,0,0,0,0,6.676e6]
```

It appears in the `dynamics` section and not in the `external forces` section (even though it is a stress model, proportional to acceleration) because this stress model is treated differently: it appears on the left-hand side of the fundamental equation of dynamics
$$
M\ddot{X} = \sum F_i
$$
for reasons of numerical stability (the force depends on the accelerations that must be calculated by solving the fundamental equation of dynamics). However, the added mass matrix is not equivalent to an additional mass, because the corresponding Coriolis and centripetal terms are not taken into account.

It is also possible to extrapolate the added masses at infinite pulsation from an HDB file. To do this, we write (to read from the file `test_ship.hdb`):
```yaml
added mass matrix at the center of gravity and projected in the body frame:
    from hdb: test_ship.hdb
```

This matrix can also be read from a PRECAL_R file. The section used is `[added_mass_damping_matrix_inf_freq]`, which is present provided that the `calcAmasDampCoefInfFreq` key has been activated (section `sim` > `parHYD` > `calcAmasDampCoefInfFreq` of the PRECAL_R input XML file):
```yaml
added mass matrix at the center of gravity and projected in the body frame:
    from raodb: ONRT_SIMMAN.raodb.ini
```

If the added masses come from a file (PRECAL_R or AQUA+/DIODORE), do not specify the `frame` and `row` keys (the program will stop with an error if you do so, in order to avoid any ambiguity). As with STL files, the path to the file (HDB or PRECAL_R) is relative to the location from which the executable is launched.

In HDB files, the section corresponding to the added masses is `[Added_mass_Radiation_Damping]`, subsections `[ADDED_MASS_LINE_*]` where `*` is 1 to 6 and designates the line of the matrix. The value used by xdyn is the added mass matrix at the minimum period defined in the HDB file (no extrapolation is performed).

In the PRECAL_R files, the added mass matrix at infinite frequency appears in the section [added_mass_damping_matrix_inf_freq]. Since PRECAL_R directly calculates asymptotic values at infinite frequencies, no interpolation or extrapolation is necessary.

When the added mass matrix is declared directly in YAML, as with the inertia matrix, it is possible to declare the optional key `convention z down` with a Boolean value to indicate whether the matrix is declared in the reference frame with z down or z up. By default, the xdyn convention of z down is used: `convention z down: true`.

### Forcing degrees of freedom

It is possible to force the values of the following degrees of freedom: U, V, W, P, Q, R for each body. Although it is theoretically possible to force the attitude and position (x, y, z, phi, theta, psi), xdyn does not allow this because it would also involve forcing the velocities (u, v, w, p, q, r). An additional complexity arises when you want to force Euler angles (for example, a heading $\psi$) since this involves solving a minimization problem to find the quaternions that give the forced Euler angles. Forcing positions, attitudes, and velocities at the same time can lead to inconsistent situations that need to be detected, whereas forcing velocities u, v, w, p, q, r does not present these difficulties.

To force degrees of freedom, add the following (optional) section to the `body` section:
```yaml
blocked dof:
   from CSV:
     - state: u
       t: T
       value: PS
       interpolation: spline
       filename: test.csv
   from YAML:
     - state: p
       t: [4.2]
       value: [5]
       interpolation: piecewise constant
```

The states are either given directly in the YAML file or read from a CSV file.
- `state`: name of the state to force. u, v, w, p, q, or r.

If the state values are in the YAML:
- `value`: Value of the forced state for each instant (in the example above, u=5 for t $\geq$ 4.2).
- `t`: instants at which the state is defined
- `interpolation`: type of interpolation to be performed. `piecewise constant`, `linear`, or `spline`.

If the values are read from a CSV file:
- `filename`: name of the file containing the forced values. The file path is relative to the location from which the simulator is launched.
- `value`: name of the column containing the values to be read
- `t`: name of the column containing the time
- `interpolation`: type of interpolation to be performed. `piecewise constant`, `linear`, or `spline`.

For t values outside the interval [tmin,tmax], the state is assumed to be free (unforced).

When a degree of freedom is forced, its derivative is also forced before the solver is called. The stress models are called with the forced states, and the states are forced again after the solver is called, so as not to integrate the forced states.

It is possible to retrieve the difference between the actual stress and the stress that allows the forces to be maintained in the outputs. In other words, it is possible to retrieve
$$
(M+M_a)\dot{X_{\textrm{blocked}}} - \sum F_i
$$
To do this, the following keys are used in the ‘output’ section (if the body is called 'TestShip):
- `Fx(blocked states,TestShip,TestShip)`
- `Fy(blocked states,TestShip,TestShip)`
- `Fz(blocked states,TestShip,TestShip)`
- `Mx(blocked states,TestShip,TestShip)`
- `My(blocked states,TestShip,TestShip)`
- `Mz(blocked states,TestShip,TestShip)`

It should be noted that these forces are expressed in the BODY reference frame.

## Hydrodynamic calculation reference

The forces of viscous damping and forward resistance are calculated in a reference frame called the **hydrodynamic calculation reference frame**, which is a reference frame translated relative to the body reference frame. The center of this reference frame is The center of this reference frame is a point defined (in the body reference frame) as follows:
- Its abscissa $x$ is that of the center of the surface resulting from the projection of the mesh onto the plane $(x,z)$
- Its ordinate $y$ is zero
- Its altitude $z$ is that of the center of the surface resulting from the projection of the mesh onto the plane $(x,y)$

This point is generally distinct from the center of gravity and the center of volume. It is defined in the section `dynamics/hydrodynamic forces calculation point in body frame` of the YAML file:
```yaml
hydrodynamic forces calculation point in body frame:
    x: {value: 0.696, unit: m}
    y: {value: 0, unit: m}
    z: {value: 1.418, unit: m}
```

We note ${}^{\textrm{local}} T_{\textrm{body}}$ is the transformation used to convert coordinates in the body frame into coordinates of the same point expressed in the hydrodynamic calculation frame. ${}^{\textrm{local}}T_{\textrm{NED}}$ is the transformation used to convert coordinates in the NED frame to coordinates of the same point expressed in the hydrodynamic calculation frame.

This reference frame should be distinguished from the one used in the hydrodynamic database (HDB files), which is used to express radiation damping matrices, stress RAOs (for calculating diffraction stresses), and added masses.

## Rotations and environmental constants

### Rotations

The rotation convention allows you to find the rotation matrix of one coordinate system relative to another, given a triplet $(\phi, \theta, \psi)$.
The convention used is described in the `rotations` section:
```yaml
rotations convention: [psi,theta',phi'']
```
This line is interpreted as follows: given a triplet $(\phi, \theta, \psi)$, the rotation matrices are constructed by first performing a rotation of angle $\psi$ around the Z axis, then a rotation of angle $\theta$ around the Y axis of the previously transformed coordinate system, then a rotation of angle $\phi$ around the X axis of the resulting coordinate system.

If we had written:
```yaml
rotations convention: [z,y',x'']
```
we would first have a rotation of angle $\phi$ around the Z axis, then a rotation of angle $\theta$ around the new Y axis, then a rotation $\psi$ around the new X axis.

Apostrophes are used to indicate compositions of rotations relative to the new axis system, and therefore an internal composition.
Thus `[x,y',z'']` will designate a rotation around X, followed by a rotation around the new Y axis, called Y', and ending with a rotation around the new Z axis, called Z''. The double apostrophe refers to the second reference frame used for the rotation composition.

The `rotations convention` list always has three elements. The second element is always different from the first. The third is either different from the other two or equal to the first.

The convention for aeronautical angles, frequently (and incorrectly) referred to as “Euler angles” (yaw $\psi$, pitch $\theta$, roll $\phi$), is defined as follows:
```yaml
rotations convention: [psi, theta', phi'']
```
The orientation convention used in the [ParaView](http://www.paraview.org) software is given by:
```yaml
rotations convention: [psi,phi',theta'']
```

For more details on angle and axis conventions, refer to orientation conventions.

A reference frame in xdyn is defined based on a known reference frame (NED or body). The change of coordinates from a known reference frame to a new reference frame is defined as follows in the YAML file:
- `frame` the name of the known frame,
- `x` ,`y` ,`z`: the position triplet where each position is defined by the dictionary of keys `value` and `unit`,
- `phi` ,`theta` ,`psi`, the orientation triplet whose interpretation in terms of rotation matrices depends on the chosen orientation convention

```yaml
    frame: NED
    x: {value: 0, unit: m}
    y: {value: 0, unit: m}
    z: {value: 0, unit: m}
    phi: {value: 0, unit: rad}
    theta: {value: 0, unit: rad}
    psi: {value: 0, unit: rad}
```

This description is used in particular to define the change of coordinates between the mesh frame and the body frame (using the key `position of body frame relative to mesh`) and the initial position of the body to be simulated (key `initial position of body frame relative to NED`).

## Wave convention

xdyn uses the convention $Z$ downwards for amplitude. The azimuth or wave direction, denoted by $\gamma$, represents the direction of wave propagation.
Thus, a zero direction indicates wave propagation from south to north. A direction of 90° represents propagation from west to east.

![](images/DirectionHoule.svg)

The different positions of the ship in relation to the swell are described as follows:
- $\gamma - \psi = 0^\circ$: ship with its back to the swell, swell from astern
- $0^\circ < \gamma - \psi < 90^\circ$: Swell coming from the port quarter
- $\gamma - \psi = 90^\circ$: Swell coming from port
- $90^\circ < \gamma - \psi < 180^\circ$: Swell coming from starboard aft
- $\gamma - \psi = 180^\circ$: Ship heading into the swell, swell from the bow
- $180^\circ < \gamma - \psi < 270^\circ$: Swell coming from starboard forward
- $\gamma - \psi = 270^\circ$: Swell coming from starboard
- $270^\circ < \gamma - \psi < 360^\circ$: Swell coming from port forward

# Environment models

Environment models are the wave and wind models (and, eventually, current models) used by xdyn. Currently, only wave and wind models are implemented. Their parameterization is specified in the `environment` section of the YAML input file. It can be empty (for example, in the simple simulation in tutorial 1.

The wave models are used to calculate nonlinear hydrostatic forces (through the elevation of the free surface), Froude-Krylov forces (through dynamic pressure), the calculation of diffraction forces (via frequency) and the rudder model (taking orbital velocities into account).

Wind models are used in particular for sail models and other wind propulsion systems. Currently, only constant wind models are implemented, but turbulence models based on spectral representation will be added in the future.

## Environmental constants

The acceleration due to gravity (denoted by `g`), the volumetric density of water (`rho`) and its viscosity `nu` are constants that are used in several physical models. Therefore, rather than being specified in each model and thus risking inconsistencies, they are listed in the `environmental constants` section, which has the following form:

```yaml
environmental constants:
    g: {value: 9.81, unit: m/s^2}
    rho: {value: 1025, unit: kg/m^3}
    nu: {value: 1.18e-6, unit: m^2/s}
    air rho: {value: 1.225, unit: kg/m^3}
```

In addition, the density of air can be added with the key `air rho`, which is necessary for all aerodynamic models. This data is optional in the absence of aerodynamic models.

These four constants are the set of all environmental constants currently used by xdyn models.

As explained in the remarks on units, the physical dimensions are not checked and are simply converted into units of the international system. If xdyn encounters an unknown unit, it produces an error message such as:

```bash
unknown unit: hhm
```

## Wave models

### Simulation without waves

To simulate a perfectly flat free surface, proceed as follows:

```yaml
    environment models:
      - model: no waves
        constant sea elevation in NED frame: {value: 0, unit: m}
```

`model: no waves` indicates that we want a horizontal free surface, and `constant sea elevation in NED frame` represents the elevation of the free surface in the NED frame.

In this case, the excitation forces (Froude-Krylov and radiation) will be zero.

### Airy wave

A wave can be defined as the sum of several directional spectra, i.e., a power spectrum and a spatial dispersion. To derive the general expression for a wave composed of several spectra, we start with the case of a monochromatic and monodirectional wave.

#### Expression of the wave velocity potential

Let $V(x,y,z,t)=(u,v,w)$ be the velocity of the fluid at the point with coordinates $(x,y,z)$ (in the NED reference frame) and at time $t$.

We assume that the water is non-viscous, incompressible, homogeneous, and isotropic, and we consider an irrotational flow. Assuming irrotational flow implies (according to Poincaré's lemma) that the velocity derives from a potential called $\phi:(x,y,z,t)\mapsto\phi(x,y,z,t)$. By definition, the velocity at any point in the flow is therefore given by:

$$
V(x,y,z,t) = \textrm{grad}{\phi(x,y,z,t)}
$$

The pressure $p$ satisfies Bernoulli's equation:

$$
p + \rho g z -\rho\frac{\partial\phi}{\partial t} + \frac{\rho}{2} V\cdot V = C(t)
$$

where $C:t\mapsto C(t)$ is an arbitrary function of time, so the equation is particularly valid for $C(t)=p_0$ (atmospheric pressure at the surface):

$$
p_0 + \rho g z -\rho\frac{\partial\phi}{\partial t} + \frac{\rho}{2} V\cdot V = p_0
$$

or

$$
g z -\frac{\partial\phi}{\partial t} + \frac{1}{2} V\cdot V = 0
$$

The term $\rho g z$ represents the hydrostatic pressure and the term $-\rho\frac{\partial\phi}{\partial t}$ is the dynamic pressure.
This is the first free surface condition.
We can define the function $F(x,y,z,t)=z-\eta(x,y,t)$
For a particle on the free surface, $F(x,y,z,t)=0$, which implies that its particle derivative is zero:

$$
\frac{DF}{Dt} = \frac{\partial F}{\partial t} + V\cdot \nabla F = 0
$$

or
$\frac{\partial\eta}{\partial t} + \frac{\phi}{\partial x}\frac{\partial\eta}{\partial x} + \frac{\phi}{\partial x}\frac{\partial\eta}{\partial y} - \frac{\partial\phi}{\partial z} = 0$ on $z=\eta(x,y,t)$.

This is the second free surface condition.

By linearizing these two free surface conditions, we obtain:

$$
\frac{\partial \eta}{\partial t} = \frac{\partial\phi}{\partial z}
$$

$$
g\eta - \frac{\partial\phi}{\partial t} = 0
$$

Furthermore, since water is assumed to be incompressible, $\nabla\cdot V= \frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} + \frac{\partial^2\phi}{\partial z^2} = 0$

This is a Laplace equation whose solution is obtained by the method of separation of variables. Several potentials can be solutions. For example:

- $\phi(x,y,z,t) = -\frac{g\eta_a}{\omega}\frac{\cosh(k\cdot(h-z))} {\cosh(k\cdot h)}\cos(k\cdot(x\cdot \cos(\gamma)+ y\cdot \sin(\gamma))-\omega\cdot t+\phi)$
- $\phi(x,y,z,t) = \frac{g\eta_a}{\omega}\frac{\cosh(k\cdot(h-z))} {\cosh(k\cdot h)}\sin(k\cdot(x\cdot \cos(\gamma)+ y\cdot \sin(\gamma))-\omega\cdot t+\phi)$

Here, we choose:

$$
\phi(x,y,z,t) = -\frac{g\eta_a}{\omega}\frac{\cosh(k\cdot(h-z))}
{\cosh(k\cdot h)}\cos(k\cdot(x\cdot
\cos(\gamma)+ y\cdot \sin(\gamma))-\omega\cdot t+\phi)
$$

which is the potential used by the AQUA+ software.
- $h$ is the depth of the fluid (height from the ground to the free surface),
- $\eta_a$ is the amplitude of the swell (in m),
- $x,y,z$ are the coordinates of the point in question, expressed in the NED reference frame,
- $k$ is the wave number, reflecting the spatial periodicity.

#### Relationship between wave number and frequency

There is a relationship between $k$ and $\omega$, called the dispersion relation, which is written as:

$$
\omega^2 = g\cdot k \cdot \tanh(k\cdot h)
$$

where $h$ denotes the water depth and $g$ the acceleration due to gravity. At infinite depth ($k\cdot h > 3$), this relationship tends towards:

$$
\omega^2 \sim g\cdot k
$$

#### Wave elevation

Wave elevation follows from the second free surface condition:

$\eta(x,y,t) = +\frac{1}{g} \frac{\partial\phi(x,y,z=0,t)} {\partial t}
=-\sum_{i=1}^{nfreq} A(\omega_i) \sin(k_i\cdot(x\cdot \cos(\gamma)+
y\cdot \sin(\gamma))-\omega_i\cdot t+\phi_{i})$

where $\gamma$ denotes the direction from which the swell originates, as defined in the section wave convention.

The elevation $\eta$ of the wave at a point $(x,y)$ is a time signal $\eta(t)$. By definition of the plane $z=0$ (average wave elevation), this signal $\eta$ is centered.
It is also assumed to be stationary, which implies that its autocorrelation function $R$ depends only on $\tau$:

$$
R(\tau)=\mathbf{E} (\eta(t)\eta(t+\tau))
$$

The power spectral density $G$ of $\eta$ is equal to the Fourier transform of its autocorrelation function $R$. Since $R$ is even and real, so is $G$, and we usually only consider the positive part (one-sided) by defining the spectral density $S$ as follows:

$$ S(\omega)=\begin{cases} 2G(\omega), & \omega\geq 0\ 0, & \omega<0 \end{cases} $$

We have:

$$
R(\tau) = \frac{1}{2}  \sum_{i=1}^{nfreq} A(\omega_i)^2 \cos(\omega_i \tau)
$$

or we also have:

$$
R(\tau) = \int_0^\infty S(\omega) \cos(\omega\tau)d\omega
$$

from which, by identification:

$$
A(\omega_i)^2=2 S(\omega_i)d\omega_i
$$

We can generalize this formulation by introducing the directional spread $D(\gamma)$ of the swell:

$$
A(\omega,\gamma)^2 = 2 S(\omega)d\omega D(\gamma) d\gamma
$$

We ultimately obtain:

$$
\eta(x,y,t) = -\sum_{i=1}^{nfreq} \sqrt{2 S(\omega_i)d\omega D(\gamma) d\gamma} \sin(k_i\cdot(x\cdot \cos(\gamma)+
y\cdot \sin(\gamma))-\omega_i\cdot t+\phi_{i})
$$

#### Dynamic pressure

The expression for dynamic pressure (pressure fields of the incident wave), used by the Froude-Krylov model, is defined as the total pressure minus the hydrostatic pressure $\rho g z$ and its expression is derived from the first linearized free surface condition:

$$
p_{\textrm{dyn}} = -\rho \frac{\partial \Phi(x,y,z,t)} {\partial t}
$$

or

$$
p_{\textrm{dyn}} = \rho\cdot g
\sum_{i=1}^{nfreq}A(\omega_i,\gamma)
\frac{\cosh(k_i\cdot(h-z))}{\cosh(k_i\cdot h)}\sin(k_i\cdot(x\cdot
\cos(\gamma)+ y\cdot \sin(\gamma))-\omega_i\cdot t+\phi_{i})
$$

- $g$ denotes the acceleration due to gravity (9.81 $m/s^2$)
- $\rho$ is the volume density of the fluid (in $kg/m^3$)

When the depth $h$ is very large compared to $z$, hyperbolic cosines are equivalent to exponentials:

$$
\mathop {\lim }\limits_{x \to \infty } \cosh x = \frac{{e^x }}{2}
$$

We therefore obtain:

$$
p_{\textrm{dyn}}\mathop  \approx \limits_{x \to \infty } \rho\cdot g
\sum_{i=1}^{nfreq}A(\omega_i,\gamma)
e^{-k_i\cdot z}\sin(k_i\cdot(x\cdot\cos(\gamma)+ y\cdot
\sin(\gamma))-\omega_i\cdot t+\phi_{i})
$$

#### Total pressure

It can be shown that the total pressure (the sum of the hydrostatic pressure and the dynamic pressure) is positive.
The reasoning is simple for a single frequency and a single direction, but it can easily be generalized.
For a single frequency and a single direction, we have:

$$
p_{\textrm{tot}} = \rho g z - \rho g \frac{\cosh(k(h-z))}{\cosh(k h)}\eta
$$

Below the free surface, i.e., for $z>0$, we have $h-z<h$, so

$$
0<\frac{\cosh(k(h-z))}{\cosh(k h)}\leq 1
$$

so

$$
 \rho g z - \rho g \frac{\cosh(k(h-z))}{\cosh(k h)}\eta \geq \rho g \left(z - \eta\right)
$$


However, for the calculation, we always consider the submerged part of the hull, so $z\geq\eta$, hence
$$
p_{\textrm{tot}} \geq 0
$$

Above the free surface, we have $\eta\leq z\leq 0$, so $h-z\geq h$ and

$$
 \frac{\cosh(k(h-z))}{\cosh(k h)}\geq 1
$$

However

$$
p_{\textrm{tot}} = \rho g \cdot \left(z -  \frac{\cosh(k(h-z))}{\cosh(k h)} \eta\right)\geq \rho g \eta \left(1- \frac{\cosh(k(h-z))}{\cosh(k h)}\right)
$$

Since

$$
1-  \frac{\cosh(k(h-z))}{\cosh(k h)} \leq 0
$$

and $\eta\leq z \leq 0$ (we are underwater),

$$
\eta \left(1- \frac{\cosh(k(h-z))}{\cosh(k h)}\right)\geq 0
$$

and therefore

$$
p_{\textrm{tot}}\geq 0
$$

#### Irregular swell

The swell velocity potential has so far been expressed for a single frequency and a single direction. It can be generalized for multiple frequencies and multiple directions.

By noting

$$
a_{i,j} = A(\omega_i, \gamma_j) = \sqrt{2 S(\omega_i)d\omega D(\gamma_j)d\gamma}
$$

the irregular wave potential is written as:

$$
\phi(x,y,z,t) = -\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir} a_{i,j} \cdot \frac{g}{\omega_i}\frac{\cosh(k\cdot(h-z))}
{\cosh(k_i\cdot h)}\cos(k_i\cdot(x\cdot
\cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

From this, we can deduce the expression for the elevation $\eta$:

$$
\eta(x,y,t) = \frac{1}{g}\frac{\partial\phi}{\partial t} = -
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}
a_{i,j}\sin(k_i\cdot(x\cdot \cos(\gamma_j)
+ y·sin(\gamma_j))-\omega_i·t+\phi_{i,j})
$$

as well as the expression for the dynamic pressure $p_{\textrm{dyn}}$:

$$
p_{\textrm{dyn}}(x,y,z,t) = ρ·g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}
a_{i,j}\frac{\cosh(k_i\cdot(h-z))}{\cosh(k_i\cdot h)}\sin(k_i\cdot(x\cdot
\cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

#### Orbital velocity

##### Finite depth

The orbital velocity $V(x,y,z,t) = (u,v,w)$ of the swell is defined by:

$$
u = \frac{\partial \phi}{\partial x} = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
\frac{\cosh(k_i\cdot(h-z))}{\cosh(k_i\cdot h)}\cdot\cos(\gamma_j)
\sin(k_i\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

$$
v = \frac{\partial \phi}{\partial y} = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
\frac{\cosh(k_i\cdot(h-z))}{\cosh(k_i\cdot h)}\cdot\sin(\gamma_j)
\sin(k_i\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

$$
w = \frac{\partial \phi}{\partial z} = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
\frac{\sinh(k_i\cdot(h-z))}{\cosh(k_i\cdot h)}
\cos(k_i\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

##### Infinite depth

When $k_i\cdot h >3$, hyperbolic cosines can be considered equivalent to exponentials (relative error less than $2.5\times 10^{-3}$). We can therefore use the following approximation:

$$
u = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
e^{-k_i z}
\cdot\cos(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

$$
v = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
e^{-k_i z}
\cdot\sin(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

$$
w = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
e^{-k_i z}
\cos(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

##### Evolution of orbital velocity on the free surface

The expression for the elevation of the free surface contains a sine term. The orbital velocities in $u$ and $w$ contain cosine terms and are therefore out of phase with the elevation. The $v$ component of the orbital velocity, on the other hand, is in phase with the elevation. The following diagram shows the elevation of the swell (in green) with the orbital velocity vectors (in blue) at several points on the free surface in the (X,Z) plane:

![](images/orbital_velocities.svg)

#### Parameterization of wave models

Airy's directional wave spectra are parameterized as follows:

```yaml
- model: airy
  depth: {value: 100, unit: m}
  seed of the random data generator: 0
  stretching:
     delta: 0
     h: {unit: m, value: 100}
  directional spreading:
     type: dirac
     waves propagating to: {value: 90, unit: deg}
  spectral density:
     type: jonswap
     Hs: {value: 5, unit: m}
     Tp: {value: 15, unit: s}
     gamma: 1.2
```

- `model`: currently, can only be `airy`.
- `stretching`: see the paragraph below.
- `depth`: depth (distance between the bottom and the surface). 0 for the “infinite depth” approximation. Used to calculate the number of waves and therefore to calculate the elevation of the free surface, dynamic pressures, and orbital velocities.
- `seed of the random data generator`: seed used to generate random phases. If `none` is given as the value, all random phases will be zero (used mainly for testing).
- `directional spreading`: directional spreading. See below.
- `spectral density`: spectral power density. See below.

### Spectral power densities

The formulation of wave spectra has been developed semi-empirically since the 1950s. Depending on the spectrum, the sea state can be completely formed (in extreme cases, the spectrum has only one parameter) or a combination of swell and wind sea with six parameters.

The choice of spectrum therefore depends on both the location and the sea state. This choice is very important for predicting the movements of platforms, as the response of the ship will vary depending on the type of sea state. It should be noted that it is not possible to vary the sea state during the same simulation.

#### Dirac

The simplest power spectral density is also the least realistic because it corresponds to a monochromatic swell, i.e., a single sinusoidal function:

$$ \omega_0\in\mathbb{R}^+,\forall \omega\in\mathbb{R}^+, S(\omega) = \begin{cases} 0, & \text{if }\omega\neq \omega_0\ 1, & \text{if }\omega=\omega_0 \end{cases} $$

$\omega_0 = 2\pi f$ is the wave period (in Rad/s).

The corresponding time signal looks like this:
![](images/waveMonochromatique.svg)

The parameters for this spectrum are:

```yaml
spectral density:
    type: dirac
    Hs: {value: 5, unit: m}
    omega0: {value: 15, unit: rad/s}
```

The wave height is given by `Hs` and its frequency by `omega0`. The wave amplitude will be equal to `Hs/2`.

This spectrum is mainly useful for establishing transfer functions or comparing responses on a controlled wave, but it is not representative of real conditions.

#### Bretschneider

The analytical function most often used to represent partially or fully developed sea states was proposed in 1959 by Bretschneider.
Initially, the dependence on the period of the swell was emphasized and expressed as:

$$
S(T)=\alpha\cdot T^3\cdot e^{-\beta T^4}
$$

Today, a frequency formulation is preferred:

$$
 S\left(\omega=\frac{2\pi}{T}\right) = \frac{A}{\omega^5}\cdot e^{-\frac{B}{\omega^4}}
$$

The zero-order moment allows us to obtain a relationship between $A$ and $B$:

$$
m_0 = \int_0^\infty S(\omega) d\omega = \left[-e^{-\frac{B}{\omega^4}}\right]^\infty_0=\frac{A}{4B}
$$

from which

$$
A=4m_0 B
$$

Furthermore, the first derivative of the spectrum is zero for a period $\omega_p$:

$$
 \frac{d}{d\omega}S(\omega) = \frac{A}{\omega^6}e^{-\frac{B}{\omega^4}}\left(\frac{4B}{\omega^4}-5\right)
$$

from which

$$
B=\frac{5}{4}\omega_p^4
$$

and

$$
\omega_p=\left(\frac{4}{5}B\right)^{1/4}
$$

Furthermore, empirical observations show that wave heights are often distributed according to a Rayleigh distribution (the distribution of a vector whose two components follow a normal distribution) with variance $\sigma^2=4 m_0$ and, under this assumption, the wave height $H_S$ corresponding to two standard deviations is:

$$
H_S = 2\sigma = 4\sqrt{m_0}
$$

Furthermore, $\omega_p=\frac{2\pi}{T_p}$

We can thus express $A$ and $B$ as functions of $H_S$ and $T_p$:

$$
A=\frac{5\pi^4H_S^2}{T_p^ 4}
$$

$$
B=\frac{20\pi^4}{T_p^4}
$$

This spectrum looks like this:

![](images/spectrumBretschneider.svg)

Its parameterization in xdyn is achieved using the following YAML:

```yaml
spectral density:
    type: bretschneider
    Hs: {value: 5, unit: m}
    Tp: {value: 15, unit: s}
```

#### Pierson-Moskowitz

In the late 1940s, several weather ships were stationed in the Pacific Ocean and North Atlantic. These ships recorded the weather daily in the form of a weather code. In 1961, Tucker developed a method for obtaining quantitative estimates from these records by correlating the frequency of occurrence of different weather codes with weather observations from several land-based stations. In 1964, Willard Pierson and Lionel Moskowitz at New York University prepared a report for the U.S. Naval Oceanographic Office analyzing a large number of records in the North Atlantic. Only records for fully developed seas were considered, which is a spectrum suited to such sea states. It is written in the form:

$$
S(\omega) = \frac{\alpha\cdot g^2}{\omega^5} \exp{\left(-\beta\left[\frac{g}{U_{19.5}\omega}\right]^4\right)}
$$

where $\alpha = 8.1\cdot 10^{-3}$ denotes the Phillips constant, $g$ the acceleration of gravity, $U_{19.5}$ the wind speed at 19.5 meters above sea level, and $\beta$ is equal to 0.74.

This spectrum is a special case of the Bretschneider spectrum, taking

$$
A=8.1\cdot 10^{-3}\cdot g^2
$$

and

$$
B=0.74\left(\frac{g}{U_{19.5}}\right)^4
$$

Subsequently, Pierson and Moskowitz's data were reanalyzed to establish the following empirical relationship between wind speed and modal wave pulsation:

$$
0.74 \left(\frac{g}{U_{19.5}}\right)^4=\frac{5}{4}\omega_0^4
$$

from which

$$
\omega_p=0.877\frac{g}{U_{19.5}}
$$

An expression for the peak period $\omega_p$ as a function of $H_S$ alone can be obtained using the following relationships, established for the Bretschneider spectrum:

- $m_0=\frac{A}{4B}$
- $\omega_p=\left(\frac{4}{5}B\right)^{1/4}$

Assuming that wave heights follow a Rayleigh distribution, we have:

$$
H_S=4\sqrt{m_0}=4\sqrt{\frac{A}{4B}}
$$

from which

$$
B=\frac{4 A}{H_S^2}
$$

$$
\omega_p=\left(\frac{4}{5}B\right)^{1/4}=\left(\frac{4A}{5H_S^2}\right)^{1/4}=\left(\frac{16}{5}\cdot 8.1\cdot 10^{-3}\right)^{1/4}\sqrt{\frac{g}{H_S}}
$$

or

$$
\omega_p=0.4\sqrt{\frac{g}{H_S}}
$$

This spectrum was the reference spectrum for many years, but it is only valid for fully developed sea states and seas resulting from moderate winds over very large fetches. For more frequent conditions of strong winds over short fetches, particularly in the North Sea, spectra with at least two parameters are more suitable.

This spectrum looks like this:

![](images/spectrumPiersonMoskowitz.svg)

Its parameterization in xdyn is achieved using the following YAML:

```yaml
spectral density:
    type: pierson-moskowitz
    Hs: {value: 5, unit: m}
    Tp: {value: 15, unit: s}
```

#### JONSWAP

The JONSWAP (Joint North Sea Wave Project) spectrum was proposed in 1973 by Hasselmann et al. after analyzing measurements taken during storm formation in the North Sea. More than 2,000 spectra were measured, and a least squares method was used to obtain a spectral formulation. It is valid for limited fetches and uniform wind speeds. The importance of this spectrum stems from the fact that it takes into account the development of waves over a limited fetch on the one hand, and the attenuation of waves in shallow waters on the other. This spectrum is often used by the offshore industry in the North Sea.

$$
S(\omega)=(1-0.287 \log(\gamma))\frac{5}{16}\frac{\alpha}{\omega}H_S^2 e^{-1.25\left(\frac{\omega_0}{\omega}\right)^4}\gamma^r
$$

with

$$
r=e^{-0.5\left(\frac{\omega-\omega_0}{\sigma\omega_0}\right)^2}
$$

and

$$
\sigma=\begin{cases}
0.07, & \omega\leq\omega_0\\
0.09, & \omega>\omega_0
\end{cases}
$$

This spectrum looks like this:

![](images/spectrumJonswap.svg)

Its parameterization in xdyn is achieved using the following YAML:

```yaml
spectral density:
    type: jonswap
    Hs: {value: 5, unit: m}
    Tp: {value: 15, unit: s}
    gamma: 1.2
```

### Directional spreading

#### Dirac

When this spreading is selected, the swell is unidirectional.

```yaml
directional spreading:
    type: dirac
    waves propagating to: {value: 90, unit: deg}
```

The direction of propagation is given by `waves propagating to`, in the NED reference frame (0° corresponds to waves propagating from south to north, 45° to waves propagating from southwest to northeast, -90° to waves propagating from east to west). There are no particular limits for this angle (other than the maximum size of floats).

#### Cos2s

The spread is given by:

$$
\gamma\mapsto \cos^{2s}\left({\gamma-\gamma_0}\right)
$$

where $\gamma_0$ is the direction of propagation, in the NED reference frame (0° corresponds to waves propagating from south to north, 45° to waves propagating from southwest to northeast, -90° to waves propagating from east to west). There are no specific limits for this angle (other than the maximum size of floats).

This spreading is configured as follows:

```yaml
directional spreading:
    type: cos2s
    s: 2
    waves propagating to: {value: 90, unit: deg}
```

The propagation direction $\gamma_0$ is given by `waves propagating to`.

### Swell stretching

#### Description

Airy's formulation is not valid above the plane $z=0$. This means that it cannot be used in a nonlinear formulation where we seek to determine the dynamic pressures and orbital velocities for $z<0$. Stretching models are a workaround that consists of taking as a reference not the plane $z=0$ but the deformed free surface.

#### Use in xdyn

For the record, the wave model is parameterized using YAML of the following type:

```yaml
- model: airy
  depth: {value: 100, unit: m}
  seed of the random data generator: 0
  stretching:
     delta: 0
     h: {unit: m, value: 100}
  directional spreading:
     type: dirac
     waves propagating to: {value: 90, unit: deg}
  spectral density:
     type: jonswap
     Hs: {value: 5, unit: m}
     Tp: {value: 15, unit: s}
     gamma: 1.2
```

In xdyn, stretching is specified in the `stretching` section of the wave models.
The only stretching model implemented is delta stretching and its derivatives (no stretching, linear extrapolation, and Wheeler model).
The `stretching` section contains the `h` and `delta` parameters of the delta-stretching model:
- no stretching: possible if using linear modeling.
  Enter `h: {value: 0, unit: m}` and `delta: 1`.
  Not recommended when using models that rely on orbital velocities (for reasons discussed below),
- linear extrapolation, setting $h$ to the water depth `depth` and $\Delta=1$,
- Wheeler model, if $h$ is equal to the depth `depth` and $\Delta=0$,
- delta stretching for any other value.

#### Theoretical justifications

Under the assumptions of the [irregular linear wave] model detailed above, the orbital velocity
of water particles relative to the NED reference frame (projected onto the
$X$ of the BODY reference frame) is written as:

$$
u = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
\frac{\cosh(k\cdot(h-z))}{\cosh(k\cdot h)}\cdot\cos(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

which, at infinite depth, is written as:

$$
u = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
e^{-k_i z}
\cdot\cos(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

This expression is based on linear theory, which assumes *a priori* a flat free surface, including for the calculation of free surface deformation, which is a quantity like the others (pressures, velocities, potential), resulting from the solution of the problem. The mathematical formulation of the problem that leads to the above expressions

The mathematical formulation of the problem that leads to the above expressions is not valid for z>0 (linearization of the free surface condition ).  A difficulty arises when we want to use this formula in a nonlinear model, i.e., by actually modeling the deformation of the  free surface. 

Indeed, the value of the term $e^{-k_i z}$ is less than 1 for points below the mean level (surface $z=0$), but it increases rapidly for points above this plane , and all the more so as the wave number $k$ increases, while it decreases below the mean sea level. 

Thus, for two points close together on the free (non-horizontal) surface, one at $z>0$ and the other at $z<0$, the orbital velocity will be very different: the contributions of the high-frequency components of the swell will be greatly amplified for the point at $z>0$ and greatly attenuated for the point at $z<0$. 

Particles above the mean sea level (particularly on the wave crests) will thus be seen as oscillating at high frequencies, while those in the wave troughs will oscillate more slowly: the mean sea level therefore acts as a boundary between the amplification and attenuation of high frequencies, which is not physical (but consistent with the initial linearized modeling).

Linear quantities are therefore not defined in deformed areas. To overcome this drawback, we can use so-called “stretching” models, which allow us to recalibrate orbital velocities at the water-air interface (the crest or trough of the waves) in one of the ways described below. 

Some of these methods involve stretching the $z$ axis (hence the name stretching). The following is a non-exhaustive presentation of a few stretching models (linear extrapolation, Wheeler model, and delta stretching).

##### Linear stretching without extrapolation

In addition to the absence of stretching, the simplest model amounts to blocking the orbital velocity above sea level $z=0$:

$$
\forall z\leq 0, u(x,y,z,t) = u(x,y,0,t)
$$

This results in a break in the velocity profile that is not very physical. This model is not implemented in xdyn.

##### Stretching by linear extrapolation

This model amounts to extending the velocity model by a tangent:

$$
u(x,y,z,t) \sim u(x,y,0,t) - z\cdot \frac{\partial u}{\partial z} (x,y,0,t)
$$

This model can be used in xdyn by setting `h` to the water depth
`depth` and `delta: 1`.

##### Wheeler stretching

The orbital velocity is written as:

$$
u = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
f(z)
\cdot\cos(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

with

$$
f(z)=\frac{\cosh(k\cdot(h-z))}{\cosh(k\cdot h)}
$$

After stretching, we want to find the orbital velocity values given by $f$ at the surface (at $z=\eta$xi, where $\eta$ denotes the water height given by the wave model) and at the bottom (at $z=h$):

We are therefore looking for a function $g$ such that:

$$
g(z=\eta)=f(0)
$$

$$
g(z=h)=f(h)
$$

We can construct such a function by taking

$$
g(z) = f(z'(z))
$$

with $z'(\eta)=0$ and $z'(h)=h$.

For example, we can choose a linear function $z\mapsto z'$:

$$
z'(z)=\frac{h}{h-\eta}(z-\eta)
$$

which gives the velocity profile (projected here onto the $X$ axis of the body coordinate system):

$$
u = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
\frac{\cosh\left(k\cdot h\frac{h-z}{h-\eta(x,y,t)}\right)}{\cosh(k\cdot h)}
\cdot\cos(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

The orbital velocity on the other axes is given by similar formulas.

In this model, mass is not conserved because the Laplacian of the velocity potential is not zero. There is therefore no theoretical justification for this stretching model. Its use stems more from its practical interest: it has been experimentally observed that orbital velocities calculated without stretching are further from experimental results than those calculated with stretching.

In the case of Wheeler's model, test campaigns show that the orbital velocities calculated at the peaks are somewhat underestimated compared to measurements.

Since this model is a special form of the delta-stretching model, it can be used in xdyn by setting $h$ to the water depth `depth` and `delta: 0`.

##### Chakrabarti stretching

In this model, only the water depth in the denominator of the function $f$ is affected

$$
f(z)=\frac{\cosh(k\cdot(h-z))}{\cosh(k\cdot h)}
$$

We replace $\cosh(k\cdot h)$ with $\cosh(k\cdot (h+\eta(x,y,t)))$.
On the $X$ axis of the body coordinate system, for example, we obtain the following profile:

$$
u = g
\sum_{i=1}^{nfreq}\sum_{j=1}^{ndir}\frac{k_i}{\omega_i}
a_{i,j}
\frac{\cosh(k\cdot(h-z))}{\cosh(k\cdot (h+\eta(x,y,t)))}
\cdot\cos(\gamma_j)
\sin(k\cdot(x\cdot \cos(\gamma_j)+ y\cdot \sin(\gamma_j))-\omega_i\cdot t+\phi_{i,j})
$$

The velocity on the other axes is given by similar formulas.

Experiments show that, like Wheeler's model, Chakrabarti's model underestimates orbital velocities in the peaks.

Since this model is not derived from the delta-stretching model, it is not available in xdyn.

##### Delta-stretching

This is a generalization of Wheeler's model that allows a continuous transition from the latter to the linear extrapolation model. By adjusting its parameters, three stretching models can be obtained (no stretching, linear extrapolation, and Wheeler's model), which is why it was chosen as the reference model in xdyn.

As with Wheeler's model, the aim is to find the orbital velocity at the surface at the trough and crest of the waves, i.e. at $z=\eta$. The authors of this model, Rodenbusch and Forristal, add two parameters to Wheeler's model:
- A parameter $h_{\Delta}$ that controls the water height over which the stretching is performed
- A parameter $\Delta$ between 0 and 1 (0 for Wheeler's model, 1 for linear extrapolation)

$z'$ varies from $h_{\Delta}$ to $\Delta\eta$ when $z$ varies from $h_{\Delta}$ to $\eta$.

We therefore take:

- For $z>h_{\Delta}$, $z'=z$
- For $z<h_{\Delta}$, $z' =(z-h_{\Delta})\frac{\Delta\eta-h_{\Delta}}{\eta-h_{\Delta}}+h_{\Delta}$
- For $h_{\Delta}=0$ and $\Delta=1$, there is no stretching.
- If $h_{\Delta}$ is equal to the depth `depth` and $\Delta=0$, we obtain the Wheeler model.
- With $h_{\Delta}$ equal to `depth` and $\Delta=1$, we obtain linear extrapolation.


##### Choosing the stretching model

Since stretching models do not really have any theoretical justification, the only way to choose them is to compare them directly with the measured velocity profiles. The test campaigns carried out to date have not made it possible to choose one stretching model over another categorically. This is due both to the difficulty of conducting the experiment under controlled conditions and obtaining a reliable measurement, but also to the importance of nonlinear phenomena, which are absent from stretching models.

The three graphs below show the influence of the stretching model on dynamic pressure (and also show that it is not taken into account in the calculation of orbital velocity).

###### Without stretching

![](images/waves_without_stretching.png)

###### Linear extrapolation

![](images/waves_extrapolation_stretching.png)

###### Wheeler stretching

![](images/waves_wheeler_stretching.png)


### Discretization of spectra and spread

The spread and spectra presented above are continuous. In order to implement them in a computer program, they must be discretized. If we distribute the pulses uniformly over an interval, we introduce a temporal periodicity to the swell (this is equivalent to performing an inverse Fourier transform, which by construction gives a periodic result ). In order to be more representative of real sea conditions, we may wish to break this periodicity by discretizing the pulses randomly. This gives us an aperiodic signal.

The performance of the implementation of wave models is crucial: since the dynamic pressure and static pressure are integrated over all facets of the mesh (in the case of a nonlinear model), these models are evaluated many times per calculation step. Since the number of components summed to calculate the dynamic elevations and pressures is potentially large, only those products $S(\omega_i)D(\gamma_j)$ that contribute significantly to the total energy are selected.

To do this, these products are ranked in descending order and the first $n$ so that their sum represents a predetermined fraction of the total power. In this way, we considerably reduce computational time while maintaining good representativeness of the physics of the problem. However, this technique is not always applicable, depending on the response of interest. Indeed, a small body in the swell can have a response that is greatly affected by components with relatively low energy, for example for wetness or impact problems. Similarly, the local responses of a large body (slamming, forces on appendages, etc.) can be affected by components with low energy.

The discretization is set as follows:

```yaml
discretization:
    nfreq: 128
    ndir: 8
    omega min: {value: 0.1, unit: rad/s}
    omega max: {value: 6, unit: rad/s}
    energy fraction: 0.999
    equal energy bins: true
```

- `nfreq`: number of frequencies
- `ndir`: number of directions
- `omega min`: minimum angular frequency (inclusive)
- `omega max`: maximum angular frequency (inclusive)
- `energy fraction`: the products of power spectrum and directional spread $S_i\cdot D_j$ are sorted in descending order. The cumulative sum is calculated and the process stops when the accumulated energy equals `energy fraction` of the total energy.
- `equal energy bins`: optional parameter that can take the values `true` or `false` (default). When set to `false` (or absent), the pulsations are discretized evenly (the step between two omegas is constant). When set to `true`, the pulsations are discretized so that the integral (using the trapezoidal method) of the spectrum between two successive pulsations is constant.

**⚠  Warning**: for compatibility reasons with previous versions of xdyn, it is possible to use the key `n` instead of `nfreq` and `ndir`: in this case, the number of frequencies and the number of directions will be equal to `n`. However, `n` and `nfreq` or `n` and `ndir` cannot be used together.
The number of lines generated is equal to the product `nfreq × ndir`.

### Outputs

The wave heights calculated on a mesh (defined in a fixed or moving reference frame) can be output. In fact, you can even choose to perform only a wave simulation, without bodies, as described in tutorial 3.

A (Cartesian) mesh is defined on which the swell will be calculated (in the section `environment/model/output`). For example:

```yaml
output:
    frame of reference: NED
    mesh:
        xmin: {value: 1, unit: m}
        xmax: {value: 5, unit: m}
        nx: 5
        ymin: {value: 1, unit: m}
        ymax: {value: 2, unit: m}
        ny: 2
```

- `frame of reference`: name of the reference frame in which the coordinates of the mesh points are expressed.
- `xmin`, `xmax`, `nx`: definition of the discretization of the x-axis. The values range from `xmin` (inclusive) to `xmax` (inclusive) and there are `nx` values in total.
- `ymin`, `ymax`, `ny`: as for x.

In the previous example, the coordinates are given in the NED coordinate system. The mesh has 10 points: (1,1),(1,2),(2,1),(2,2),(3,1),(3,2),(4,1),(4,2),(5,1),(5,2).
The outputs are written to the file and format specified in the [output] section already defined at the root of the YAML file.

We obtain two different results, depending on whether the coordinate system in which they are expressed is mobile or fixed relative to the NED coordinate system. 
Indeed, if the coordinate system is fixed, there is no need to repeat the `x` and `y` coordinates. In the case of a fixed coordinate system, we obtain an output of the form: 
```yaml
waves:
  x: [1,2,3,4,5,1,2,3,4,5]
  y: [1,1,1,1,1,2,2,2,2,2]
  timesteps:
    - t: 0
    - z: [-4.60386,-4.60388,-4.6039,-4.60392,-4.60393,-4.6553,-4.65531,-4.65533,-4.65535,-4.65537]
    - t: 1
    - z: [-3.60794,-3.60793,-3.60793,-3.60792,-3.60791,-3.68851,-3.6885,-3.6885,-3.68849,-3.68849]
```
`x` and `y` denote the coordinates (expressed in meters) in the chosen reference frame (here, the NED) of the mesh points. 
`t` denotes the time at which the wave heights were calculated. `z` is the wave height, i.e., the distance between a point with coordinates (x,y,0) and the same point on the free surface. A positive value indicates a wave below z=0 (trough) and a negative value indicates a value above z=0 (crest). 

If the output reference point is mobile, the result is instead of the form:

```yaml
waves:
  timesteps:
    - t: 0
      x: [1,2,3,4,5,1,2,3,4,5]
      y: [1,1,1,1,1,2,2,2,2,2]
    - z: [-4.60386,-4.60388,-4.6039,-4.60392,-4.60393,-4.6553,-4.65531,-4.65533,-4.65535,-4.65537]
    - t: 1
      x: [2,4,5,6,7,2,4,5,6,7]
      y: [1,1,1,1,1,2,2,2,2,2]
    - z: [-3.60794,-3.60793,-3.60793,-3.60792,-3.60791,-3.68851,-3.6885,-3.6885,-3.68849,-3.68849]
```

### Using an Airy wave model described by a list of lines 

Xdyn allows you to use an Airy wave model described by a list of lines. The advantage of this is that it allows you to implement fully controlled wave models, particularly in terms of phases. To use this modeling, you must declare a section `spectra from a list of rays` in `model: waves`. This section has many similarities with the `spectra` section, with the depth (`depth`) and stretching (`streching`) sections. 

The difference lies in the presence of 
- either the `rays` key indicating the characteristics of the rays in the YAML file
- or the `rays from file` key pointing to a CSV file containing the characteristics of the rays. 

```yaml
environment models:
  - model: waves
    spectra from a list of rays:
      - model: airy
        stretching:
           delta: 0.5
           h: {unit: m, value: 100}
        depth: {value: 1.7, unit: km}
        rays:
          # Two rays with T=8s and T=10s
          a: {values: [0.1, 0.5], unit: m}
          psi: {values: [180.0, 180.0], unit: deg}
          omega: {values: [0.628318, 0.785398], unit: rad/s}
          k: {values: [3.872832, 6.051301], unit: 1/m}
          phase: {values: [50, 90], unit: deg}
      - model: airy
        stretching:
           delta: 0.5
           h: {unit: m, value: 100}
        depth: {value: 1.7, unit: km}
        rays from file: rays.csv
```

The rays provided in a CSV file are described in international units with 5 columns, with: 
- the amplitude `a` in meters (which will generate oscillations between $-a$ and $+a$), 
- the direction of propagation `psi` in radian,
- the angular frequency `omega` in rad/s,
- the wave number `k` in rad/m,
- the phase `a` in radian.

According to the direction of propagation convention:
- a head-on swell will be represented with a direction of propagation equal to $\pi$, or 3.1415926535897931. 
- A following swell will be represented with a propagation direction equal to 0. 
- A swell propagating from the southwest to the northeast will be represented with $\pi/4$, or 0.7853981633974483. 

Here is an example CSV file with two lines (representing a head-on swell):
```
a,psi,omega,k,phase
0.1,3.1415926535897931,0.628318,3.872832,0.8726646259971648
0.5,3.1415926535897931,0.785398,6.051301,1.5707963267948966
```
The `spectra` and `spectra from a list of rays` sections can be used together, resulting in the summation of the spectra.

### Using a remote wave model

xdyn allows wave models to be used on a remote server. The advantage is that you can implement wave models that are not implemented in the xdyn code. These models can be implemented in the computer language of your choice (Python, Java, Go, etc.) and used in the same way as xdyn's “internal” wave models.

#### Technology used

The technology used to do this is called “[gRPC](https://grpc.io/)” and allows you to quickly define services in C++, Java, Python, Ruby, Node.js, C#, Go, PHP, or Objective-C. The interface code is automatically generated for clients written in each of these languages (in the case of xdyn, C++). This results in:
- A single interface definition validated by a compiler
- Generated client/server interfaces (no risk of error on this point)
- Interoperability between systems written in different languages
- A fast communication protocol.

Thus, external wave models that comply with this interface can be used not only by xdyn, but also by client applications written in Python, C++, Java, etc. For example, a wave sensor model could be implemented in Java using an external wave model written in, say, Python.

#### Interface for wave models

The wave model interface definition file is available at the following address: [https://gitlab.sirehna.com/sirehna/waves_gRPC/-/blob/master/wave_grpc.proto](https://gitlab.sirehna.com/sirehna/waves_gRPC/-/blob/master/wave_grpc.proto)
This file is required if you want to implement a remote wave model (a wave server) that can be called by xdyn, but it is not necessary to use an existing wave model that satisfies this interface from xdyn.

#### Configuration in xdyn

A model without parameters running on a server accessible at http://localhost:50001 is configured as follows:

```yaml
- model: grpc
  url: http://localhost:50001
```

If the wave model contains parameters, these must be listed in the xdyn YAML file and are transmitted directly to the server without being interpreted by xdyn. For example, a unidirectional Airy model with a JONSWAP spectrum could be configured as follows:

```yaml
- model: grpc
  url: http://localhost:50001
  Hs: 5
  Tp: 15
  gamma: 1.2
  seed of the random data generator: 0
  waves propagating to: 90
```

#### Example of use

Tutorial 9 details how to implement the simulation.

### References
- *Environmental Conditions and Environmental Loads*, April 2014, DNV-RP-C205, Det Norske Veritas AS, page 47
- *Hydrodynamique des Structures Offshore*, 2002, Bernard Molin, Editions TECHNIP, ISBN 2-7108-0815-3, page 70, 78 pour le stretching
- *Sea Loads on Ships And Offshore Structures*, 1990, O. M. Faltinsen, Cambridge Ocean Technology Series, ISBN 0-521-37285-2, pages 27
- *Seakeeping: Ship Behaviour in Rough Weather*, 1989, A. R. J. M. Lloyd, Ellis Horwood Series in Marine Technology, ISBN 0-7458-0230-3, page 75
- *Offshore Hydromechanics*, 2001, J.M.J. Journée and W.W. Massie, Delft University of Technology, sections 6-20 and 7-11
- *Les états de mer naturels*, 2003, Jean Bougis, Institut des Sciences de l'Ingénieur de Toulon et du Var, Université de Toulon et du Var, pages 07-4/14
- *Sea spectra revisited*, 1999, Walter H. Michel, Marine Technology Vol. 36 No. 4, Winter 1999, pp. 211-227
- *Air-Sea Interaction: Instruments and Methods*, F. Dobson, L. Hasse, R. Davis, p. 524
- *Proposed Spectral Form for Fully Developed Wind Seas Based on the Similarity Theory of S. A. Kitaigorodskii*, Pierson, Willard J., Jr. and Moskowitz, Lionel A., Journal of Geophysical Research, Vol. 69, 1964, p.5181-5190
- http://web.mit.edu/13.42/www/handouts/reading-wavespectra.pdf
- *A Fourier approximation method for steady waves*, 1981, Rienecker, M.M. and Fenton, J.D., Journal of Fluid Mechanics
- *A new numerical method for surface hydrodynamics*, 1987, West, B.J. and Brueckner, R.S and Janda, M. and Milder, M. and Milton R.L, Journal of Geophysics Research

## Wind models

The only wind models currently implemented in Xdyn are ‘static’ models: they vary the wind in space but not in time. More specifically, they define a wind profile that changes the wind speed with altitude (but not its direction).

### Simulation without wind

To run a simulation without wind, simply specify the `no wind` model in the `environmental models` section, as follows:

```yaml
  - model: no wind
```

Note that this model is the default wind model. It will therefore be present in all cases if no other wind model is defined.

### Uniform wind

The simplest wind model is the uniform wind model, which results in identical velocity at all points in space and constant over time. Such a model is configured as follows:

```yaml
  - model: uniform wind
    velocity: {unit: m/s, value: 8}
    direction: {unit: deg, value: 135}
```

The wind direction follows the same convention as for swell.

### Power law

#### Formulation

The power law for wind speed profiles describes how wind speed varies with altitude `z`:

$$
U(z) = U_r\cdot(\frac{z}{z_r})^\alpha
$$

where $U_r$ is the average reference speed at altitude $z_r$, and $\alpha$ is an empirical coefficient that depends in particular on the roughness of the terrain. On land, it is generally set to $0.143$, but at sea a value of $0.11$ is more appropriate.

#### Configuration

The power law wind speed profile is configured as follows:

```yaml
  - model: power law wind profile
    velocity: {unit: m/s, value: 8}
    direction: {unit: deg, value: 135}
    reference height: {unit: m, value: 10}
    alpha: 0.11
```


### Logarithmic profile

#### Formulation

The logarithmic law for wind speed profile describes how wind speed changes with altitude `z`:

$$
U(z) = \frac{u_\star}{\kappa} ln(\frac{z-d}{z_0})
$$

where $u_\star$ is the friction velocity, $\kappa$ is the Von Karman constant ($~0.41$), $d$ is the zero velocity plane (altitude at which the wind speed is zero) and $z_0$ is the roughness length.

If the velocity $U_r$ is known at an altitude $z_r$, we can deduce the velocity at any other altitude:

$$
U(z) = U_r\cdot\frac{ln((z-d)/z_0)}{ln((z_r-d)/z_0)}
$$

This description was chosen for the model implemented in Xdyn, with a zero velocity plane at zero altitude ($d = 0$, a realistic assumption at sea).

The roughness length $z_0$ can be related to the friction velocity $u_\star$ using models such as Charnock or Volkov (the Volkov model takes swell into account for sea roughness). In Xdyn, the choice of the value of $z_0$ is left to the user. Values between $0.001m$ and $0.005m$ are common at sea, with a value of $0.002m$ that can be used as default.

#### Configuration

The logarithmic wind speed profile is configured as follows:
```yaml
  - model: power law wind profile
    velocity: {unit: m/s, value: 8}
    direction: {unit: deg, value: 135}
    reference height: {unit: m, value: 10}
    roughness length: {unit: m, value: 0.002}
```

### References

- [*Wind profile power law*](https://en.wikipedia.org/wiki/Wind_profile_power_law)
- [*Log wind profile*](https://en.wikipedia.org/wiki/Log_wind_profile)
- [*Roughness length*](https://en.wikipedia.org/wiki/Roughness_length)
