LOTUSim comes with a set of default platform models you can drop straight into a scenario. All models are in **prototype stage**; great for getting started and testing algorithms, but not yet fully validated for production use.

> For full technical specs (hydrodynamics, ROS 2 topics, calibration data, etc.), see [Model Specifications](https://github.com/naval-group/LOTUSim/wiki/Model-Specifications) in the Developer Guide.

---

### [BlueROV 2](https://github.com/naval-group/LOTUSim/tree/main/assets/models/bluerov2_heavy)  
**Type:** Submarine · **Modes:** Visual + Dynamics

Underwater platform for algorithm testing, ported from [UUVControl/bluerov2](https://github.com/UUVControl/bluerov2). Driven via the waypoint follower or with its propeller via xdyn.

<img src="images/bluerov2.jpg" alt="BlueROV2" width="250">

### [Commando](https://github.com/naval-group/LOTUSim/tree/main/assets/models/commando)
**Type:** Surface · **Modes:** Visual + Dynamics

Surface platform for algorithm testing, driven via the waypoint follower. Its xdyn model has passive dynamics only (buoyancy, damping, wave response) — no propeller or rudder force yet, so it cannot be actively driven through xdyn.

<img src="images/commando.png" alt="Commando" width="250">

### [DTMB](https://github.com/naval-group/LOTUSim/tree/main/assets/models/dtmb_hull)
**Type:** Surface · **Modes:** Visual + Dynamics

DTMB 5415 boat hull, driven by rudder + propeller commands. The most calibrated model available, based on published [SIMMAN 2008](http://www.simman2008.dk/5415/combatant.html) reference data.

<img src="images/dtmb.jpeg" alt="DTMB" width="250">

### [FREMM](https://github.com/naval-group/LOTUSim/tree/main/assets/models/fremm)
**Type:** Surface · **Modes:** Visual + Dynamics

Demonstration-grade frigate model with propeller and rudder actuators, driven via the waypoint follower.

<img src="images/fremm.png" alt="FREMM" width="250">

### [WAMV](https://github.com/naval-group/LOTUSim/tree/main/assets/models/wamv)
**Type:** Surface · **Modes:** Visual only

Demonstration model driven via the waypoint follower. No dynamics yet, visual representation only.

<img src="images/wamv.jpg" alt="WAMV" width="250">

### [LRAUV](https://github.com/naval-group/LOTUSim/tree/main/assets/models/lrauv)  
**Type:** Submarine · **Modes:** Visual + Dynamics

Long-Range AUV ported from [osrf/lrauv](https://github.com/osrf/lrauv), used in the [example scenario](https://github.com/naval-group/LOTUSim#try-your-first-scenario), the vehicle you'll see moving in your first scenario.

<img src="images/LRAUV.gif" alt="LRAUV" width="250">

### [PHA](https://github.com/naval-group/LOTUSim/tree/main/assets/models/pha)
**Type:** Surface · **Modes:** Visual only

Demonstration model with propeller and rudder actuators, driven via the waypoint follower. No dynamics yet.

<img src="images/pha.png" alt="PHA" width="250">

### [x500](https://github.com/naval-group/LOTUSim/tree/main/assets/models/x500)
**Type:** Air · **Modes:** Visual only

<img src="images/X500.png" alt="X500" width="250">
