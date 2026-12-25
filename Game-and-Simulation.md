# Game and Simulation

This guide covers the math, physics, ECS, audio, and controller input packages in [`hlangdev/hllibs`](https://github.com/hlangdev/hllibs).

| Package | Purpose | Memory Model |
| :--- | :--- | :--- |
| [`hl_linalg`](https://github.com/hlangdev/hllibs/tree/main/hl_linalg) | 2D/3D/4D vectors, `Mat3`/`Mat4`, quaternions, rays, planes, frustums, AABBs, and `F64` variants | `@[nogc]` `@[repr(C)]` value structs |
| [`hl_physics`](https://github.com/hlangdev/hllibs/tree/main/hl_physics) | 2D/3D collision shapes, sweeps, flat BVH, sequential-impulse rigid-body worlds, and optional GPU batched ray-sphere queries | `@[nogc]` shapes/queries; manual-free `Bvh`; GC worlds; optional `hlgpu` batch |
| [`hl_ecs`](https://github.com/hlangdev/hllibs/tree/main/hl_ecs) | Generational entities, sparse-set component stores, change ticks, queries, hierarchy, and scheduler | GC-managed stores; zero-GC `*_into` query slices |
| [`hl_audio`](https://github.com/hlangdev/hllibs/tree/main/hl_audio) | Sample DSP, WAV/QOA/FLAC/HLAV codecs, biquad/delay/reverb, 3D spatial audio, ring buffer, mixer, OS sinks | `@[nogc]` DSP/spatial math; GC clips/mixer |
| [`hl_gamepad`](https://github.com/hlangdev/hllibs/tree/main/hl_gamepad) | Normalized gamepad state with IMU/battery, SDL2/3 `gamecontrollerdb.txt` mappings, USB HID decoders, Linux/FreeBSD `evdev`, Windows XInput & macOS IOKit probes, `InputMap`, `GamepadManager` | `@[nogc]` deadzones & USB HID decoders; GC manager/actions |

Each package can be pinned individually (`hlpkg pin hl_linalg`, then `import "hl_linalg" as la`) or imported through a monorepo pin (`hlpkg pin hllibs`, then `import "hllibs/hl_linalg" as la`).

---

## `hl_linalg`

`hl_linalg` provides single-precision (`F32`) linear algebra types in `hl_linalg` and double-precision (`F64`) counterparts in `hl_linalg/f64`. Matrices use column-major `StaticArray[F32, 9]` (`Mat3`) and `StaticArray[F32, 16]` (`Mat4`), matching `hlgraphics` and `hlshaders`.

### Key Types and Operations

- **Vectors:** `Vec2`, `Vec3`, `Vec4` with `+`, `-`, `*`, `/`, `==`, `neg`, `dot`, `cross` (`Vec3`), `perp_dot` (`Vec2`), `length`, `length_sq`, `distance`, `normalize`, `lerp`, `min_comp`, `max_comp`, `clamp` (`Vec3`), `reflect` (`Vec3`), `approx_eq`, and `.to_f64()`.
- **Matrices:** `Mat3` (`mat3_identity`, `mat3_from_cols`, `mat3_from_mat4`, `mat3_normal_matrix`) and `Mat4` (`mat4_identity`, `mat4_translate`, `mat4_scale`, `mat4_rotate_x`/`y`/`z`, `mat4_perspective`, `mat4_perspective_vk`, `mat4_ortho`, `mat4_look_at`, `mat4_compose`, `mat4_decompose` returning `Mat4Decomp?`, `transpose`, `determinant`, `inverse`, `transform_point`, `transform_dir`).
- **Quaternions:** `Quat` (`quat_identity`, `quat_from_axis_angle`, `quat_from_mat3`, `quat_from_euler_xyz`, `quat_look_rotation`, `quat_slerp`, `conjugate`, `rotate_vec3`, `to_mat4`).
- **Geometry & Culling:** `Aabb`, `Ray`, `Plane` (`plane_from_point_normal`), `Sphere`, and `Frustum` (`frustum_from_view_proj`, `frustum_from_view_proj_vk`), plus `ray_plane_intersect`, `ray_sphere_intersect`, `ray_aabb_intersect`, and `ray_triangle_intersect`.
- **Double Precision** (`hl_linalg/f64`): `Vec2d` (`perp_dot`), `Vec3d` (`reflect`, `project`, `reject`), `Vec4d`, `Mat4d` (`transform_dir`, `mat4d_rotate_x`/`z`, `mat4d_perspective_vk`, `mat4d_ortho`), `Quatd` (`rotate_vec3`, `slerp`), and `Aabbd`.

### Example

```h
import "hl_linalg" as la

def build_camera_vp(aspect: F32) -> la.Mat4
  eye = la.vec3(0.0.to_f32, 2.0.to_f32, 6.0.to_f32)
  target = la.vec3(0.0.to_f32, 0.0.to_f32, 0.0.to_f32)
  up = la.vec3(0.0.to_f32, 1.0.to_f32, 0.0.to_f32)

  view = la.mat4_look_at(eye, target, up)
  proj = la.mat4_perspective_vk(1.0472.to_f32, aspect, 0.1.to_f32, 200.0.to_f32)
  proj * view
end
```

---

## `hl_physics`

`hl_physics` builds on `hl_linalg` to provide `@[nogc]` 2D/3D collision queries, a flat index-based BVH, and discrete sequential-impulse rigid-body worlds.

### Key Types and Operations

- **Shapes & Queries** (`@[nogc]`, `@[repr(C)]`): `Circle2D`, `Rect2D`, `Obb2D`, `Sphere`, `Capsule3D`, `Plane`, `Ray`, `Triangle`, `Obb3D`, `RayHit`, `ContactManifold`, and `SensorOverlap`. Contact normals point from shape A toward shape B.
  - 2D overlaps: `circle_circle`, `circle_rect`, `rect_rect`, `circle_obb2d`, `obb2d_obb2d`.
  - 3D overlaps: `aabb_aabb`, `sphere_sphere`, `sphere_aabb`, `sphere_obb`, `capsule_sphere`, `capsule_obb`, `obb_obb` (15-axis SAT with face polygon clipping and edge-edge closest points).
  - Rays & sweeps: `ray_aabb`, `ray_obb`, `ray_sphere`, `ray_capsule`, `ray_plane`, `ray_triangle` (Moller-Trumbore), `sweep_sphere_*`, and `sweep_capsule_*`.
- **Flat BVH** (`Bvh`): `bvh_new`, `build`, `query_aabb`, `query_aabb_into`, `raycast`, `raycast_with`, `raycast_all_into`, and idempotent `destroy`.
- **Rigid-Body Worlds:** `PhysicsWorld2D` (`RigidBody2D`) and `PhysicsWorld3D` (`RigidBody3D`) with static and dynamic bodies, collision layers/bitmasks, sensor/trigger overlap lists (`sensor_overlaps()`), automatic sleeping and waking (`wake()`, `set_sleeping()`), restitution with velocity threshold, Coulomb friction, and Baumgarte positional stabilization.
- **3D Constraints & World Sweeps:** `DistanceJoint3D` (fixed or min/max range with compliance), `SpringJoint3D` (Hooke spring and damping), `HingeJoint3D` (anchor point and hinge axis alignment), and `PhysicsWorld3D.sweep_sphere` / `sweep_capsule`.
- **Optional GPU Batched Raycasts** (`hl_physics/gpu_batch`): `PhysicsGpu` (`open_physics_gpu`, `raycast_spheres_batch`, `destroy`), `BatchRayHit`, and `kernel_ray_sphere_batch_f32_builder` built on `hlgpu` SPIR-V 1.3 for closest-hit ray-vs-sphere batches on Vulkan 1.1+ GPUs.

### Example

```h
import "hl_linalg" as la
import "hl_physics" as phys

def simulate_drop() -> Void
  world = phys.PhysicsWorld3D.new(la.vec3(0.0.to_f32, -9.81.to_f32, 0.0.to_f32))
  _ = world.add_body(phys.rigid_body_3d_box(
    la.vec3(0.0.to_f32, -1.0.to_f32, 0.0.to_f32),
    la.vec3(10.0.to_f32, 1.0.to_f32, 10.0.to_f32),
    0.0.to_f32,
    true
  ))
  ball = world.add_body(phys.rigid_body_3d_sphere(
    la.vec3(0.0.to_f32, 4.0.to_f32, 0.0.to_f32),
    0.5.to_f32,
    1.0.to_f32
  ))

  i: Usize = 0
  while i < 60
    world.step((1.0 / 60.0).to_f32)
    i += 1
  end
  _ = world.get_body(ball)
end
```

### Limits and Behavior

- `Bvh` allocates its node, index, and AABB buffers via `Heap.alloc_slice`; call `bvh.destroy()` (or `defer bvh.destroy()`) when finished. `build()` frees prior buffers before rebuilding. BVH traversal uses a fixed 64-entry stack.
- `PhysicsWorld2D` checks pairs with brute-force iteration and supports circles and `Obb2D` boxes.
- `PhysicsWorld3D` uses BVH broadphase and discrete fixed-step integration without continuous collision detection (CCD). `PhysicsWorld3D.raycast` tests exact `Sphere`, `Obb3D`, and `Capsule3D` shapes while skipping sensor bodies. `PhysicsWorld3D.sweep_capsule` tests capsule-vs-capsule against the target's world AABB and uses exact sweeps for spheres and boxes.
- `hl_physics/gpu_batch` depends on sibling `hlgpu` and requires a Vulkan 1.1+ compute driver (`open_physics_gpu()` returns `nil` when unavailable); GPU acceleration covers batched ray-sphere queries only.

---

## `hl_ecs`

`hl_ecs` is a generational sparse-set Entity Component System with change-detection ticks, multi-store queries, entity hierarchies, deferred commands, and a staged scheduler.

### Key Types and Operations

- **Entities:** `Entity` (`id: U32`, `gen: U32`, `raw()`, `is_null()`, `entity_from_raw`) and `EntityAllocator` (`spawn`, `despawn`, `is_alive`, `alive_count`, `capacity`, `clear`).
- **Component Stores & Change Detection:** `Store[T]` (`insert`, `get`, `set`, `remove`, `has`, `clear`, `len`, `entities`, `values`, `each`, `each_mut`) keeps dense arrays packed with O(1) swap-remove and tracks per-entity `added_tick` and `changed_tick` (`added_since`, `changed_since`, `each_added`, `each_changed`). Register stores with `register_store[T](world, store)` so `world.despawn(e)` removes components and `world.advance_tick()` updates store ticks.
- **Tags & Resources:** `TagSet` (payload-free sparse set), `Resource[T]` typed singleton slot, and named tag/scalar helpers on `EcsWorld` (`add_tag`, `has_tag`, `remove_tag`, `set_i64`/`get_i64`, `set_f64`/`get_f64`, `set_str`/`get_str`).
- **Queries & Exclusions:** `intersect2`/`3`/`4`, `intersect2_into`/`3_into`/`4_into`, `query2`/`3`/`4`, plus `*_without` variants that exclude entities present in any `EntityFilter` (`Store[E]` or `TagSet`). Multi-store queries always iterate the smallest sparse set first.
- **Deferred Edits, Hierarchy, and Scheduler:**
  - `CommandBuffer` (`defer_spawn`, `defer_spawn_with`, `defer_despawn`, `defer_fn`, `flush`) queues structural changes while iterating.
  - `Hierarchy` (`set_parent`, `remove_parent`, `parent_of`, `children_of`, `walk_descendants`, `despawn_recursive`) includes cycle detection and integrates with `register_hierarchy(world, h)`.
  - `Scheduler` runs systems across `SystemStage` (`startup`, `pre_update`, `update`, `post_update`, `render`) via `run_startup` and `run_frame`.

### Example

```h
import "hl_ecs" as ecs

struct Pos
  x: F32
  y: F32
end

struct Vel
  dx: F32
  dy: F32
end

def step_entities() -> Void
  world = ecs.EcsWorld.new()
  pos = ecs.Store[Pos].new()
  vel = ecs.Store[Vel].new()
  ecs.register_store[Pos](world, pos)
  ecs.register_store[Vel](world, vel)

  e = world.spawn()
  _ = pos.insert(e, Pos.new(0.0.to_f32, 0.0.to_f32))
  _ = vel.insert(e, Vel.new(1.0.to_f32, 2.0.to_f32))

  ecs.query2[Pos, Vel](pos, vel, fn(ent: ecs.Entity, p: Pos, v: Vel) -> Void do
    _ = pos.set(ent, Pos.new(p.x + v.dx, p.y + v.dy))
  end)
end
```

### Limits and Behavior

- `Entity` reserves `gen == 0` for the null handle (`Entity.zero()` / `entity_null()`) and `id == 0xFFFFFFFF` as the sparse sentinel; at most `2^32 - 1` entities can be alive simultaneously, and generation counters wrap from `0xFFFFFFFF` to `1`.
- `Store[T]`, `CommandBuffer`, `Scheduler`, `Hierarchy`, and `EcsWorld` use GC-managed `Array[T]` storage. Use `intersect*_into` with `with_arena` slices when you need zero-GC query output buffers.

---

## `hl_audio`

`hl_audio` provides sample DSP primitives, RIFF/WAVE, QOA, FLAC, and native HLAV codecs, biquad/delay/reverb effects, 3D spatial audio, a thread-safe ring buffer, a multi-voice software mixer, and dynamic OS audio sinks loaded via `std/ffi`.

### Key Features

- **Sample DSP:** `f32_to_s16`, `s16_to_f32`, NaN-safe clipping (`clamp_sample`, `clip_f32_inplace`, `clip_f32_copy`), constant-power mono-to-stereo panning (`pan_mono_to_stereo`), stereo balance (`pan_stereo`), and linear resampling (`resample_linear_f32`, `LinearResampler`).
- **Codecs:**
  - **WAV:** `wav_encode_pcm16`, `wav_encode_f32`, and `wav_decode` for uncompressed PCM (8/16/24/32-bit), IEEE float (32/64-bit), and `WAVE_FORMAT_EXTENSIBLE` PCM/float up to 32 channels and 768 kHz.
  - **QOA:** `qoa_encode`, `qoa_encode_s16`, `qoa_decode`, `qoa_decode_s16`, and `clip_from_qoa` (1..8 channels, 4-tap LMS prediction).
  - **FLAC:** `flac_decode`, `flac_decode_i32`, `clip_from_flac`, and `flac_encode_verbatim` (handles `CONSTANT`, `VERBATIM`, `FIXED`, and `LPC` subframes with Rice/Rice2 residuals and CRC-8/CRC-16 checks).
  - **HLAV** (`hl_audio/hlav`, re-exported): Native pure-H HLAV (`.hlav`) v1 container and codec implementing Modes `0` (`HLAV-LMS`), `1` (`HLAV-MDCT`), and `2` (`HLAV-LOSSLESS`), IEEE 802.3 CRC32 verification (`hlav_crc32`, `hlav_verify`), header and `"HSKT"` seek-table parsing (`hlav_parse_header`, `hlav_parse_seek_table`), `HlavStream` chunked streaming decoder with O(log N) seek and gapless looping, `encode_hlav` / `decode_hlav` / `clip_from_hlav`, and magic-byte format auto-detection (`decode_audio_bytes`, `load_audio_file`) covering HLAV alongside WAV, FLAC, and QOA.
- **Effects & Spatial Audio:** `@[nogc]` `BiquadFilter` (`biquad_lowpass`, `biquad_highpass`, `biquad_bandpass`, `biquad_notch`, `biquad_peaking_eq`), `DelayLine`, `SimpleReverb` (Schroeder comb/allpass reverb), and `@[nogc]` 3D spatialization (`SpatialListener`, `SpatialSource`, `DistanceModel`, `compute_spatial_gain_pan`).
- **Ring Buffer & Mixer:** Thread-safe `AudioRing` (`write_frames`, `read_frames`, `read_frames_padded`, `peek_frames`, `skip_frames`, `clear`) and `AudioMixer` / `AudioVoice` (`add_clip`, `play`, `pause`, `stop`, `mix_interleaved_f32`, `mix_interleaved_s16`) with per-voice resampling.
- **Output Sinks:**
  - Headless `NullAudioDevice` (`open_null`) for testing and offline rendering.
  - Linux and FreeBSD playback via `std/ffi`: PulseAudio (`libpulse-simple.so.0`) and ALSA (`libasound.so.2`, with S16 fallback), probing `/usr/local/lib/` candidates on FreeBSD alongside standard Linux paths.
  - Windows playback via `std/ffi`: `winmm.dll` (`waveOut*`).

### Example

```h
import "hl_audio" as audio

def mix_to_null() -> Void
  samples: Array[F32] = [0.0.to_f32, 0.25.to_f32, 0.5.to_f32, 0.25.to_f32]
  clip = audio.AudioClip.new(samples, 48000, 1)

  mx = audio.AudioMixer.new(48000, 2)
  v = mx.add_clip(clip, 0.8.to_f32, -0.5.to_f32, false)
  v.play()

  match audio.open_null(48000, 2)
  when .ok(dev)
    buf = StaticArray[F32, 8].zero()
    _ = mx.mix_interleaved_f32(buf.as_slice)
    _ = dev.write_frames(buf.as_slice)
    dev.close()
  when .err(_)
  end
end
```

### Limits and Behavior

- **Probe-only OS backends:** PipeWire (`probe_pipewire` / `has_pipewire` checking `libpipewire-0.3.so.0` on Linux and FreeBSD), Windows WASAPI (`probe_wasapi` checking `ole32.dll`/`mmdevapi.dll`), and macOS AudioToolbox (`probe_audiotoolbox` checking `AudioToolbox.framework/AudioToolbox`) are **probe-only**; native stream loop playback is not implemented for those three backends.
- Missing OS audio libraries or stopped audio daemons return `Result.err(...)` without crashing.
- `wav_decode` rejects compressed WAV formats.

---

## `hl_gamepad`

`hl_gamepad` provides a normalized controller model with IMU and battery telemetry, stick and trigger deadzone shaping, SDL2/3 `gamecontrollerdb.txt` controller mapping, portable `@[nogc]` USB HID report decoders, Linux and FreeBSD `evdev` support, Windows XInput and macOS IOKit dynamic probing, an action/chord/repeat `InputMap`, and a multi-slot `GamepadManager`.

### Key Features

- **Controller State** (`hl_gamepad/state`, `hl_gamepad/buttons`): `GamepadButtons` enum and bitmask constants (`btn_a`, `btn_b`, `btn_x`, `btn_y`, `btn_lb`, `btn_rb`, `btn_back`, `btn_start`, `btn_guide`, `btn_ls`, `btn_rs`, `btn_dpad_up`/`down`/`left`/`right`), `GamepadState` (`lx`, `ly`, `rx`, `ry`, `lt`, `rt`, `buttons`, `prev_buttons`, `connected`, `vendor`, `product`, `name`, 6-axis IMU `gyro_x`/`y`/`z` in rad/s and `accel_x`/`y`/`z` in g, `has_imu`, `battery_pct`, `charging`), `is_down()`, `just_pressed()`, `just_released()`, and `@[nogc]` `DeadzoneConfig` (radial, axial, outer threshold, and trigger deadzones).
- **SDL2/3 `gamecontrollerdb.txt` Mapping** (`hl_gamepad/mapping`): `sdl_guid_from_ids()`, `parse_mapping_line()` supporting buttons (`bN`), axes (`aN`, `aN~`, `+aN`, `aN-`), hats (`hN.M`), and `platform:` tags, `MappingDb` / `mapping_db_with_builtins()` pre-loaded with 27 built-in mappings across Linux, Windows, and macOS (Xbox 360, Xbox One/Series, DualShock 4 v1/v2, DualSense, Nintendo Switch Pro, Steam Deck, and 8BitDo Pro 2), plus `@[nogc]` `apply_raw_state()`.
- **USB HID Decoders & macOS IOKit Probe** (`hl_gamepad/hid_macos`): Portable `@[nogc]` decoders for generic 8-byte USB HID gamepads (`decode_hid_generic_report`), 64-byte Sony DualSense USB report `0x01` (`decode_dualsense_usb_report`), and 64-byte Sony DualShock 4 USB report `0x01` (`decode_dualshock4_usb_report`) including gyro, accelerometer, and battery/charging telemetry, plus dynamic `dlopen`-based `probe_macos_iokit()` under `@[cfg(macos)]`.
- **Action, Chord & Repeat Mapping** (`hl_gamepad/actions`): `InputMap`, `ActionBinding`, and `ActionState` for binding named actions to single buttons (`bind_button`), multi-button chords (`bind_chord`), trigger thresholds (`bind_trigger`), or directional stick axes, with `update(state, dt_ms)` tracking `active`, `just_pressed`, `just_released`, `repeated` (configurable delay/interval), `held_ms`, and analog `value`.
- **Linux and FreeBSD `evdev`** (`hl_gamepad/evdev_linux`): Opens `/dev/input/event0..event31` (`O_RDONLY | O_NONBLOCK`) using platform-aware `errno`, `O_NONBLOCK`, `EAGAIN`, and `_IOC` constants, decodes 24-byte `struct input_event` records, queries device info via `EVIOCGNAME`/`EVIOCGID`/`EVIOCGABS`, normalizes axes with `AbsInfo`, maps buttons and `ABS_HAT0X`/`ABS_HAT0Y`, and builds 48-byte `ff_effect` rumble packets (`EVIOCSFF` / `FF_RUMBLE`).
- **Windows XInput** (`hl_gamepad/xinput_win`): Dynamically probes `xinput1_4.dll` (falling back to `xinput9_1_1.dll`, `xinput9_1_0.dll`, `xinput1_3.dll`) via `std/ffi` (`XInputGetState`, `XInputSetState`), and decodes/encodes 16-byte `XINPUT_STATE` and 4-byte `XINPUT_VIBRATION` buffers on all platforms.
- `GamepadManager`: Manages 1..16 slots (default 4) with `connect_virtual`, `feed_evdev_bytes`, `feed_xinput_bytes`, `feed_hid_report`, `mapping_db`, `poll`, `set_rumble`, `set_deadzone`, `set_abs_info`, and opt-in `scan_devices`.

### Example

```h
import "hl_gamepad" as gp

def poll_virtual_pad() -> Void
  mgr = gp.GamepadManager.new(4)
  defer mgr.close()

  imap = gp.InputMap.new(350, 80)
  imap.bind_button("jump", gp.btn_a)
  imap.bind_chord("special", gp.btn_lb | gp.btn_rb)

  _ = mgr.connect_virtual(0, "Virtual Pad", 0x045E, 0x028E)
  mgr.poll()
  st = mgr.state(0)
  imap.update(st, 16)
  if imap.just_pressed("jump")
    _ = mgr.set_rumble(0, 0.5.to_f32, 0.25.to_f32, 200)
  end
end
```

### Limits and Behavior

- Windows XInput dynamic loading is probe-only on non-Windows hosts, and macOS IOKit (`probe_macos_iokit`) is dynamic probe-only; the 16-byte `XINPUT_STATE`, 4-byte `XINPUT_VIBRATION`, and `@[nogc]` USB HID report decoders work on all platforms.
- `evdev` on Linux and FreeBSD opens devices read-only (`O_RDONLY | O_NONBLOCK`) by default; writing hardware force-feedback rumble requires `O_RDWR | O_NONBLOCK` permissions on `/dev/input/event*`.
- Raw `evdev` and XInput axes preserve hardware polarity (`min..max` mapped directly to `[-1.0, 1.0]`).
