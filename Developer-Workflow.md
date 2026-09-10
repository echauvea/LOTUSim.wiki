This page covers building LOTUSim from source, working on the web UI, developing the physics engine (xdyn), and how the pieces fit together internally. It assumes you've already done the one-time setup and install steps from the main README's [Quickstart](https://github.com/naval-group/LOTUSim#quickstart) — if you just want to run LOTUSim rather than modify it, [Path C](https://github.com/naval-group/LOTUSim#path-c---set-up-your-dev-environment) there already gives you the short version.

## Contents

- [Tasks](#tasks)
- [Which command to use](#which-command-to-use)
- [Setting up the full stack](#setting-up-the-full-stack)
- [Reference](#reference)
- [Something not working?](#something-not-working)

---

## Tasks

`mise run <task>`. The devShell provides `mise`, so no separate install.

| Task | What it does |
|---|---|
| `build` | Build the colcon workspace |
| `rebuild` | Clean, then build |
| `clean` | Remove `build/`, `install/` and `log/` |
| `sim` | Run a simulation world |
| `check` | Headless smoke test: vessels spawn, sensors render, gz logs no error |
| `test` | Run the gtest suite (advisory — does not gate the build) |
| `test:assets` | Check that `--assets-path` composes assets roots instead of replacing them |
| `lint:tidy` | Run clang-tidy over the workspace sources |
| `doc` | Generate the doxygen documentation |
| `image` | Build the container image and load it into docker or podman |

`mise tasks` prints this list.

---

## Which command to use

**Every session**

```sh
nix develop            # once per shell
mise run build
mise run sim --gui
```

**Before a PR**

```sh
mise run check         # headless smoke test
mise run test:assets   # --assets-path composition
```

**Before publishing** — rare, and the only thing that exercises the packaged artifact:

```sh
nix run .#lotusim -- run --gui
```

`mise run sim` runs `install/`, which the flake never sees. The wrapper, the state seeding, and the assets derivation live only in `flake.nix`, so nothing in the everyday loop covers them.

Use `--gui`, not headless. The GPU-driver bridge is fatal only for `--gui`; a headless run warns and carries on, so it passes whether or not the bridge survived into the packaged environment. `mise run check` does not close that gap either, it calls `gz` from the devShell and never goes through the flake's wrapper.

**What users run** - not part of the dev loop, but worth knowing what you are shipping:

```sh
nix profile add github:naval-group/LOTUSim github:naval-group/LOTUSim#ui
lotusim run --gui
lotusim-ui

nix profile upgrade LOTUSim ui       # move both to the current main
```

`lotusim` is not on `PATH` inside `nix develop`; it is a flake package, not a devShell tool. Use `mise run sim` there.

| | Code it runs | Worlds resolved from |
|---|---|---|
| `mise run sim` | `install/` — your last `mise run build` | repo `assets/worlds/` |
| `nix run .#lotusim` | store build of the git-**tracked** tree | `~/.local/share/lotusim`, then store |
| `lotusim run` | store build, frozen at install time | same |

Anything reached through the flake sees git-tracked files only. Modifications to tracked files are picked up; a brand-new file needs `git add` first or it is silently absent.

---
 
## Setting up the full stack
 
[Path C](https://github.com/naval-group/LOTUSim#path-c---set-up-your-dev-environment) in the README gets the core simulator running. LOTUSim also has a web UI (two repos) and a physics engine (a separate project, xdyn) — here's how to develop each.
 
### Web UI

The UI lives in two repositories, each packaged as its own flakee:
- [LOTUSim-UI-backend](https://github.com/naval-group/LOTUSim-UI-backend)
- [LOTUSim-UI-frontend](https://github.com/naval-group/LOTUSim-UI-frontend)

**Frontend, with the packaged backend:**
```sh
git clone https://github.com/naval-group/LOTUSim-UI-frontend.git
cd LOTUSim-UI-frontend
nix develop                                   # nodejs
npm ci && npm run dev                         # vite, http://localhost:5173
nix run ./path/to/LOTUSim#ui-backend          # the other half
```

**Backend, with the packaged frontend:**
```sh
git clone https://github.com/naval-group/LOTUSim-UI-backend.git
cd LOTUSim-UI-backend
nix develop ./path/to/LOTUSim#ui-backend      # node, ROS, and lotusim_msgs on AMENT_PREFIX_PATH
npm run setup                                 # rclnodejs ships no prebuilt for this Node, so it compiles
npx generate-ros-messages
npm run dev                                   # go to http://localhost:8080
nix run ./path/to/LOTUSim#ui-frontend         # the other half
```

The backend's shell has to come from the main LOTUSim repository, because only LOTUSim generates its messages. Editing `interfaces/` there is enough to change what the UI can talk about: `packages.messages` builds from your working tree, so the next `nix run .#ui` carries the new types.
 
Before pushing, check the change still works in the packaged build, which is what users actually get:
```sh
nix run .#ui --override-input lotusim-ui-frontend git+file:///path/to/LOTUSim-UI-frontend
```
 
Running the whole packaged UI from the main repo:
```sh
nix run .#ui                 # open http://localhost:8080; the backend serves the API on :5000
```
`packages.ui` provides a binary named `lotusim-ui`, so `nix profile add github:naval-group/LOTUSim#ui` puts it on `PATH` permanently. `#ui-backend` and `#ui-frontend` are `lotusim-ui-backend` and `lotusim-ui-frontend`, and run either half alone.
 
The UI is a separate package on purpose, not a `lotusim` subcommand: its closure carries no `gz-` paths, against the full Gazebo stack for `lotusim`. Folding them together would put Gazebo behind the UI and the whole Node stack behind the simulator.

### Dynamism engine (xdyn)

The devShell puts a pinned `xdyn-for-cs` on `PATH`, taken from lxdyn's published image. To use a local build instead:
```sh
cd /path/to/lxdyn
zig build
./zig-out/bin/xdyn-for-cs        # bind it to the same host:port the scenario's `uri:` names
```

There is no config pointing LOTUSim at one build or the other, whichever process holds that port when the vessel activates is the one it talks to. Run your build by explicit path, or from outside `nix develop`, since a bare `xdyn-for-cs` inside this repo's devShell resolves to the pinned one. `nix run` does not reach a local checkout: lxdyn's flake declares no `apps`.
 
There is no reconnect. `activateInterface` retries three times at spawn and then gives up, with no handler that re-dials a dropped connection. Restarting a rebuilt `xdyn-for-cs` leaves an already-spawned vessel's connection dead -> respawn the vessel, not the whole simulation.

---


## Reference

### Upgrading an installed build

New versions don't appear automatically, run this whenever you want to update:

```sh
nix profile upgrade LOTUSim ui       # by name, as `nix profile list` shows them
nix profile upgrade --all            # every entry, nixGL included
```

Ad-hoc runs sit behind a second cache. Nix remembers a flake reference's resolution for `tarball-ttl` - one hour by default - so a `nix run` inside that window can resolve the previous revision:

```sh
nix run github:naval-group/LOTUSim --refresh -- run --gui
```

`--refresh` forces the lookup, and `nix profile upgrade` resolves through the same cache, so it wants the flag too when you are chasing a revision pushed minutes ago.

`nix profile list` prints the locked flake URL and store path behind each entry, which is what to read when an installed build behaves differently from `mise run sim`: they are different artifacts, frozen at different times.

### Assets roots and `--assets-path`

`--assets-path` adds assets roots to the core one rather than replacing it, so a consumer project composes its own models and worlds with the core catalogue. It is colon-separated and repeatable, and both forms append:

```sh
mise run sim --assets-path /path/to/mine other.world
mise run sim --assets-path /a:/b --assets-path /c other.world
```

Roots are searched in order. A world is taken from the first root that holds it; `model://` URIs resolve across all of them. `mise run test:assets` checks this.

### State, worlds and models

Worlds and models are bundled, so a bare world name resolves without a path - `aerialWorld.world`, `circling_ship_example.world`, `defenseScenario.world`, `gz_sensor_example.world`, `lotusim.world` and `xdyn_multithread_test.world`. `lotusim --help` lists whatever a given build carries.

`lotusim run` takes `--gui` and `--debug`. Anything starting with a dash goes straight to `gz sim` instead, so `lotusim -s -r worlds/lotusim.world` and every other gz option still work.

On first run the packaged `lotusim` seeds `~/.local/share/lotusim`, which is also where scenarios you create and models you upload are written — the store copy is read-only, so it cannot be that place. `LOTUSIM_STATE_HOME` moves the whole directory; `GZ_SIM_RESOURCE_PATH`, `LOTUSIM_MODELS_PATH` and `LOTUSIM_SCENARIOS_PATH` override one at a time, and the wrapper defers to each when it is already set.

`mise run sim` does not use the state directory at all, it reads the repo's `assets/`, so a developer edits models in-tree.

### Physics comes from xdyn, over a websocket

`physics_engine_interface` is a websocket client, not a launcher: it dials the `uri` named in the scenario YAML, once per vessel per domain, and never invokes an xdyn binary itself. `mise run sim` and `mise run check` start Gazebo only. Without an `xdyn-for-cs` listening, a vessel spawns and renders but does not move.

`mise run check` needs no xdyn: gz exits 0 whether or not a model resolved, so the log is the only signal, and the check reads the log.

### What the devShell exports

The devShell evaluates `mise.toml` on entry and exports what `colcon build` installs, so `LOTUSIM_*`, `xdyn-for-cs` and the workspace's own Python and ROS packages are in scope without sourcing anything. The examples under `examples/` rely on that.

---
 
## Something not working?
 
See the **[Troubleshooting & FAQ](troubleshooting-&-faq)** page.