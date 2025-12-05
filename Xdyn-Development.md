At the root of the xdyn repository are the following shell scripts:

- `gdb.sh`: launches executable under GDB. Once compiled in debug mode (e.g. with `./ninja_debug.sh executable`), simply run `./gdb.sh executable` from root to initiate a GDB session on `executable` (which can be `xdyn` or `run_all_tests`).
- `ninja_debian.sh`: compiles in release mode for Linux. For example, `./ninja_debian.sh xdyn` or `./ninja_debian.sh run_all_tests`.
- `ninja_debug.sh`: compiles in debug mode (Linux only). For example, `./ninja_debug.sh xdyn` or `./ninja_debug.sh run_all_tests`.
- `run_all_tests_debian.sh`: launch unit tests (on Linux). You can add [Google Test flags](https://github.com/google/googletest/blob/main/docs/advanced.md#running-a-subset-of-the-tests). Must run `./ninja_debian.sh run_all_tests` first.
- `run_all_tests_valgrind.sh`: Runs tests within [Valgrind](https://valgrind.org/) to detect memory issues. Must run `./ninja_debug.sh run_all_tests` first.


# Module mapping

The code has been divided into directories, which we will refer to here as `modules`. The inclusion of code in a module depends on two criteria:
- What the code in question does (each module must be functionally coherent)
- The dependencies of the code (dependencies between modules must be minimized)

Here is a description of the xdyn modules:
| Module                     | Description                                                                         |
|----------------------------|-------------------------------------------------------------------------------------|
| `core`                     | Computational core describing the behavior of the tool during simulation            |
| `environment_models`       | Wave models                                                                         |
| `exceptions`               | Error handling                                                                      |
| `executables`              | Main programs (xdyn-for-me, xdyn-for-cs, xdyn, gz)                                  |
| `external_data_structures` | Image data structures from YAML files.                                              |
| `external_file_formats`    | Reading external files (hdb, stl)                                                   |
| `force_models`             | Force models                                                                        |
| `gz_curves`                | Calculating GZ and GM                                                               |
| `hdb_interpolators`        | Extraction of information from PRECAL_R and HDB files (AQUA+)                       |
| `interface_hdf5`           | Writing of HDF5 files                                                               |
| `mesh`                     | Calculations on meshes (ship/free surface intersection, iteration on facets)        |
| `observers_and_api`        | Definition of outputs during simulation (CSV, HDF5, websocket, etc.)                |
| `listeners_and_controllers`| Reading of command files, controllers, and wave spectra                             |
| `test_data_generator`      | Generation of test data (used in particular to generate tutorials)                  |
| `yaml_parser`              | Interpretation of generic parts of YAML (eg. the definition of bodies and outputs). |
| `wrapper_python`           | Files required for creating the Python interface to the xdyn API                    |

Each module contains:
- A `CMakeLists.txt` file that specifies how the module should be compiled, its dependencies, etc.
- An `inc` directory containing header files (interface, API)
- `unit_tests` (_optional_) (which in turn contains a `CMakeLists.txt` file, an `inc` directory, and a `src` directory) stores unit tests. 

# Simulation process

The diagram below shows the list of tasks that the simulator will perform between the moment the user enters the command line and the end of the calculations:
* **Retrieving arguments**: the program reads the arguments provided by the user on the command line.
* **Opening files**: the contents of the command files and the YAML file(s) are read (without being interpreted at this stage).
* **Creating the system to be simulated**: the contents of the files are interpreted and the internal data structures used for the simulation are created.
* **Creation of observers**: observers allow actions to be performed during simulation (saving states, plotting, etc.).
* **Simulation**: the simulation itself uses the solver and the data structures built previously.

The module concerned is `executables`. The files concerned are:
- `simulator.cpp`: main file containing `main`
- `utilities_for_InputData.cpp`: reads the command line using `boost::program_options`
- `simulator_run.cpp`: high-level function reading the command line, opening files, creating the system, observers and the simulation.

## Creating the system to be simulated

The system is created in two steps by the `get_system` function in the `simulator_api.cpp` file of `observers_and_api` module :
- `get_system` calls the main YAML parser (`SimulatorYamlParser` class).
- `get_builder` creates the system (`SimulatorBuilder` class).

### Main YAML parser

The class `SimulatorYamlParser` is responsible for building a tree structure of type `YamlSimulatorInput`, which is the image of the entire input YAML file.

The main parser does not concern itself with the specific YAML of the effort models and wave models: this is stored as a character string and parsed later by each module. The underlying idea is that effort models are part of the code that is likely to evolve (potentially independently to meet the specific internal needs of each partner), while the description of the bodies evolve.

As a result, YAML is parsed in two stages, first the common parts and then the effort and environment models. This architecture allows all the processes related to a particular model to be grouped together in a single class.  Thus, when working on the Wageningen model, for example, we use the `WageningenControlledForceModel` class from the `force_models` module, which contains, in addition to the specific force model for Wageningen propellers, a static `parse` method. This avoids having to work on two separate modules when updating the model.

### System construction

The `SimulatorBuilder` class is responsible for constructing the system to be simulated. This class does not know any of the force and environment models and does not know how to construct them from YAML: this responsibility falls to the parsers specific to each model. In order for the `SimulatorBuilder` class to be aware of these specific parsers, it must be configured, which is the role of the `get_builder` function, defined in the `simulator_api.cpp` file of the `observers_and_api` module. It contains instructions such as:
```cpp
SimulatorBuilder builder(yaml, t0, command_listener);
builder.can_parse<DefaultSurfaceElevation>()
       .can_parse<BretschneiderSpectrum>()
       .can_parse<JonswapSpectrum>();
```
`can_parse` is a method template, defined in the `SimulatorBuilder.cpp` file of the `core` module. Its responsibility is to add a parser to the list of parsers in `SimulatorBuilder`.

#### Environment construction

The `SimulatorBuilder::build_environment_and_frames` method constructs the environment. It begins by storing constants read directly from the YAML, then it constructs the wave model and the `Kinematics` object that will be used to make the reference frame changes.

The method for building the wave model is as follows (`SimulatorBuilder::get_wave`):
- A list of models (i.e., a name and a string containing the YAML configuration for that model) is retrieved from the YAML file.
- For each model, we call the `try_to_parse` method of each wave parser (inserted by `can_parse` described above). This method returns a `boost::optional<SurfaceElevationPtr>` that contains either a wave model if the parser has successfully interpreted the character string, or nothing otherwise.
- If the loop ends without any parser having successfully interpreted the YAML string, an error is returned.

This construction scheme is used for all other models (uncontrolled and controlled forces).

#### Construction of forces

Controlled and uncontrolled forces are constructed using the same mechanism, so we will only discuss uncontrolled forces here, which are constructed using the `SimulatorBuilder::get_forces` method:
- For each body defined in the YAML file, the `SimulatorBuilder::forces_from` method is called, providing it with the previously constructed environment model (because the constructor is called with the environment model).
- For each body defined in the YAML file, we call the `SimulatorBuilder::forces_from` method, providing it with the environment model built previously (because the constructor of each force model needs the environment since it is owned by each model).
- The `SimulatorBuilder::forces_from` method loops over all force models (i.e., at this stage, a name and a character string containing the configuration YAML) and calls the `SimulatorBuilder::add` method.
- The latter loops over all uncommanded effort parsers, in the same way as `SimulatorBuilder::get_wave`, calling `try_to_parse` on each one. The result is a `boost::optional<ForcePtr>` that contains either an effort model or nothing, depending on whether the parser was able to interpret the character string.

#### Construction of the bodies to be simulated

The bodies to be simulated are constructed in the `SimulatorBuilder::build` method, simply by invoking the constructor of the `Sim` class, providing it with the previously constructed objects (controlled and uncontrolled forces, environment, and controls).

## Creation of observers

The role of observers is to perform actions such as serialization in different formats, given the state of the system. The design is constrained by:
- supporting multiple parallel serializations, possibly serializing different things in each while processing them homogeneously,
- requiring only one code location to make an internal variable serializable,
- requiring only one location when adding a new serialization type.

The observer API is described in an abstract class (`Observer`) defined in the `core` module. All pure virtual methods are protected: derived classes cannot change the order in which these methods are called. Two design elements are essential in the `Observer` class:
1. Initialization is separate from serialization. 
2. Virtual functions do not directly perform serialization or initialization: they return functions that will perform these tasks. 

This design complicates interventions in how the solver calls serialization, since it may require modifying the SSC code and each observer, as occurred when adding controllers and correcting force serialization. In practice, the workflow is:
- The user defines desired serializations in the YAML file's output section.
- After creating the system, the `run_simulation` function in `simulator_run.cpp` creates observers using `get_observers`.
- This function parses the `output` section and returns a list of `YamlOutput` data structures.
- Any command-line observers (specified with `-o`) are added to this list.
- Finally, `get_observers` builds the observer list using the `ListOfObservers` constructor.

The `ListOfObservers` class is an observer (in the `ssc::solver::quicksolve` sense) but does not derive from `Observer`. It simply has `observe_(before/after)_solver_step` methods that take the system and current time, then call the corresponding methods of each contained observer. 
Since serialization only observes variable states without calling force models (to avoid costly calls), timing is critical. If forces are observed after the stepper, values correspond to intermediate states (e.g., t+dt/2 and $x+h\cdot\frac{k}{2}$ for RK4). A cache system (memoization) avoids double evaluation by reusing force evaluations from just before observation for the stepper's first step.

The `Observer::observe_(after/before)_solver_step` methods first make time available via `write`, then request all serializable values using `Sim::output`, which calls each force model's and body's `feed` method. These `feed` methods provide all serializable values—for force models, this includes Fx, Fy, Fz, K, M, N, plus any `extra_observations`. 
No values are actually written at this stage, the observer only contains values that can be serialized. Actual serialization is controlled by the last two calls in `Observer::observe`: `initialize_everything_if_necessary` (called once before the first time step) and `serialize_everything` (called systematically). The latter loops over the serialization list (defined at observer construction), searches the function dictionary (filled by `write` calls from each model) for a serialization function, and calls it  throws an exception.

The following observers are implemented:
- CSV
- HDF5
- TSV
- std::map (used only for internal unit tests)
- JSON
- Websocket

## Calling the solver

The simulation itself uses `ssc::solver`, a thin interface layer around `boost::odeint`. The command that runs the simulation is called `quicksolve` and is located in the `simulator_run.cpp` file in the `executables` module:
```cpp
ssc::solver::quicksolve<Stepper>(system, scheduler, observer);
```
Here is a brief description of the parameters (detailed information on how the solver works can be found in the user documentation).
To calculate the system states, the `Stepper` only needs the derivatives of the states. It is the responsibility of the `Sim` class to provide them.

| Parameter   | Description                                                                                                           |
|-------------|-----------------------------------------------------------------------------------------------------------------------|
| `Stepper`   | Solver to use (eg. `ssc::solver::EulerStepper` is an alias for `boost::numeric::odeint::euler<std::vector<double> >`) |
| `system`    | Object with a method `void operator()(... x, ... dxdt, ... t)`. Here, from the `Sim` class.                           |
| `scheduler` | Object derived from the `Scheduler` class.                                                                            |
| `observer`  | Object derived from the `Observer` class.                                                                             |

The solver has two responsibilities:
- calling the observer at the end of each time step, providing it with the system and the current time,
- calculate the value of the system states at each time step by moving from one time to the next using the `Stepper`.

## How the `Sim` class works

### Calculating the derivative of the system states

This calculation is controlled by the `Sim::operator()` method, which is called by the Stepper. This method performs four actions:
1. Updates the bodies (in the manner described below)
2. Calculates the sum of the forces applied to each body
3. Calculates the derivatives of the states
4. Normalizes the quaternions

#### Updating the bodies

`Sim::operator()` calls the `update` method of each body. This method:
- Updates the transformations from NED to BODY
- Records the new state value provided by `Sim`
- Updates the intersection of the solid mesh with the free surface (if applicable)
- Calculates the projection of the z-axis of the BODY coordinate system onto the mesh coordinate system (for wave calculations)

The `Body` class is an abstract class (`update_intersection_with_free_surface` is pure virtual) from which two subclasses are derived: `BodyWithSurfaceForces` and `BodyWithoutSurfacesForces`. The update of the intersection of the mesh and the free surface is only done in the `BodyWithSurfaceForces` class and is delegated to the `MeshIntersector` object.

The role of the `MeshIntersector` class, defined in the `mesh` module, is to be able to iterate over the submerged or emerged facets of the mesh. This functionality is used by surface forces (`ExactHydrostaticForceModel`, `FastHydrostaticForceModel`, and `GMForceModel`) to integrate the forces on the hull (performed by the method `SurfaceForceModel::operator()` defined in the `core` module).

`MeshIntersector` is a class whose performance is critical to the overall speed of the simulation. To achieve acceptable computation times, a trade-off was made in favor of optimization with fairly low-level code. This is therefore the most difficult code to understand in the simulator, particularly the `MeshIntersector::split_partially_immersed_facet_and_classify` method.

#### Calculation of the sum of forces applied to each body

The force balance is performed by the `Sim` class (method `Sim::sum_of_forces`) and includes the following steps:
- Calculation of centripetal and Coriolis forces (performed in the SSC, i.e., SIREHNA's prior knowledge library)
- Updating the force models with the new states (calling the `update` method of each force model, which calculates the force model)
- If necessary, changing the reference frame to express all forces in the reference frame used to resolve the fundamental principle of dynamics
- Incrementing the sum of forces
- Calculating the projection of the sum of forces in the NED reference frame

This calculation has not been integrated into the `Body` class in order to limit its responsibility to managing the states and mesh of the body. Strictly speaking, it even falls outside the scope of the `Sim` class, and it would be justified to create a new class to perform it.

#### Calculation of state derivatives

This calculation is assigned to the `Body` class (method `Body::calculate_state_derivatives`). The only special feature of this calculation is the last step: forcing the states. Since the time integration algorithm used in the simulator does not perform constrained solving, we cannot force all states and only force the derivatives. This forcing is the responsibility of the `BlockedDOF` class defined in the `core` module.

Forcing is performed in two stages:
1. Forcing states (performed by `BlockedDOF::force_states` called by the `Body::update_body_states` method)
2. Forcing derivatives (performed by `BlockedDOF::force_states` called by the `Body::calculate_state_derivatives` method)

### Preparing observations

In addition to calculating the derivative of states, the `Sim` class must also prepare data for observers. This task is performed by the `Sim::output` method. The purpose of this method is to provide each observer with the values of all variables exported by the system. It thus passes the observer in question through all effort models (controlled and uncontrolled) and all simulated bodies (to retrieve the states). In addition, it calculates the difference between the sum of the calculated forces and the forces that must actually be applied to maintain the forcings.


# Compiling and CI

The Linux virtual machine provided is already preconfigured for compiling the simulator. However, here are the instructions for compiling from a blank machine. The first step is to unzip the `tgz` file containing the source code. This will create a folder that we will refer to as `XDYN_ROOT`.

- From the `XDYN_ROOT/code` folder, create a `build` directory
- Go to `XDYN_ROOT/code/build`
- On Windows (MinGW), run `cmake -G “MSYS Makefiles” ..`
- On Linux, `cmake ..` You can also choose to use Ninja (faster than Make) by specifying `-G Ninja`
- Run `make`

You can then run the unit tests: `./run_all_tests`. The documentation is built by: `make doc`. You can create an installation program by doing: `make package`

The xdyn source code is versioned under [Git](http://www.git-scm.com). The continuous integration server [Gitlab](https://gitlab.com/sirehna_naval_group/sirehna/xdyn/-/pipelines) has the following responsibilities:
* Retrieving the source code from the Git repository
* Compiling the code
* Generating user documentation and developer documentation
* Running unit tests
* Calculating code metrics (test coverage, number of tests, etc.)
* Detect memory issues (using valgrind)
* Create an installation program
* Make this installation program available

Git branches are used as follows:
* Each new feature is developed in a specific branch that is intended to contain only a limited number of commits (a few dozen at most) and to be used for no more than ten days. These “feature branches” are linked to a Gitlab issue.
* Commits cannot be made directly to the master branch.
* With each push, the integration server launches all of the steps described above
* If successful, a maintainer performs a code review (Merge Request) on the feature branch, then, if necessary, waits for feedback from the continuous integration server following their modifications
* When all comments from the code review have been addressed and the continuous integration pipeline has passed, the maintainer merges the feature branch into the main `master` branch.

The advantage of this process is that it isolates errors in the feature branches. This means that developers are not affected by errors made on branches they are not working on. During development, developers must regularly rebase on `master` (on which no one commits) to ensure they have the latest updated version.


# Tutorials

## Adding a force model

- Create the source files (hpp and cpp) in the `inc` and `src` directories (respectively) of the `force_models` directory
- Also create (not essential, but strongly recommended) the unit test files in the `unit_tests` subdirectory.
- Add these files to `CMakeLists.txt` (one in the `force_models` directory and one in the `force_models/unit_tests` directory). This is sufficient to both request compilation of the tests and include them in the X-DYN test suite.

You must then decide on the type of force:
- Surface force model acting on the submerged part (e.g., hydrostatic): derived from `ImmersedForceModel`
- Surface force model acting on the emerged part (e.g., wind): derived from `EmergedForceModel`
- Non-surface force model: derived from `ForceModel`

The force model documentation must be placed in the Markdown file `XDYN_ROOT/doc/user_en/modeles_efforts.md`.

Next, you must:
- write a parser (if the model requires parameters)
- if necessary, define its commands

### Common provisions for all force models

#### Compliance with the interface

Any class derived from `ForceModel` must implement the following elements:
- a static method `std::string model_name()` which must return the name of the model as it will be entered in the YAML file;
- a constructor that takes at least the name of the body and the environment as parameters (this constructor is called by the static method `ForceModel::build_parser`), but whose complete signature depends on the presence of a parser (see following sections);
- the function for calculating the force tensor.
~~~~~~~~ {.cpp}
Wrench get_force(const BodyStates&, const double, const EnvironmentAndFrames&, std::map<std::string,double>) const override;
~~~~~~~~
In addition to these elements, the class can optionally implement the following methods:
- If the function uses the state history, an implementation of `double get_Tmax()` so that the simulator knows how long to keep it in memory;
- A method `void extra_observations(Observer&)` in case the model exports values in addition to the force tensor (exported by default).

The `ForceModel` class does not provide any services or members to its derived classes, not even the description of the environment.

#### Data available for force calculation

For model implementation, the class has access to the current time, a description of the environment (`EnvironmentAndFrames`), the required command values, and a `BodyStates` object containing:
- The thirteen body states
- The mesh (if applicable)
- The inertia matrices
- Functions for converting quaternions to angles given a certain convention
- A `MeshIntersector` object for accessing submerged and/or emerged facets
- The coordinates of a few specific points (point of resolution of the dynamics equations, center of the mesh reference frame, hydrodynamic calculation point)

The `EnvironmentAndFrames` object, which is used to describe the environment, contains the various environment variables defined in the input YAML file, as well as the wave and wind models (if applicable).

#### Format for returning the calculated force

The `get_force` method must return an object of type `Wrench` that defines the force tensor. This object contains the following information:
- The 3 force components
- The 3 moment components
- The name of the force expression reference frame
- The point of application of the force (`ssc::kinematics::Point` object)

The force model is free to express the force in the reference frame and at the point of application of its choice. The parent class `ForceModel` is responsible for providing the simulator with a force in the body reference frame and at the point of resolution of the dynamics equations.

However, the force expression frame (as well as the point of application) must be known to the simulator. If the force model uses its own expression frame, it must be provided to the `ForceModel` constructor in the form of `YamlPosition` (`internal_frame`):
```cpp
ForceModel(const std::string& name, const std::vector<std::string>& commands, const YamlPosition& internal_frame, const std::string& body_name_, const EnvironmentAndFrames& env);
```
If the force model expresses the force in a known frame (body frame, “NED” frame, mesh, or “local NED”), it does not need to provide a `YamlPosition` to the constructor of `ForceModel`:
```cpp
ForceModel(const std::string& name, const std::vector<std::string>& commands, const std::string& body_name_, const EnvironmentAndFrames& env);
```

### Definition of a parser (for models with parameters)

#### Definition of a force class that does not require a parser

The simplest case is obviously when no parser is needed. An example of such a model is `GravityForceModel`. In this case, the constructor must respect the following signature:
~~~~~~~~ {.cpp}
GravityForceModel(const std::string body_name, const EnvironmentAndFrames& env);
~~~~~~~~

#### Defining a force class that requires a parser

An example of a case with a parser is `GMForceModel`. Such a model must implement a static method `parse(const std::string&)` which takes as a parameter the section of the corresponding input YAML file and parses it into a data structure specific to it (which we will call `Input` in this example).
```cpp
static Input parse(const std::string& yaml);
```

The required constructor has a slightly different prototype since it must take the `Input` structure as its first parameter:
```cpp
GMForceModel(const Input& input_data, const std::string body_name, const EnvironmentAndFrames& env);
```
**The return type of the `parse` function must be the same as the type of the first parameter of the constructor!**

### Command specification (for controlled force models)

The force class constructor simply provides the `ForceModel` constructor with a list of the commands it needs as a second parameter:
```cpp
ForceModel(const std::string& name, const std::vector<std::string>& commands, const YamlPosition& internal_frame, const std::string& body_name_, const EnvironmentAndFrames& env);
ForceModel(const std::string& name, const std::vector<std::string>& commands, const std::string& body_name_, const EnvironmentAndFrames& env);
```
For example:
```cpp
SimpleHeadingKeepingController::SimpleHeadingKeepingController(const Input& input_data, const std::string& body_name_, const EnvironmentAndFrames& env_) :
        ControllableForceModel(
            input.name,
            {“psi_co”}, // ‘psi_co’ is the only command needed by SimpleHeadingKeepingController
            YamlPosition(YamlCoordinates(),YamlAngle(), body_name_),
            body_name_,
            env_)
```
Although the model name is specified in the command name entered in the command YAML file, the `get_force` method automatically receives a dictionary containing the necessary commands, without the model name.

If the force model does not require any commands, an empty vector (`{}`) must be provided to the `ForceModel` constructor.

### Integration into X-DYN

Regardless of the characteristics of the force model, integration into xdyn is done in the same way. A line must be added to the `get_builder` function defined in the `simulator_api.cpp` file in the `observers_and_api` module:
~~~~~~~~ {.cpp}
builder.can_parse<GravityForceModel>()
       .can_parse<GMForceModel>()
~~~~~~~~

## Adding serialization

Serializations are defined in the `observers_and_api` module. Let's consider the example of CSV serialization defined in the `CsvObserver` class.

Implementing the observer

Since `CsvObserver` is an observer, it derives from `Observer` and must therefore implement the following virtual methods:
~~~~~~ {.cpp}
void flush_after_initialization() override;
void flush_after_write() override;
void flush_value_during_write() override;
std::function<void()> get_serializer(const double val, const DataAddressing& address) override;
std::function<void()> get_initializer(const double val, const DataAddressing& address) override;
~~~~~~
In the class declaration, to avoid masking by the `Observer` class, the following directives must be specified before the declaration of `get_serializer` and `get_initializer`:
~~~~~~ {.cpp}
using Observer::get_serializer;
using Observer::get_initializer;
~~~~~~
Initialization is understood here as a step that takes place before the first serialization. In this specific case, it involves writing the column names of the CSV file. This step is specified in `get_initializer`:
~~~~~~ {.cpp}
std::function<void()> CsvObserver::get_initializer(const double, const
DataAddressing& address)
{
    return [this,address](){std::string title =
    address.name;boost::replace_all(title, “,”, “ ”);os << title;};
}
~~~~~~
`flush_after_initialization` is a step performed immediately after initialization. Here, it is a line break.
~~~~~~ {.cpp}
void CsvObserver::flush_after_initialization()
{
    os << std::endl;
}
~~~~~~
`flush_value_during_write` is called immediately after the serialization of a value if it is not the last one. Here, a comma is inserted:
~~~~~~ {.cpp}
void CsvObserver::flush_value_during_write()
{
    os << ‘,’;
}
~~~~~~
`flush_after_write` is called when the last value has just been serialized. Here, a line break is inserted:
~~~~~~ {.cpp}
void CsvObserver::flush_after_write()
{
    os << std::endl;
}
~~~~~~
The writing of values is specified in the `get_serializer` method:
~~~~~~ {.cpp}
std::function<void()> CsvObserver::get_serializer(const double val, const DataAddressing&)
{
    return [this,val](){os << val;};
}
~~~~~~

### Making the observer usable in X-DYN

Simply add a line to the constructor of the `ListOfObservers` class defined in the `ListOfObservers.cpp` file of the same `observers_and_api` module:
~~~~~~ {.cpp}
if (output.format == “csv”)  observers.push_back(ObserverPtr(newCsvObserver(output.filename,output.data)));
~~~~~~
`output.format` corresponds to the `format` key in the `output` section of the YAML file. To use the new serialization with the `-o` flag on the command line, you must also specify the correspondence between the output file extension and the serialization format. This correspondence is implemented in the `build_YamlOutput_from_filename` and `get_format` functions defined in the `parse_output.cpp` file of the `yaml_parser` module:

In `build_YamlOutput_from_filename`:
~~~~~~ {.cpp}
if (output.format == “csv”)  observers.push_back(ObserverPtr(new CsvObserver(output.filename,output.data)));
~~~~~~
In `get_format`:
~~~~~~ {.cpp}
if (filename.substr(n-4,4)==“.csv”)  return “csv”;
~~~~~~
This step could certainly be simplified by integrating the extension/serialization type correspondence into the added observer. This improvement could be made in future developments.

## Adding a wave model

Wave models are defined in the `environment_models` module and are based on the following types:
- `WaveSpectralDensity` represents the spectral power density (for example, JONSWAP reified by the `JonswapSpectrum` class) 
- `WaveDirectionalSpreading` represents directional spreading (for example, the spreading $\psi\mapsto\cos^{2s}(\psi-\psi_0)$ reified by the class `Cos2sDirectionalSpreading`)
- `DiscreteDirectionalWaveSpectrum` is the result of the `discretize` function and represents a particular discretization of a continuous spectrum and spreading. No class derives from this one: as long as the spectrum and spreading are defined and derive from the two previous classes, the discretization will work on them.
- `WaveModel` performs the calculations of the wave model (elevation, orbital velocity, RAO evaluation, and dynamic pressure calculation) from a discretized directional spectrum (`DiscreteDirectionalWaveSpectrum`). An example of such a model is `Airy`, where the wave height is a sum of sinusoids.

The extension of wave models can therefore be done in three ways:
- Adding a power spectral density (by deriving from `WaveSpectralDensity`)
- Adding directional spreading (by deriving from `WaveDirectionalSpreading`)
- Adding a wave model (by deriving from `WaveModel`)

Parsing wave models is more complex than for stress models: while stress models depend only on themselves, wave models depend on directional spreading and power spectral densities. For reasons of time, wave models have not yet been put under the same formalism as stress models: thus, five modules must be modified to add a wave model:
- `environment_models` for the definition of the model itself
- `external_data_structures` for adding a data structure containing the model parameters read from the YAML file
- `listeners_and_controllers` for the parser interface
- `yaml_parser` for the actual parsing
- `observers_and_api` for adding to X-DYN (in `simulator_api.cpp`)

This unfavorable situation makes adding a wave model difficult and is an area for possible improvement in future developments.

### Adding a power spectral density

Let's consider the example of the JONSWAP spectrum.

#### Model implementation
In the `inc` and `src` directories of the `environment_models` module, create the files `JonswapSpectrum.hpp` and `JonswapSpectrum.cpp`, respectively. Add the latter to `CMakeLists.txt`.

It is strongly recommended (but not strictly necessary) to add a `JonswapSpectrumTest` test class to the `unit_tests` subdirectory (don't forget to add it to `CMakeLists.txt` so that it is compiled and included in the test suite).

`JonswapSpectrum` must derive from `WaveSpectralDensity` and must therefore provide an implementation of the following two pure virtual methods:
~~~~~~~~ {.cpp}
double operator()(const double omega) const;
WaveSpectralDensity* clone() const;
~~~~~~~~
The implementation of `operator()` depends on the desired model. The `clone` method, on the other hand, will always be:
~~~~~~~~ {.cpp}
WaveSpectralDensity* JonswapSpectrum::clone() const
{
    return new JonswapSpectrum(*this);
}
~~~~~~~~

#### Parser

We start by defining the data structure that will contain the data read from the YAML file. We call it, for example, `YamlJonswap` and store it in `YamlWaveModelInput.hpp` in the `external_data_structures` module.

Next, in the `listeners_and_controllers` module, we specialize the `SpectrumBuilder` class template defined in `builders.hpp` as follows:
~~~~~~~~ {.cpp}
template <>
class SpectrumBuilder<JonswapSpectrum> : public SpectrumBuilderInterface
{
    public:
        SpectrumBuilder();
        boost::optional<TR1(shared_ptr)<WaveSpectralDensity> > try_to_parse(const std::string& model, const std::string& yaml) const;
};
~~~~~~~~
whose implementation can be as follows:
~~~~~~~~ {.cpp}
boost::optional<TR1(shared_ptr)<WaveSpectralDensity> > SpectrumBuilder<JonswapSpectrum>::try_to_parse(const std::string& model, const std::string& yaml) const
{
    boost::optional<TR1(shared_ptr)<WaveSpectralDensity> > ret;
    if (model == “jonswap”)
    {
        const YamlJonswap data = parse_jonswap(yaml);
        ret.reset(TR1(shared_ptr)<WaveSpectralDensity>(new JonswapSpectrum(data.Hs, data.Tp, data.gamma)));
    }
    return ret;
}
~~~~~~~~
The actual parsing is done by the `parse_jonswap` function defined in the `environment_parsers.cpp` file of the `yaml_parser` module. Its implementation could be, for example:
~~~~~~~~ {.cpp}
YamlJonswap parse_jonswap(const std::string& yaml)
{
    YamlJonswap ret;
    try
    {
        std::stringstream stream(yaml);
        YAML::Parser parser(stream);
        YAML::Node node;
        parser.GetNextDocument(node);
        ssc::yaml_parser::parse_uv(node[“Hs”], ret.Hs);
        ssc::yaml_parser::parse_uv(node[“Tp”], ret.Tp);
        node[“gamma”] >> ret.gamma;
    }
    catch(std::exception& e)
    {
        std::stringstream ss;
        ss << “Error parsing JONSWAP wave spectrum parameters (‘wave’ section in the YAML file): ” << e.what();
        THROW(__PRETTY_FUNCTION__, InvalidInputException, ss.str());
    }
    return ret;
}
~~~~~~~~


#### Consideration in X-DYN

In order for X-DYN to use the model defined in this way, a line must be added to the `get_builder` function defined in the `simulator_api.cpp` file in the `observers_and_api` module:
~~~~~~~~ {.cpp}
builder.can_parse<DefaultSurfaceElevation>()
       .can_parse<BretschneiderSpectrum>()
       .can_parse<JonswapSpectrum>()
~~~~~~~~
The added line is the last one:
~~~~~~~~ {.cpp}
       .can_parse<JonswapSpectrum>()
~~~~~~~~

### Adding directional spreading

Let's take, for example, the spreading $\psi\mapsto\cos^{2s}(\psi-\psi_0)$.

#### Model implementation

In the `inc` and `src` directories of the `environment_models` module, create the files `Cos2sDirectionalSpreading.hpp` and `Cos2sDirectionalSpreading.cpp`, respectively. Add the latter to `CMakeLists.txt`.

It is strongly recommended (but not strictly necessary) to add a test class `Cos2sDirectionalSpreadingTest` in the subdirectory `unit_tests` (don't forget to add it to `CMakeLists.txt` so that it is compiled and included in the test suite).

`Cos2sDirectionalSpreading` must derive from `WaveDirectionalSpreading` and must therefore provide an implementation for the following two methods:
~~~~~~~~ {.cpp}
double operator()(const double psi) const;
WaveDirectionalSpreading* clone() const;
~~~~~~~~
The implementation of `operator()` depends on the desired model. The `clone` method will always be:
~~~~~~~~ {.cpp}
WaveDirectionalSpreading* Cos2sDirectionalSpreading::clone() const
{
    return new Cos2sDirectionalSpreading(*this);
}
~~~~~~~~

This method is necessary for technical reasons related to the language in order to allow the storage of different directional spectra in the same list.

The model can then be tested unitarily.

#### Parser

We start by defining the data structure that will contain the data read from the YAML file. We call it, for example, `YamlCos2s` and store it in `YamlWaveModelInput.hpp` in the `external_data_structures` module.

Next, in the `listeners_and_controllers` module, we specialize the `DirectionalSpreadingBuilder` class template defined in `builders.hpp` as follows:
~~~~~~~~ {.cpp}
template <>
class DirectionalSpreadingBuilder<Cos2sDirectionalSpreading> : public DirectionalSpreadingBuilderInterface
{
    public:
        DirectionalSpreadingBuilder() :
        DirectionalSpreadingBuilderInterface(){}
        boost::optional<TR1(shared_ptr)<WaveDirectionalSpreading> > try_to_parse(const std::string& model, const std::string& yaml) const;
};
~~~~~~~~
whose implementation can be as follows:
~~~~~~~~ {.cpp}
boost::optional<TR1(shared_ptr)<WaveDirectionalSpreading> > DirectionalSpreadingBuilder<Cos2sDirectionalSpreading>::try_to_parse(const std::string& model, const std::string& yaml) const
{
    boost::optional<TR1(shared_ptr)<WaveDirectionalSpreading> > ret;
    if (model == “cos2s”)
    {
        const YamlCos2s data = parse_cos2s(yaml);
        ret.reset(TR1(shared_ptr)<WaveDirectionalSpreading>(new Cos2sDirectionalSpreading(data.psi0, data.s)));
    }
    return ret;
}
~~~~~~~~
The actual parsing is done by the `parse_cos2s` function defined in the `environment_parsers.cpp` file of the `yaml_parser` module. Its implementation could be, for example:
~~~~~~~~ {.cpp}
YamlCos2s parse_cos2s(const std::string& yaml)
{
    YamlCos2s ret;
    try
    {
        std::stringstream stream(yaml);
        YAML::Parser parser(stream);
        YAML::Node node;
        parser.GetNextDocument(node);
        ssc::yaml_parser::parse_uv(node[“waves propagating to”], ret.psi0);
        node[“s”] >> ret.s;
    }
    catch(std::exception& e)
    {
    std::stringstream ss;
    ss << “Error parsing cos2s directional spreading parameters (‘wave’ section in the YAML file): ” << e.what();
    THROW(__PRETTY_FUNCTION__, InvalidInputException, ss.str());
}
return ret;
}
~~~~~~~~

#### Consideration in X-DYN

In order for X-DYN to use the model defined in this way, a line must be added to the `get_builder` function defined in the `simulator_api.cpp` file in the `observers_and_api` module:
~~~~~~~~ {.cpp}
builder.can_parse<DefaultSurfaceElevation>()
       .can_parse<BretschneiderSpectrum>()
       .can_parse<JonswapSpectrum>()
       .can_parse<PiersonMoskowitzSpectrum>()
       .can_parse<DiracSpectralDensity>()
       .can_parse<DiracDirectionalSpreading>()
       .can_parse<Cos2sDirectionalSpreading>()
~~~~~~~~
The added line is the last one:
~~~~~~~~ {.cpp}
       .can_parse<Cos2sDirectionalSpreading>()
~~~~~~~~

### Adding a wave model

To add a wave model, we add a class that we derive from `WaveModel`. This class must provide an implementation for the following four pure virtual methods:
- `evaluate_rao` used to calculate radiation damping
- `elevation` used by hydrostatic models
- `orbital_velocity` used by the `RudderForceModel` rudder model
- `dynamic_pressure` used to calculate Froude-Krylov forces

To implement these virtual methods, the class we add has a structure of type `DiscreteDirectionalWaveSpectrum` inherited from `WaveModel`.This provides it with:
- The discretized values of the pulsation $\omega$
- The discretized values of $\psi$
- The power spectral density for each $\omega$
- The directional spread for each $\psi$
- The wave number corresponding to each frequency
- Random phases (one per pair $(\omega,\psi)$)

Next, as before, the model must be added to `get_builder`:
~~~~~~~~ {.cpp}
       .can_parse<Airy>()
~~~~~~~~

# Development prospects

To continue work on this simulator, the following features could be considered:

## Additional models

- Nonlinear regular wave model
- Wind (Harris spectrum)
- Variation in environmental conditions according to a scenario
- Facilitate maintenance of wave models by modeling the operation of their parsers on that of stress models
- Facilitate maintenance of observers by adding the responsibility of recognizing the output format from the file extension.
- Consideration of second-order stresses on waves

## Multi-body aspects

- Kinematic links (allows simulation of the movement of objects linked to the ship)
- Collision detection
- Integration of an algebraic-differential system (allows states to be forced cleanly)

## Performance improvement

- Performance gains can undoubtedly be achieved on mesh intersection calculations. For example, the LGPL library “GNU Triangulated Surface Library” or CGAL could be used. The idea would then be to create a mesh of the free surface and calculate its intersection with the mesh of the hull, rather than calculating the wave heights at each point of the mesh.
- The evaluation of wave models can be accelerated by parallelizing it (for example, on a GPU).
- The execution speed of maneuverability models can be improved: currently, they are interpreted, but it is possible to compile them dynamically to achieve the performance of native code.