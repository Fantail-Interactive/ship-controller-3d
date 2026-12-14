# Godot spaceship controller plugin: design doc

Dec 14, 2026 · @Tim

## Overview

The plugin is a modular 6DOF spaceship controller for Godot 4, built on `RigidBody3D`, whose handling ranges from arcade to simulation through swappable profiles. Input devices, flight assists and propulsion are separate components joined by one command struct, so each can be replaced without touching the others.

**Goals**

- Thorough tuning of feel through data (Resources), not code changes.
- Arcade and simulation handling from the same code, chosen by profile.
- Support for controller first, then mouse/keyboard and HOTAS, with no change to the flight code.
- AI pilots and other non-player sources drive ships through the same command path as players.

**Non-goals**

- **Camera.** A separate addon handles cameras. This plugin exposes the state and anchors a camera needs (see Camera integration).
- **Live blending between profiles.** Each ship has one active profile. Profiles can be swapped, not blended.
- **Game resources such as fuel, heat or energy.** The plugin provides hooks (the modifier stack and a boost permission check). Games supply the economy.

## MVP scope

The MVP supports a gamepad controller only. Later devices plug in as new input providers, so the data formats below already allow for them.

**In the MVP**

- Flight model: 6DOF, per-axis linear and angular acceleration, three assist modes, boost through the modifier stack, speed cap modes.
- `FlightProfile` with two shipped presets: `arcade.tres` and `simulation.tres`.
- Controller input provider: per-stick radial deadzone, per-axis sensitivity, invert and response curve, incremental throttle.
- Rebinding of buttons and axes, saved to `user://`.
- Debug overlay drawing thrust, velocity and torque vectors.
- Read-only flight state and signals for cameras, effects and HUD.

**Deferred, designed for now**

| Feature | What the MVP does to prepare |
| --- | --- |
| Mouse/keyboard provider | `ShipCommand` and the provider interface stay device-neutral |
| HOTAS and multi-device binding | Bindings store device GUID and name from day one |
| Axis calibration and throttle detents | Binding format has room for per-axis calibration data |
| Per-thruster model | Propulsion is its own component behind an interface (see Thrusters) |
| Atmosphere, drag and gravity wells | Environment effects arrive as modifiers or extra forces |
| Rumble | Thrust, boost and damage signals exist from the start |
| Profile swap transitions | `set_profile()` reserves an optional `transition_time` |

## Architecture

```
InputProvider ──► ShipCommand ──► FlightComputer ──► Propulsion ──► RigidBody3D
                                      ▲                                 │
                     FlightProfile + ModifierStack            signals / read-only state
                     (BoostComponent pushes modifiers)        (camera, effects, HUD, DebugOverlay)
```

Data flows one way, left to right. Profiles and modifiers shape the flight computer's limits; the body reports state outward through signals and never references its listeners.

**Components**

| Component | Type | Responsibility |
| --- | --- | --- |
| `InputProvider` | Node (abstract) | Reads a device and writes a `ShipCommand` each physics tick |
| `ShipCommand` | RefCounted struct | Device-neutral intent: axes, throttle target, buttons, look |
| `FlightComputer` | Node | Applies assist mode and speed cap; outputs desired accelerations |
| `Propulsion` | Node | Converts accelerations to force and torque from mass and inertia |
| `ShipController` | Node on the `RigidBody3D` | Runs the pipeline in `_integrate_forces`; owns profile and modifier stack |
| `FlightProfile` | Resource | Base handling, grouped into sub-resources |
| `ModifierStack` | RefCounted | Runtime adjustments with handles and ramped cap changes |
| `BoostComponent` | Node (optional) | Turns the boost command into a modifier, subject to a permission check |
| `DebugOverlay` | Node (optional) | Draws thrust, velocity and torque vectors |

**Principles**

- Composition over inheritance: each stage is a swappable child node behind a small interface.
- AI pilots, replays and network players produce `ShipCommand`s like any input provider.
- Mouse movement (later) is accumulated in `_input` and consumed once per physics tick, without multiplying by delta.
- Every exported parameter has an inspector tooltip, and the plugin ships a demo scene.

