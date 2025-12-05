We chose to use Xdyn for the physics part, it's a lightweight opensource simulator developed by Sirehna. You can have access to the [full documentation](https://sirehna.github.io/xdyn/) (only in french). We made [some changes](#main-changes) to adapt it to LOTUSIM. Xdyn is using an implementation of Fossen equation.


# Fossen equation
$$
(M_{RB} + M_A ) \dot{\nu}_r + (C_{RB} + C_A) \nu_r +
D\nu_r + g_0 + g_b = \tau + \tau_{waves} + \tau_{wind} + \tau_{current}
$$
- $\nu = (u,v,w,p,q,r)^T$ 
- $M_A$ : added-mass matrix
- $C_A$ : Coriolis and centripetal matrix
- $D$ : damping matrix
- $g_0$, $g_b$ : restoring force of gravity, buoyancy
- $\tau$ : control forces and torques

##### Resources
 - https://github.com/cybergalactic/MSS
 - https://backend.orbit.dtu.dk/ws/portalfiles/portal/137166308/Mathematical_Ship_Modeling_for_Control_Applications_Perez_Blanke.pdf


# Forces

## Default forces

#### Gravity
This only uses the value of g mentioned and the inertia matrix M
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: gravity
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### Hydrostatic (buoyancy)
The new model used for everything is:
$$
F_{\textrm{hs}} = \rho\cdot V\cdot \mathbf{g}
$$
V is the immerged volume (calculated with the STL file) and this is calculated in the center of buoyancy.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: non-linear hydrostatic (fast)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### Damping
This is a dissipative effort because of the fluid shear on the hull, usually quadratic in relation to the ship velocity (need to be careful so that it doesn't overlap with radiation damping, can also define a linear damping instead of quadratic).
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: linear damping
  linear matrix at the center of gravity projected in the body frame:
    row 1: [ 0, 0,     0,      0,      0, 0]
    row 2: [ 0, 0,     0,      0,      0, 0]
    row 3: [ 0, 0, 1.9e5,      0,      0, 0]
    row 4: [ 0, 0,     0, 1.74e4,      0, 0]
    row 5: [ 0, 0,     0,      0, 4.67e6, 0]
    row 6: [ 0, 0,     0,      0,      0, 0]
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: quadratic damping
  damping matrix at the center of gravity projected in the body frame:
    row 1: [ 0, 0,     0,      0,      0, 0]
    row 2: [ 0, 0,     0,      0,      0, 0]
    row 3: [ 0, 0, 1.9e5,      0,      0, 0]
    row 4: [ 0, 0,     0, 1.74e4,      0, 0]
    row 5: [ 0, 0,     0,      0, 4.67e6, 0]
    row 6: [ 0, 0,     0,      0,      0, 0]
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

## Surface forces

These forces should be set up if you're simulating surface vessels, but shouldn't be used if you simulate only underwater vessels.

#### Froud-Krylov
This hydrodynamic force represents the force of the wave on the ship with the assumption that the ship does not perturbate the wave. 
- With the full model, they calculate integrate the pressure field of the wave on the ship using the STL file.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: non-linear Froude-Krylov
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- With the linear model, we need to use the `Froud-Krylov forces and moments` calculated for every frequency and direction chosen in the Xdyn discretization (expressed in the center of buoyancy).
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: linear Froude-Krylov
  hdb: test_ship.hdb
  calculation point in body frame:
      x: {value: 0.696, unit: m}
      y: {value: 0, unit: m}
      z: {value: 1.418, unit: m}
  mirror for 180 to 360: true
  use encounter period: true
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### Diffraction
This represents the modification of the pressure field because of the ship, and especially the diffraction of the swell on the ship. 
This needs the RAO calculated for every frequency and direction chosen in the Xdyn discretization (expressed in the center of buoyancy).
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: diffraction
  hdb: test_ship.hdb
  calculation point in body frame:
      x: {value: 0.696, unit: m}
      y: {value: 0, unit: m}
      z: {value: 1.418, unit: m}
  mirror for 180 to 360: true
  use encounter period: true
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### Radiation damping
This represents the dissipation of the energy because of the wave creation. This needs the radiation damping terms in HDB or PRECAL files (this is linear with respect to the speed).
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.yaml}
- model: radiation damping
  hdb: test_ship.hdb
  type of quadrature for cos transform: simpson
  type of quadrature for convolution: clenshaw-curtis
  nb of points for retardation function discretization: 50
  omega min: {value: 0, unit: rad/s}
  omega max: {value: 30, unit: rad/s}
  tau min: {value: 0.2094395, unit: s}
  tau max: {value: 10, unit: s}
  output Br and K: true
  remove constant speed: true
  forward speed correction: true
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


## Underwater currents

Currents in upper layers of the ocean are mainly generated by the atmospheric wind system over the sea surface.
Besides the wind-generated currents, the heat exchange at the sea surface together with salinity changes develop an additional sea current component, usually referred to as thermohaline currents. 
Oceans are separated conveniently into a cold and a warm water spheres separated by the 8°C isotherm. The Earth rotation induces the Coriolis force that will try to turn the major currents to the right in the northern hemisphere and opposite in the other. 
Finally, the major ocean circulations will also have a tidal component arising from planetary interactions like gravity. This is especially true in coastal regions and in fjords as their tidal components can reach high speeds of 2 to 3 m/s.

