## Contents
- [Installations issues](#installation-issues)
- [Runtime issues](#runtime-issues)
- [FAQ](#general-questions)

Can't find your issue here? [Open an issue](https://github.com/naval-group/LOTUSim/issues) and we'll get back to you asap.

## Installation issues

### `colcon build` fails
 
If you manually remove `build/`, `install/`, or `log/` to force a clean rebuild, `colcon build` will likely fail on its own. You need to re-run `lotusim install` instead of calling `colcon build` directly. The install step regenerates files and dependencies that a plain rebuild expects to already be in place.
 
```bash
lotusim install
```
 
### `lotusim install` doesn't finish or doesn't print a success message
 
Make sure your environment variables were written correctly to `~/.bashrc`. Check the file with:
 
```bash
grep LOTUSIM ~/.bashrc
```
 
You should see literal `$HOME`-style paths, e.g.:
 
```bash
export LOTUSIM_WS=$HOME/lotusim_ws
export LOTUSIM_PATH=$LOTUSIM_WS/src/LOTUSim
```
 
If instead you see a blank or broken path (e.g. `LOTUSIM_PATH=/src/LOTUSim` with `LOTUSIM_WS` missing), remove those lines and re-run the setup step from [Getting Started](getting-started)

### `Permission denied` when running `lotusim` commands
 
The launch scripts need to be executable. Run:
 
```bash
chmod -R +x "$HOME/lotusim_ws/src/LOTUSim/launch"/*
```
 
Then re-source your shell config:
 
```bash
source ~/.bashrc
```

## Runtime issues

### Unity scene appears black
 
Check that your graphics drivers are properly installed and up to date. HDRP (used for the water rendering system) requires a working GPU driver.


### Simulation runs but no vehicle appears in the Web UI
 
- Make sure you selected a scenario file (e.g. `demo.yaml`) under **Launch Scenario** and clicked **Launch Scenario**. Only the map will show until a scenario is loaded.
- Check the terminal running `lotusim run` for errors.
- Clear the scenario and refresh the page, then try again.


### Vessel is not working with the dynamism engine Xdyn

When building your own examples, keep the following in mind:

**Vessel naming convention**

When entities are spawned, their names are automatically assigned in the format model_name_0, model_name_1, ... The index increments for each new instance. 👉 Make sure you use the correct vessel name when sending commands, otherwise they will not be applied.

**Underwater vs surface behavior (important for XDyn connections)**

XDyn determines whether a vessel is underwater or surface based on its z position: z <= -10 → underwater z >= 10 → aerial otherwise → surface

Each domain (underwater, surface, aerial) uses a different WebSocket connection (URI). In these examples, vessels are spawned underwater, so only the underwater XDyn connection is used.

⚠️ If your vessel transitions between domains (e.g., from surface at z = 0 to underwater at z = -100), or if you spawn vessels in different domains, you must:
- run XDyn instances for each relevant domain, and
- ensure each one is listening on the correct URI/port.

---

## General questions

### What are the advantages of moving from only Gazebo to LOTUSim?

LOTUSim is a simulation integration project designed to allow users to quickly start maritime simulations. While built using a Gazebo backbone, LOTUSim doesn't rely solely on it. It's fundamentally different in purpose and design.

It extends Gazebo with:

1. **Multi-agent System**  
   Built-in MAS makes interaction management between models/agents easier.

2. **External Physics System**  
   Connect to external physics engines and distribute processing across machines.

3. **External Rendering**  
   Gazebo GUI is limited. LOTUSim enables better rendering via Unity or other engines.

4. **Additional Sensors**  
   Marine-specific custom sensors are in development.

### Should I Use Unity?

That’s up to you. The simulation interface is open—you can integrate your own rendering system.

> **Recommendation**: Use the provided renderer for the best experience.