## Flight model

The flight model applies forces and torques to a `RigidBody3D` inside `_integrate_forces`, and is tuned by acceleration rather than raw force. That keeps handling stable when the hull's collision shapes or mass change.

**Axes and tuning**

- Six axes: pitch, yaw, roll, and translation forward/back, left/right and up/down.
- The profile sets maximum linear acceleration per local axis (m/s²) and maximum angular acceleration per axis (rad/s²).
- The propulsion component converts these to force and torque from the body's mass and inertia: force = mass × acceleration, torque = inertia × angular acceleration.
- All torque is applied in local space with quaternions or basis vectors. No Euler angles.
- Units are SI throughout.

**Assist modes**

| Mode | Linear | Angular | Typical use |
| --- | --- | --- | --- |
| Off | Pure Newtonian, no automatic counter-thrust | Input is torque; spin persists | Simulation, expert toggle |
| Rotation-only | Drift persists | Input sets a target turn rate; assist cancels unwanted spin | Simulation default |
| Full | Throttle sets a target velocity; assist cancels drift | Target turn rate as above | Arcade default |

Assists only use the thrust the ship has. They never move the body directly.

**Boost**

Boost is a channel in `ShipCommand`. An optional `BoostComponent` reads it, asks a permission check (a `Callable` or Resource the game supplies), and pushes a `boost` modifier onto the modifier stack while active. The flight computer reads the stack, so the assist and speed cap respond correctly. The plugin may ship a simple fuel/heat example, but games are expected to replace it.

**Required body setup**

Godot's defaults undermine Newtonian flight, so the ship scene or the controller enforces these on the body:

- Linear and angular damp mode set to Replace, with damping 0. The plugin owns all damping.
- `gravity_scale` = 0, unless the game uses gravity areas on purpose.
- `can_sleep` = false, so `_integrate_forces` and the assists keep running.
- Continuous collision detection on for fast ships, so they don't pass through thin colliders.

The controller should warn in the editor (configuration warnings) when any of these are wrong.

## Thrusters

Designers place `Thruster` nodes in the ship scene to set where each thruster is, which way it points and how much force it gives. A `ThrusterPropulsion` component implements the same `Propulsion` interface as the abstract version, so the rest of the pipeline is unchanged.

**Thruster node and ThrusterSpec**

Each thruster has two parts. A `ThrusterSpec` Resource describes the part itself. A `Thruster` node (extends `Marker3D`, runs as a `@tool` script) describes where it is mounted. Upgrading a thruster means swapping its spec.

| `ThrusterSpec` (the part) | `Thruster` node (the mount) |
| --- | --- |
| `max_thrust` (N) | Position, and direction: the node's −Z axis is the exhaust direction; force on the ship is opposite |
| `spool_up_time`, `spool_down_time` | `groups`, such as `main`, `rcs`, `retro` |
| Gimbal range (post-MVP) | `enabled` |
| `max_health` | Current health |
| Effect and sound hints, display name, tier | Current throttle; signal `throttle_changed(value)`, 0 to 1 |

Rule of thumb: a value that changes when a better part is bolted on belongs in the spec. A value that depends on where the part sits on this ship belongs on the node. Designers aim a thruster by rotating its node or with `look_at` toward the flame's direction.

**Upgrades**

1. The game assigns a new spec, for example `thruster.spec = load("res://thrusters/ion_mk2.tres")`, or upgrades a whole group with `ship.set_thruster_spec("main", spec)`.
2. The node's setter emits `spec_changed`.
3. `ThrusterPropulsion` rebuilds its contribution table and emits `limits_changed`.
4. The ship controller re-caches the limits; the flight computer uses them from the next tick.

**Spec rules**

