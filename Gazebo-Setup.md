# Gazebo setup

This is only relevant for user who wish to manually customise the simulation parameters.


## Model files

To create a model, you are to define a `<model_name>.sdf` file as shown in the `asset/models` directory. Please refer to `lrauv` model folder for example.

### model.config
Document to name the model

### model.sdf
Please refer to `lrauv` model file where sensors like `imu` and `magnetometer` are shown. `Thrusters` and `lift surfaces` and are added in the model too.

The `model`, `link`, `collision` have to be defined, , `visual` is optional as the rendering is done by Unity and not Gazebo. It you can use `STL`, `Collada`, `DAE` or `OBJ` for the mesh of the model. It is recommended to use a lighter mesh format like `stl` for collision as texture is not needed.

The syntax can be referred [here](http://sdformat.org/spec?ver=1.11&elem=model)


## World file

In gazebo, the `world` contains the environment parameters and the models. These are defined in the `<world_name>.world` files, please refer to `asset/worlds` folder for more info.

The default world we recommend users to use is `default.world`.

In LOTUSIM, we are currently using Gazebo to handle the models and environment management and Unity to render as explained in the developer guide. And therefore, **Both gazebo and Unity world have to be defined for now**. This issue will be solved in a future release with the lotusim-ui implementation.

Other than defining the models in the world, user have to define the `timestep` in the world.

There are different component in the world file:
- `physics`: time management
- `plugin`: enables to add custom sensors
- `include`: enables add models, be sure to adjust the `pose` for the position of model
- `experimental:params`: in order to modify the items in the model. `element_id` is the name of the element you are changing. Please take note of the namespace used on the model. Leave the element_id empty if you are adding a new element.