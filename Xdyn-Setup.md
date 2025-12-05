Here is a brief tutorial about parameterizing Xdyn yaml file, for more information, please check the Physics implementation page in the Developer guide. 
Be careful about the indentation in the YAML file, many errors can come from this.

First, you need to setup your environment and constants. 
After that, you can define your bodies, the forces applied to them and eventually some propellers models. In case you have propellers, you will have to define the commands.
Finally define the outputs if you need (vessels positions, etc.)

Each Xdyn yaml config file consists of multiple sections:
- `rotations convention`
- `environmental constants`
- `environment models`
- `bodies`
- `commands` (optional)
- `setpoints` (optional)
- `controllers` (optional)
- `output` (optional)

For more clarity, we group thoses sections into the following categories:
- [Environment](#environment) : `rotations convention`, `environmental constants`, `environment models`
- [Bodies](#bodies) : `bodies`
- [Commands](#commands) : `commands`, `setpoints`, `controllers`
- [Output](#output) : `output`


# Environment

## Rotations convention & Constants

Please don't change these convention, this is the only one supported right now.
```yml
rotations convention: [psi, theta', phi'']
```
this is
```yml
yaw, pitch, roll
```

You can change the following constants for your own use-cases.
```yml
environmental constants:
	g: {value: 9.81, unit: m/s^2}
	rho: {value: 1025, unit: kg/m^3}
	nu: {value: 1.18e-6, unit: m^2/s}
```

## Models
```yml
environment models:
```
There are 3 different possible environment models:
- [Wave models](#waves)
- [Wind models](#wind) (optional)
- [Current models](#underwater-currents) (optional)

### Waves

##### Airy

The currently available `spectral densities` are 
- `dirac`
- `bretschneider`
- `pierson-moskowitz`
- `jonswap`

The possible `directional spreading` are 
- `dirac`
- `cos2s`

```yml
- model: waves
  discretization:
	ndir: 16
	nfreq: 32
	omega min: {value: 0.5, unit: rad/s}
	omega max: {value: 5, unit: rad/s}
	energy fraction: 1
  spectra:
	- model: airy
	depth: {value: 1000, unit: m}
	seed of the random data generator: 2
	stretching:
		delta: 1
		h: {unit: m, value: 0}
	directional spreading:
		type: cos2s
		s: 2
		waves propagating to: {value: 0, unit: deg}
	spectral density:
		type: jonswap
		Hs: {value: 6, unit: m}
		Tp: {value: 12, unit: s}
		gamma: 1.2
```
More information is available to setup the airy waves model [here](Physics-implementation#possible-waves-setup).

##### Flat
You can also choose to have a flat sea using the `no wave` model.
```yml
- model: no waves
  constant sea elevation in NED frame: {value: 0, unit: m}
```
Please don't forget that you still need to mention the height of the sea in the world frame.

### Wind

The currently wind models are stationnary wind models based on the altitude

##### Log Wind 
```yml
- model: wind
  velocity: {unit: m/s, value: 8}
  direction: {unit: rad, value: 1}
  alpha: 0.11,
  reference height: {unit: m, value: 10}
```

##### Uniform Wind
```yml
- model: wind
  velocity: {unit: m/s, value: 10}
  direction: {unit: rad, value: 1}
  alpha: 0.11,
  reference height: {unit: m, value: 10}
```

### Underwater currents

Here are the four current models availables in Xdyn for now, please maek sure you only use one at a time, multiple water currents are not avalaible yet.
You can find the details about all these currents in the [developer section](Physics-implementation#underwater-currents)

##### Ekman
```yml
- model: ekman current
  seabed: heightmap.png
  dTop: 10
  dBottom: 100
  velocity: { value: 1, unit: m/s }
  U10: { value: 1, unit: m/s }
  wind angle: { value: 0, unit: rad }
```

<!-- ##### ISSC
```yml
- model: issc current
  orientation: { value: 0, unit: rad }
  mean velocity: { value: 1, unit: m/s }
  tide velocity: { value: 1, unit: m/s }
  upper depth: { value: 100, unit: m }
  U10: { value: 1, unit: m/s }
```
##### NOC
```yml
- model: noc current
  orientation: { value: 0, unit: rad }
  mean velocity: { value: 1, unit: m/s }
  upper depth: { value: 10, unit: m }
  lower depth: { value: 100, unit: m }
```
##### DNVRP
```yml
- model: dnvrp current
  orientation: { value: 0, unit: rad }
  Vw0: { value: 1, unit: m/s }
  alpha: 1
  upper depth: { value: 10, unit: m }
``` -->

# Bodies
```yml
bodies: 
  - name: body_name
    mesh: body.stl
```
To use your own vessels models inside Xdyn you need to define these:
- [Initial position]()
- [Body characteristics](#body-characteristics)
- [Forces](#forces)
- [Propellers](#propellers) (optional)

## Initial position

```yml
position of body frame relative to mesh:
	frame: mesh
	x: {value: 70.27, unit: m}
	y: {value: 0, unit: m}
	z: {value: -7.55, unit: m}
	phi: {value: 0, unit: rad}
	theta: {value: 0, unit: rad}
	psi: {value: 0, unit: rad}
```
```yml
initial position of body frame relative to NED:
	frame: NED
	x: {value: 0, unit: m}
	y: {value: 0, unit: m}
	z: {value: -1.45, unit: m}
	phi: {value: 0, unit: deg}
	theta: {value: 0, unit: deg}
	psi: {value: 0, unit: deg}
```
```yml
initial velocity of body frame relative to NED:
	frame: body
	u: {value: 2, unit: m/s}
	v: {value: 0, unit: m/s}
	w: {value: 0, unit: m/s}
	p: {value: 0, unit: rad/s}
	q: {value: 0, unit: rad/s}
	r: {value: 0, unit: rad/s}
```

## Body characteristics
```yml
dynamics:
	hydrodynamic forces calculation point in body frame:
		x: {value: 0.696, unit: m}
		y: {value: 0, unit: m}
		z: {value: 1.418, unit: m}
	centre of inertia:
		frame: body_name
		x: {value: 0.258, unit: m}
		y: {value: 0, unit: m}
		z: {value: 0.432, unit: m}
```

```yml
rigid body inertia matrix at the center of gravity and projected in the body frame:
	frame: body_name
	row 1: [253310,0,0,0,0,0]
	row 2: [0,253310,0,0,0,0]
	row 3: [0,0,253310,0,0,0]
	row 4: [0,0,0,1.522e6,0,0]
	row 5: [0,0,0,0,8.279e6,0]
	row 6: [0,0,0,0,0,7.676e6]
```

```yml
added mass matrix at the center of gravity and projected in the body frame:
	frame: body_name
	row 1: [3.519e4,0,0,0,0,0]
	row 2: [0,3.023e5,0,0,0,0]
	row 3: [0,0,1.980e5,0,0,0]
	row 4: [0,0,0,3.189e5,0,0]
	row 5: [0,0,0,0,8.866e6,0]
	row 6: [0,0,0,0,0,6.676e6]
```

## Forces
```yml
external forces:
```
We can divide the forces we need to use between:
- [Gravity](#gravity)
- [Buoyancy](#buoyancy)
- [Damping](#damping)

### Gravity

```yml
- model: gravity
```

### Buoyancy

Three models are currently available:

#### Basic model
```yml
- model: basic buoyancy
  volume: {value: 1.7, unit: m3}
```
This basic model should only be used if the user has no access to the mesh but still wants to use Xdyn, it's only appropriate for underwater vessels.

#### Fast model
```yml
- model: non-linear hydrostatic (fast)
```
We recommend this model for buoyancy, it computes the center of buoyancy and the immerged volume based on the mesh.

#### Exact model
```yml
- model: non-linear hydrostatic (exact)
```
This basic model computes the buoyancy force on every tile of the mesh, the difference is not very significative compared to the fast model for a computed time much higher, that's why we don't recommend this model for LOTUSIM.


### Damping
The choice of the appropriate dampings force is complex. Please refer to the [Xdyn doc](https://sirehna.github.io/xdyn/) (only in french right now).

```yml
- model: linear damping
  damping matrix at the center of gravity projected in the body frame:
	frame: dtmb
	row 1: [ 0, 0,      0,      0,       0, 0]
	row 2: [ 0, 0,      0,      0,       0, 0]
	row 3: [ 0, 0, 8.86e6,      0,       0, 0]
	row 4: [ 0, 0,      0, 3.18e7,       0, 0]
	row 5: [ 0, 0,      0,      0, 1.01e10, 0]
	row 6: [ 0, 0,      0,      0,       0, 0]
```

```yml
- model: quadratic damping
  damping matrix at the center of gravity projected in the body frame:
	frame: dtmb
	row 1: [ 0, 0, 0,      0, 0, 0]
	row 2: [ 0, 0, 0,      0, 0, 0]
	row 3: [ 0, 0, 0,      0, 0, 0]
	row 4: [ 0, 0, 0, 1.16e8, 0, 0]
	row 5: [ 0, 0, 0,      0, 0, 0]
	row 6: [ 0, 0, 0,      0, 0, 0]
```

```yml
- model: diffraction
  hdb: test_ship.hdb
  calculation point in body frame:
	x: {value: 0.696, unit: m}
	y: {value: 0, unit: m}
	z: {value: 1.418, unit: m}
  mirror for 180 to 360: true
```

```yml
- model: resistance curve
  speed: {unit: m/s, values: [0,0.5,1,1.5,2,2.5,3,3.5,4,4.5,5]}
  resistance: {unit: N, values: [0.00E+00,2.10E+02,7.73E+02,1.65E+03,2.80E+03,4.23E+03,6.00E+03,8.50E+03,1.27E+04,2.08E+04,2.79E+04]}
```

```yml
- model: radiation damping
  hdb: test_ship.hdb
  type of quadrature for cos transform: simpson
  type of quadrature for convolution: simpson
  nb of points for retardation function discretization: 50
  omega min: {value: 0, unit: rad/s}
  omega max: {value: 30, unit: rad/s}
  tau min: {value: 0.2094395, unit: s}
  tau max: {value: 10, unit: s}
  output Br and K: false
  calculation point in body frame:
	x: {value: 0.696, unit: m}
	y: {value: 0, unit: m}
	z: {value: 1.418, unit: m}
```

## Propellers

Currently, there are 3 propellers models in Xdyn:
- [Kt(J) & Kq(J)](#ktj--kqj)
- [Propeller + Rudder](#propeller-and-rudder)
- [Wageningen B-series](#wageningen-b-series)

### Kt(J) & Kq(J)
```yml
- name: propeller
  model: Kt(J) & Kq(J)
  position of propeller frame:
  	frame: mesh(LRAUV)
	x: { value: -1.43162, unit: m } # Check if it appears in the correct direction
	y: { value: 0, unit: m }
	z: { value: 0, unit: m }
	phi: { value: 0, unit: rad }
	theta: { value: 0, unit: deg }
	psi: { value: 0, unit: deg }
  wake coefficient w: 0.13 # IDK if it's w or (1-w) but I think it's good
  relative rotative efficiency etaR: 0.8 # Not sure
  thrust deduction factor t: 0.21978 # Hoping it's t and not (1-t) but I think it's good
  rotation: clockwise
  diameter: { value: 0.2539, unit: m }
  J: [-0.001, 1.5]
  Kt: [0.15, 1.0e-08]
  Kq: [0.012, 0.001]
```

### Propeller and rudder
```yml
- name: SBPropRudd
  model: propeller+rudder
  position of propeller frame:
  frame: dtmb
	x: {value: -60.695, unit: m}
	y: {value: 4.650, unit: m}
	z: {value: 6.574, unit: m}
	phi: {value: 0, unit: rad}
	theta: {value: 2.95, unit: deg}
	psi: {value: 0, unit: deg}
  wake coefficient w: 0.15
  relative rotative efficiency etaR: 1
  thrust deduction factor t: 0.12
  rotation: clockwise
  number of blades: 5
  blade area ratio AE/A0: 0.58
  diameter: {value: 6.15, unit: m}
  rudder area: {value: 15.4, unit: m^2}
  rudder height: {value: 4.4, unit: m}
  effective aspect ratio factor: 1.7
  lift tuning coefficient: 1.
  drag tuning coefficient: 1.
  position of rudder in body frame:
	  x: {value: -66.27, unit: m}
	  y: {value: 4.75, unit: m}
	  z: {value: 4.60, unit: m}
```

### Wageningen B-series
```yml
- name: propeller
  model: wageningen B-series
  position of propeller frame:
	frame: TestShip
	x: {value: -8.4, unit: m}
	y: {value: 0, unit: m}
	z: {value: 0.432, unit: m}
	phi: {value: 0, unit: rad}
	theta: {value: 0, unit: deg}
	psi: {value: 0, unit: deg}
  wake coefficient w: 0
  relative rotative efficiency etaR: 1
  thrust deduction factor t: 0
  rotation: clockwise
  number of blades: 4
  blade area ratio AE/A0: 0.55
  diameter: {value: 1.925, unit: m}
```
## Controll Surfaces
```
model: hydrodynamic polar
  name: centreboard
  position of calculation frame:
      frame: body
      x: {value: 1, unit: m}
      y: {value: 2, unit: m}
      z: {value: 3, unit: m}
      phi: {value: 10, unit: deg}
      theta: {value: 20, unit: deg}
      psi: {value: 30, unit: deg}
  reference area: {value: 1000, unit: m^2}
  angle of attack: {unit: deg, values: [0,7,9,12,28,60,90,120,150,180]}
  lift coefficient: [0.00000,0.94828,1.13793,1.25000,1.42681,1.38319,1.26724,0.93103,0.38793,-0.11207]
  drag coefficient: [0.03448,0.01724,0.01466,0.01466,0.02586,0.11302,0.38250,0.96888,1.31578,1.34483]
  take waves orbital velocity into account: false

```

# Commands

This section is about the commad setup of the propellers defined just above. There are different ways to do it in Xdyn.

### Static
This is the basic static command that sets a specific rpm at a specific time. Please make sure the number of values in `rpm` are the same as in `t` and `P/D`.
```yml
commands:
- name: propeller
  t: [0,1,3,10]
  rpm: {unit: rad/s, values: [0, 10, 30, 40]}
  P/D: {unit: 1, values: [1.06,1.06,1.06,1.06]}
```

### PID
There is a PID controller model in Xdyn, for this you need to define the setpoints, and link it inside the `controllers` section, aswell as the name of the propeller in the `command`.
```yaml
setpoints:
- t: [0,10,30,60]
  psi_co: {unit: deg, values: [15,30,45,60]}

controllers:
- type: PID
  name: starboard controller
  dt: 0.7
  state weights:
	psi: 1
  setpoint: psi_co
  command: PSPropRudd(beta)
  gains:
	Kp: -1
	Ki: 0
	Kd: -1
```

# Output

In Xdyn, you can output waves caracteristics (height, spectra) and bodies caracteristics (position, velocity, forces applied on it)

## Environmnent

The only output format for environmnent export is HDF5.

### Waves elevation

To export waves heigt, you first need to add the below description into the `model: waves` section in `environment`:
```yml
output:
  frame of reference: NED
  mesh:
  	xmin: {value: 1, unit: m}
	xmax: {value: 5, unit: m}
	nx: 5
	ymin: {value: 1, unit: m}
	ymax: {value: 3, unit: m}
	ny: 6
```
And then the file name by including `waves` in `data`
```yml
output:
- format: hdf5
  filename: env.h5
  data: [waves]
```

### Waves spectra

You just need to mention the keyword `spectra` in `data`:
```yml
output:
- format: hdf5
  filename: env.h5
  data: [spectra]
```

## Bodies

You can export almost all the data you want from the bodies in Xdyn

### State
You can export all the positions (`x`,`y`,`z`,`psi`,`theta`,`phi`,`qr`,`qi`,`qj`,`qk`) and velocities (`u`,`v`,`w`,`p`,`q`,`r`) of the bodies.
```yml
output:
- format: csv
  filename: output.csv
  data: [x(dtmb), y(dtmb), z(dtmb), psi(dtmb), theta(dtmb), phi(dtmb)]
```

### Forces
You can export each force applied on the bodies (`Fx`,`Fy`,`Fz`,`Mx`,`My`,`Mz`), and also sum of forces.
```yml
output:
- format: hdf5
  filename: output.h5
  data: [Fx(modèle,corps,repère), Mx(sum of forces,corps,repère)]
```