- Specs are shared: every thruster using `ion_mk1.tres` points at one instance. Upgrade by swapping specs, never by editing one at runtime. A one-off part uses `duplicate()`.
- The `@tool` node listens to its spec's `changed` signal, so the gizmo and handling summary update when a designer edits the spec file.
- Spec swaps are permanent part changes. Temporary effects (boost, damage penalties) stay in the modifier stack.
- Save games store each mount's spec as a resource path string in `ConfigFile` or JSON, not as a serialized Resource.
- Games can extend `ThrusterSpec` with their own fields (heat, fuel use) through `class_name` inheritance; the plugin ignores fields it doesn't know.
- Spec upgrades change handling only in Physical mode. In Abstract and Visual modes, games upgrade handling by swapping `FlightProfile`; in Visual mode a spec swap can still change effects.

**Designer tooling**

- **Gizmo:** an arrow on each thruster in the flame direction, its length scaled by `max_thrust`, colored by group.
- **Handling summary:** the ship's inspector shows, live in the editor, the maximum acceleration the layout gives on each axis (m/s² and rad/s²) and any unwanted torque at full main thrust.
- **Warnings:** main engines whose combined force doesn't pass through the center of mass, and any axis no thruster can produce.
- **Blender import:** an `EditorScenePostImport` script converts empties named by convention (for example `thruster_main_L`) into `Thruster` nodes.

**Propulsion modes**

The profile chooses one mode.

| Mode | Flight forces come from | Thrusters are used for | Typical use |
| --- | --- | --- | --- |
| Abstract | Profile accelerations | Nothing; no thrusters needed | Prototypes, simple ships |
| Visual | Profile accelerations | Effects and sound; throttles estimated from the command | Arcade |
| Physical | The thruster layout | Real forces and torques; the profile can only scale or limit them | Simulation |

In Physical mode, a damaged thruster changes handling directly. In Visual mode, damage pushes a modifier instead.

**Allocation**

In Physical mode, the allocator turns the flight computer's requested force and torque into a throttle per thruster.

1. **Contribution table:** each thruster's force and torque at full power in ship space, 6 values per thruster. Rebuilt when thrusters are added, removed, enabled, disabled, damaged or given a new spec.
2. **MVP solver:** for each axis command, fire the thrusters that contribute in that direction, in proportion to the command. Fast and easy to debug; asymmetric layouts produce some unwanted side forces, which the assists mostly absorb.
3. **Later solver:** non-negative least squares picks throttles from 0 to 1 that best match the request. Thrusters can't pull, so plain least squares doesn't apply.

The allocator sits behind an interface so the solver can be swapped without changing `ThrusterPropulsion`.

## Speed caps

Each profile picks one `cap_mode`. Arcade presets use `DRAG`; simulation presets use `ASSIST_TARGET`.

| Mode | How it works | Outside impulses (knockback, explosions) | Best for |
| --- | --- | --- | --- |
| `NONE` | No limit | Fully kept | Pure Newtonian flight |
| `ASSIST_TARGET` | The throttle's target speed tops out at the cap; the assist brakes back to it with real thrust | Kept; the ship slows gradually | Simulation |
| `DRAG` | Below the cap, normal flight. Above it, drag that grows with the overshoot pulls speed back within a fraction of a second | Felt briefly, then damped | Arcade (recommended) |
| `CLAMP` | Velocity is limited directly in `_integrate_forces` | Cut off | Strict arcade, level-design guarantees |

**Caps per local axis.** Profiles can set separate caps for forward, reverse, lateral and vertical speed. `CLAMP` must clamp each local axis, not just total speed with `limit_length`, or the per-axis caps won't hold.

**Caps and assist modes.** `ASSIST_TARGET` only enforces a cap in Full assist. In rotation-only and Off modes the ship has no cap. That is intended for simulation, and the profile should show an editor warning if a profile pairs `ASSIST_TARGET` with a default assist mode other than Full.

**Boost ending.** The top speed must not drop all at once when boost ends, or `CLAMP` mode snaps the ship's speed. Two settings handle this:

- **Fade:** the main tool. The boost modifier's fade-out brings the speed cap down gradually.
- **Cap limiter:** a backstop in `CapSettings` that stops the speed cap dropping faster than a set amount per second. It catches drops a fade doesn't cover, such as a modifier with no fade-out or a profile swap to a slower profile. Its default is loose, so it only matters when no fade was used.

**Clamp timing.** Depending on when the engine integrates forces relative to the callback, `CLAMP` may overshoot by one tick. Test this on both GodotPhysics and Jolt.

