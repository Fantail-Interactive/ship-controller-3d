# Ship Controller 3D

A modular 6DOF spaceship controller plugin for **Godot 4**, built on `RigidBody3D`. Handling ranges from arcade to full simulation through swappable `FlightProfile` resources, so the same code drives both.

> **Status: design stage.** The architecture is specified in [`docs/design.md`](docs/design.md); the plugin code is not written yet. This README describes what the project will be and how to set up the repository to work on it.

## What it does

- **6DOF flight**: pitch, yaw, roll and translation on all three local axes, tuned in accelerations (m/s², rad/s²) so handling stays stable when mass or collision shapes change.
- **Arcade or simulation from one codebase**: three flight-assist modes (Off, Rotation-only, Full) and four speed-cap modes (`NONE`, `ASSIST_TARGET`, `DRAG`, `CLAMP`), chosen per profile.
- **Data-driven tuning**: all feel lives in `Resource`s. Runtime changes (boost, damage, cargo, environment) go through a **modifier stack** with fades, durations and stacking rules, never by editing the profile.
- **Device-neutral input**: input providers write a `ShipCommand` each physics tick. Players, AI pilots, replays and network peers all drive ships the same way.
- **Optional thruster model**: place `Thruster` nodes with swappable `ThrusterSpec` parts. Thrusters can be ignored (Abstract), drive effects only (Visual), or produce the real forces (Physical).
- **Hooks for the rest of the game**: read-only flight state, signals and camera anchors for camera addons, VFX and HUD, plus a debug overlay for thrust, velocity and torque vectors.

Out of scope: cameras (handled by a separate addon), blending between profiles, and game economies such as fuel or heat (the plugin provides hooks only).

## Architecture at a glance

```
InputProvider ──► ShipCommand ──► FlightComputer ──► Propulsion ──► RigidBody3D
                                      ▲                                 │
                     FlightProfile + ModifierStack            signals / read-only state
                     (BoostComponent pushes modifiers)        (camera, effects, HUD, DebugOverlay)
```

| Component | Responsibility |
| --- | --- |
| `InputProvider` | Reads a device and writes a `ShipCommand` each physics tick |
| `ShipCommand` | Device-neutral intent: six axes, throttle target, buttons, look |
| `FlightComputer` | Applies assist mode and speed cap; outputs desired accelerations |
| `Propulsion` | Converts accelerations to force and torque (abstract or thruster-based) |
| `ShipController` | Runs the pipeline in `_integrate_forces`; owns the profile and modifier stack |
| `FlightProfile` | Base handling, grouped into sub-resources |
| `ModifierStack` | Runtime adjustments with handles, fades and stacking policies |
| `BoostComponent` | Optional: turns the boost command into a modifier, subject to a game-supplied permission check |
| `DebugOverlay` | Optional: draws thrust, velocity and torque vectors |

Each stage is a child node behind a small interface, so any one can be replaced without touching the others.

## MVP scope

The first release targets **gamepad only**:

- Flight model with all three assist modes, boost and speed caps
- Two shipped presets: `arcade.tres` and `simulation.tres`
- Controller input: radial stick deadzones, per-axis sensitivity, invert, response curves, incremental throttle
- Button and axis rebinding saved to `user://`
- Debug overlay and read-only flight state for cameras, effects and HUD

Mouse/keyboard, HOTAS, the per-thruster physical model, atmosphere and rumble come later; the MVP's data formats already allow for them. See the [design doc](docs/design.md#mvp-scope) for the full list.

## Getting started

### Requirements

- [Godot 4.8](https://godotengine.org/download) (standard build; the project uses Jolt Physics and the Forward+ renderer)
- [gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) to run tests locally

### Set up

1. Clone the repository:
   ```sh
   git clone https://github.com/fantail-interactive/ship-controller-3d.git
   ```
2. Open Godot 4.8, choose **Import**, and select `project.godot` in the cloned folder.
3. Install gdUnit4: in the editor, open **AssetLib**, search for *gdUnit4*, and install it into `addons/gdUnit4`. (Only the `gdunit4_coverage` addon is committed to this repo.)
4. Enable the plugins under **Project → Project Settings → Plugins**: *gdUnit4* and *gdUnit4 Coverage*.

### Required physics settings for ships

Godot's defaults work against Newtonian flight. The controller will enforce or warn about these, but ship scenes should use:

- Linear and angular damp mode **Replace**, damping **0**
- `gravity_scale` = **0** (unless you deliberately use gravity areas)
- `can_sleep` = **false**
- Continuous collision detection on for fast ships

For smooth cameras, enable **physics interpolation** in Project Settings and have the camera read `get_global_transform_interpolated()` in `_process`.

## Testing

Tests use gdUnit4 and live in `res://tests`.

- **In the editor:** open the gdUnit4 panel and run the `tests` folder.
- **In CI:** every push and pull request runs the suite on Godot 4.8 through [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Repository layout

```
addons/
  gdunit4_coverage/   GDScript line coverage for gdUnit4 (third party)
docs/
  design.md           Full design document
.github/workflows/    CI test runner
project.godot         Godot project (4.8, Jolt Physics)
```

The plugin itself will live in `addons/` alongside a demo scene once implementation starts.

## Open decisions

- How input providers and devices are assigned to players in local co-op
- Whether the default assist mode can change during play or only through the profile
- Whether to ship an example rebind menu and fuel/heat boost permission, or only the APIs
- The minimum supported Godot 4 version

## License

[MIT](LICENSE) © 2026 Fantail Interactive