According to the 10th ISSC (1988), surface current velocity $V_c$ can be written as a sum of different sources components:
$$
    V_c = V_t + V_{lw} + V_s + V_m + V_{set-up} + V_d
$$

<!-- I (Julien) commented the following section, it's not necessary for the user to know all these details for now-->
<!-- I will add it later saying how we configure it in Xdyn -->

<!-- 
### Tidal component
The velocity profile of the tidal component can be written as:
$$
    V_t (z) = \begin{cases}
        V_t(0) & \text{for} \; 0 \leq z \leq d-10\\
        V_t(0) log_{10} \left ( 1 + \frac{9z}{d-10} \right ) & \text{for} \; d-10 < z < d
    \end{cases}
$$
Where $V_t$ is the tidal surface speed and d the water depth, considering z the vertical component measured positive downwards.

### Stokes Drift: nonlinear waves component
We can add an additional current component if the 2nd-order wave disturbances or wave drift forces are considered. The impact of surface drift (through Stokes theory) resulting from wave irrotational properties is described as such:
$$
    V_s(z) = \sum^N_{i=1} k_i \omega_i A^2_i exp(-2k_i z) = \sum^N_{i=1} \frac{4 \pi^2 A^2_i}{T_i \lambda_i} exp(\frac{-4\pi z}{\lambda_i})
$$

### Local wave component
$$
    V_t (z) = \begin{cases}
        V_{lw}(0)\frac{d_0-z}{d_0} & \text{for} \; 0 \leq z \leq d_0\\
        0 & \text{for} \; d_0 < z
    \end{cases}
$$
The reference depth $d_0$ for the wind-generated current is commonly taken at 50m. A good approximation of $V_{lw}(0)$ such as its value equals to 2 percent of the wind velocity $V_{10}$ is taken at 10m above sea level.

### 3D Current Model for Submerged Body
As we will only consider our AUV to be fully submerged we will use a 3D current model.
For a known vertical velocity profile $V_z$, the average current velocity $V_c$ over the hull draft T of the UAV can be computed as:
$$
    V_c = \frac{1}{T} \int^T_0 V_z(z) dz
$$
Let the NED fluid velocity components be ($u^E_c, v^E_c, w^E_c$). We can define the angle-of-attack (AOA) $\alpha$ and $\beta$ the sideslip angle, respectively describing the orientation of $V_c$ about the y- and z-axis, so that:
$$
    \begin{bmatrix}
        u^E_c \\ v^E_c \\ w^E_c
    \end{bmatrix}
    =
    \begin{bmatrix}
        V_c c\alpha c\beta \\
        V_c s\beta \\
        V_c s\alpha c\beta
    \end{bmatrix}
$$

### Computer generation of currents
A 1st order Gauss-Markov Process can be used to compute $V_c$ so that it can be described by the follow ODE:
$$
    \dot{V_c}(t) + \mu_0 V_c(t) = w(t)
$$
where $w(t)$ is a zero mean Gaussian white noise sequence and $\mu_0 \geq 0$ is a constant. -->

## Possible waves setup

Currently in LOTUSIM surface vessels, the wave is preset to 10 typical waves states according to the World Meteorological Organization (WMO)
The idea is to create 10 presets that the user can choose:
(JONSWAP with $\gamma = 1.2$)

| Code | Wave height   | Characteristics   | Height (Hs) | period (Tp) |
| ---- | ------------- | ----------------- | ----------- | ----------- |
| _0_  | 0m            | Calm (glassy)     | 0           | 0           |
| _1_  | 0m to 0.1m    | Smooth (wavelets) | 0.1         | 1           |
| _2_  | 0.1m to 0.5m  | Calm (rippled)    | 0.5         | 2           |
| _3_  | 0.5m to 1.25m | Slight            | 1.5         | 3           |
| _4_  | 1.25m to 2.5m | Moderate          | 4           | 4           |
| _5_  | 2.5m to 4 m   | Rough             | 6           | 6           |
| _6_  | 4m to 6m      | Very rough        | 8           | 7           |
| _7_  | 6m to 9m      | High              | 11          | 8           |
| _8_  | 9m to 14m     | Very high         | 16          | 9           |
| _9_  | Over 14m      | Phenomenal        | 20          | 10          |

Resources:
- https://en.wikipedia.org/wiki/Sea_state
- https://www.coastalwiki.org/wiki/Waves
- https://fcit.usf.edu/florida/teacher/science/mod2/resources/waves.pdf
- https://www.mdpi.com/2072-4292/15/22/5279
- https://www.weather.gov/media/jax/pdf/Dominant%20Wave%20Period.pdf
- https://watersportspro.co.uk/what-is-wave-period/


# Main changes

The idea is to render the same same wave elevation in Unity (with HDRP package) as in Xdyn. 

### Changes in Xdyn
Unity waves implementation relies on repeating squares of different sizes, and each square has a number of points equal to the resolution. 
Therefore, because of this, we need Xdyn waves to be space periodic, with a period L equal to the Unity repetition size.

### Changes in Unity
All the changes compared to the original HDRP package are noted under `// CHANGES-FOR-UNITY`