## Flight profiles and the modifier stack

A ship's base handling comes from one `FlightProfile` Resource. Everything that changes handling at runtime goes through the modifier stack, never by editing the profile.

**FlightProfile**

- One active profile per ship. Arcade and simulation are shipped presets that users duplicate and edit.
- Fields are grouped into sub-resources: `AssistSettings`, `CapSettings`, `AngularResponse`, `LinearResponse`, `BoostSettings`.
- Because profiles are never blended, fields can be enums, booleans and `Curve` resources freely.
- `ship.set_profile(profile)` swaps profiles for difficulty settings, ship classes or combat modes. An optional `transition_time` (post-MVP) briefly lerps the *effective outputs*, not the profile.
- Profiles are read-only at runtime. Ships sharing `arcade.tres` share one instance, and sub-resources saved as separate files are shared across presets. A ship that needs its own copy calls `duplicate(true)`.

**Modifier stack**

Any source (boost, damage, cargo, power distribution, environment) can adjust handling without writing to base values.

**A modifier** is a `ShipModifier` (`RefCounted`) with:

- `target`: one of a fixed list the plugin defines (linear and angular acceleration per axis, speed cap per axis, assist strength). Each target has a minimum and maximum.
- `op` and `value`: MULTIPLY, ADD or OVERRIDE. `priority` applies to overrides only.
- `fade_in`, `fade_out` (seconds): how quickly the modifier's effect comes in and goes away.
- `duration`: seconds, or −1 for "until removed".
- `stack_key` and `policy`: STACK (always add), REPLACE (replace the active one with the same key) or IGNORE (keep the active one).

**Adding and removing**

1. A source calls `var h := ship.modifiers.push(mod, self)`.
2. The stack applies the stacking policy if `stack_key` is set.
3. It stores the modifier and returns handle `h`. Only that handle can remove it.
4. It connects the owner's `tree_exiting` signal, so a freed source's modifiers are removed automatically.
5. The target is marked dirty; nothing is recalculated yet.
6. `modifiers.remove(h)` starts the modifier's fade-out; it is deleted once the fade finishes.

**Each physics tick**

1. The ship controller calls `modifiers.tick(dt)`: fades advance each modifier's weight (0 to 1), timed modifiers count down and start fading out, and finished modifiers are deleted. Targets with a fade in progress stay dirty.
2. The controller resolves each dirty target:
   1. Multipliers multiply together, each counting as `lerp(1, value, weight)`.
   2. Additions sum, each scaled by its weight.
   3. Result = base × multipliers + additions.
   4. The highest-priority override, if any, replaces the result, blended in by its weight. Ties go to the newest.
   5. The result is clamped to the target's minimum and maximum, cached, and the dirty flag cleared.
3. Changed acceleration targets make Abstract-mode propulsion emit `limits_changed`. The stack emits `target_changed(target, value)` for HUD and debugging.
4. The flight computer receives the effective settings. It never sees modifiers.

Example: base forward acceleration 20 m/s², damaged engine ×0.8, boost ×1.5, cargo −2 gives 20 × 0.8 × 1.5 − 2 = 22 m/s². With boost halfway through a 1 s fade-out it counts as ×1.25, giving 18 m/s²; after the fade, 14 m/s².

**Debugging:** `modifiers.get_active(target)` lists what affects a value. The debug overlay shows each target's base value, effective value and active modifiers.

## Input

Input providers turn device input into a `ShipCommand` once per physics tick. The flight code never reads a device.

**ShipCommand fields**

- Six axes, each −1 to 1: `pitch`, `yaw`, `roll`, `strafe_x`, `strafe_y`, `thrust_z`.
- `throttle_target`: the stored target speed fraction used in Full assist.
- Buttons: `boost`, `brake`, `all_stop`, `assist_cycle`.
- `look_x`, `look_y`: ignored by flight, read by the camera addon.

**Processing pipeline for each controller**

