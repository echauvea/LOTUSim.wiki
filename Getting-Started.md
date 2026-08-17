Get LOTUSim installed and running a live example in about 10 minutes!

## Supported Platforms

| OS | ROS2 |  Gazebo |
|------|------|-------|
| Ubuntu 22.04 | humble | harmonic |
| Ubuntu 24.04 | jazzy | harmonic |
| Windows 11 | - | - |

> **Windows users:** native install is not actively supported. You can use **Option A (Docker)** below, or **Option B** after setting up WSL 2 (steps at the end of Option B). 

## Install

### Option A - Using Docker
```
docker pull ghcr.io/naval-group/lotusim:latest
docker run -it ghcr.io/naval-group/lotusim:latest
```

Once the container is running, skip ahead to **[Quick-start Example](#quick-start-example)**.


### Option B - From source

**0. Prerequisites**

- Ubuntu 22.04 or 24.04
- Matching ROS 2 version installed (see table above)

**1. Create your workspace**

The following will clone LOTUSim core, its hydrodynamics engine, and the web UI.
> **Recommended:** keep the default directory structure and names below. Several files reference these paths. You can rename things later once you're comfortable with the layout.

```bash
cd
mkdir -p lotusim_ws/src
cd lotusim_ws/src
git clone https://github.com/naval-group/LOTUSim
git clone https://github.com/naval-group/LOTUSim-Xdyn
git clone https://github.com/naval-group/LOTUSim-UI-backend
git clone https://github.com/naval-group/LOTUSim-UI-frontend
```

2. **Install LOTUSim and dependencies**

```bash
cat <<'EOF' >> ~/.bashrc
export LOTUSIM_WS=$HOME/lotusim_ws
export LOTUSIM_PATH=$LOTUSIM_WS/src/LOTUSim
export LD_LIBRARY_PATH=$LOTUSIM_PATH/physics
export LOTUSIM_MODELS_PATH=$LOTUSIM_PATH/assets/models/
export PATH=$LOTUSIM_PATH/physics/:$LOTUSIM_PATH/launch:$PATH
source $LOTUSIM_PATH/launch/bash_completion.sh
EOF

chmod -R +x "$HOME/lotusim_ws/src/LOTUSim/launch"/*
source ~/.bashrc
lotusim install
```

You should see `LOTUSim build successfully!` and `UI installation complete!` at the end of the output.

✅ **You're all set! Let's try an example.**


<details>
  <summary><strong>Windows users: running from source using WSL2</strong></summary>
  If you'd rather run the source install than Docker on Windows, the best way is inside WSL2 (Windows Subsystem for Linux).

**1. Install WSL**

Open PowerShell as adminstrator and run:
```powershell 
wsl --install -d Ubuntu-22.04
```

**2. Enable mirrored networking**

WSL uses a virtualised NAT network by default. To let ROS2 discovery work out-of-box, switch to the host's network stack:  
```powershell
notepad $env:USERPROFILE\.wslconfig
``` 
Add this into the file
```ini
[wsl2] 
networkingMode=mirrored
```

**3. Run WSL with admin rights**

Then follow the **Option B** steps above from inside your WSL Ubuntu shell.

If you hit network issues, check your Windows Firewall rules. Mirrored networking can be blocked by default on some setups.

</details>

---

# Quick-start Example

1. **Run LOTUSim**

Open a terminal and run the command below. This starts the required plugins for rendering, physics simulation, and waypoint following so you can interact with a platform model.

```bash
lotusim run
```

2. **Launch the Web UI**

In another terminal, run:

```
lotusim ui
```

3. **Open the Web UI**

In your browser, go to:
[http://localhost:5173/](http://localhost:5173/)

4. **Start a Scenario**

In the Web UI, under "Launch Scenario" on the left panel, select "demo.yaml", then click "Launch Scenario" button. You should see an arrow representing an LRAUV appear and start moving.

🎉 **That's it, LOTUSim is up and running!**

5. **Next examples to try**

Check out the [Tutorial page](tutorial) for more examples to try.

---

## Set up the 3D rendering 

> This is only needed if you want photorealistic rendering through Unity. The demo scenario above works without it.

1. **Install Unity**
- Download the [Unity Hub](https://unity.com/download) and follow the on-screen installation guide.
- Create or sign in to your Unity account (UDN), choose a license type, and then install the Unity Editor through Unity Hub.
- Use Unity version **_2022.3.18f1_** (required for HDRP water system).

2. **Clone the Unity project**
```bash
git clone --recurse-submodules https://github.com/naval-group/LOTUSim-Unity-modules
cd LOTUSim-Unity-modules
git submodule update --remote --merge
```

3. **Open the project**
- In Unity Hub -> **Projects**, add the "LOTUSim-Unity-modules" folder and open it.
- Once the project opens, go to the **Project** tab (bottom panel), open the **Scenes** folder, and load one of the scenes.

2. **Launch a scene**

In Unity Hub, open a scene from the imported project (for example, the defense scenario).
> If the scene appears black, check that your graphics drivers are properly installed.