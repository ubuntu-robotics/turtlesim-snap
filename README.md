# turtlesim-snap

Snap packaging for the ROS 2 Jazzy `turtlesim` simulator, built on `core24`
with strict confinement for `amd64` and `arm64`.

## Apps

| Command | Description |
|---|---|
| `turtlesim` | Starts the simulator window (`turtlesim_node`). |
| `turtlesim.teleop` | Terminal keyboard teleop (`turtle_teleop_key`). Arrow keys drive the turtle. |

## Build

```bash
snapcraft pack
```

## Install

```bash
sudo snap install ./turtlesim_*.snap --dangerous
```

## Run

In one terminal, start the simulator:

```bash
snap run turtlesim
```

In a second terminal, drive the turtle with the arrow keys:

```bash
snap run turtlesim.teleop
```

Both apps communicate over DDS, so other ROS 2 nodes can also drive the
turtle or read its pose, as long as they can discover the simulator over
DDS and use the same `ROS_DOMAIN_ID`.

## Notes

- Built on `core24` with the `ros2-jazzy` extension. `turtlesim` also uses
  the `gnome` extension for its Qt GUI runtime; `turtlesim.teleop` is a
  terminal app with no GUI dependencies.
- Both apps plug `network`, `network-bind`, and `shared-memory` for DDS
  transport.
- Snap Store categories aren't part of `snapcraft.yaml` and must be set in
  the Snap Store web dashboard.