1. **Read raw** stick and trigger values from the bound device.
2. **Per-stick stage:** radial deadzone (inner and outer) on the stick's two axes together, then rescale so output starts at 0 just past the deadzone. This must happen before axes are split into commands, since a radial deadzone needs both axes.
3. **Per-axis stage:** sensitivity, invert, response curve (exponent or `Curve`), optional smoothing.
4. **Map** each processed axis to a `ShipCommand` field through the bindings.

Triggers read 0 to 1 in Godot, so they need their own deadzone and no centering.

**Throttle**

Triggers spring back, so in Full assist they can't set the target speed directly (releasing them would brake the ship). The controller uses incremental throttle: triggers raise or lower a stored `throttle_target`, with a button for cruise-hold or zero. In Off and rotation-only assist, triggers drive thrust directly.

**Default controller layout**

| Input | Command |
| --- | --- |
| Left stick | Pitch and yaw |
| Right stick | Roll and lateral strafe |
| Right / left trigger | Throttle up / down (incremental), or forward / reverse thrust when assist is off |
| Bumpers | Vertical strafe up / down |
| Hold left stick click | Free-look: right stick drives `look_x` / `look_y` instead |
| A / Cross | Boost |
| B / Circle | Brake |
| D-pad | Assist cycle, all-stop, cruise-hold |

The layout is only a default. Rebinding covers alternatives such as a modifier button that swaps stick roles.

## Rebinding and persistence

Players rebind buttons and axes in-game, and only their changes are saved to `user://`. Shipped defaults stay in `res://`, so updated defaults reach players who never changed that binding.

**Binding data**

A binding links one physical input to one `ShipCommand` field:

- Device GUID and device name (not Godot's device index, which changes with plug-in order).
- Input type and index: button, axis or trigger.
- For axes: deadzone, sensitivity, invert, curve, and room for calibration data (min, max, center) for later HOTAS support.

At runtime a custom binding layer resolves each GUID to the current device index. It does not rely on `InputMap`, which only knows device indexes.

**Save format**

- Defaults in `res://` may be Resources.
- Player changes in `user://` are saved as `ConfigFile` or JSON, never `.tres`. Loading a Resource can run scripts embedded in it, which is a risk when players share config files.
- The file carries a version number so later releases can migrate it.
- Provide reset-to-default per command and for everything.

**Rebind UI**

Binding data and logic stay separate from any UI. The plugin may ship a basic rebind menu as an example, and games build their own on the same API.

## Camera integration

A separate camera addon drives the camera. This plugin provides only what that addon needs to follow the ship.

- **Read-only state:** linear and angular velocity, local-space acceleration, G-force (smoothed so collision spikes don't trigger effects), boost active, current assist mode.
- **Signals:** boost started and ended, assist mode changed, impact.
- **Anchors:** optional `Marker3D` children (`CameraAnchor`, `CockpitAnchor`) in the ship scene.
- **Look input:** `look_x` and `look_y` in `ShipCommand`, rebindable like any axis.
- **Physics interpolation:** document that the project must enable physics interpolation and that the camera must read `get_global_transform_interpolated()` in `_process`. Enabling the setting alone doesn't stop jitter.

## Known risks and open decisions

**Risks**

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Godot's joypad layer is built around gamepads | HOTAS axes or buttons may not all reach Godot | Prototype HOTAS input early, before designing around specific devices |
| Identical devices share a GUID | Two identical sticks, or co-op players on identical pads, can't be told apart by GUID alone | Use GUID for binding layouts, device index plus player assignment for ownership |
| Physics is not deterministic across machines | Replaying `ShipCommand`s drifts; networking needs state sync and prediction | Don't promise input-only replays or lockstep; the command path makes networking cleaner, not free |
| `CLAMP` may overshoot by a tick | Brief speed over the cap | Test on GodotPhysics and Jolt; prefer `DRAG` |

**Open decisions**

- [ ] Local co-op: how providers and devices are assigned to players.
- [ ] Whether the default assist mode can be changed in play, or only through the profile.
- [ ] Whether the plugin ships an example rebind menu and fuel/heat boost permission, or only the APIs.
- [ ] Minimum supported Godot 4 version (affects physics interpolation and Jolt availability).
