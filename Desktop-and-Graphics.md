# Desktop and Graphics

This guide covers the nine `hllibs` packages for desktop windowing, GPU compute, 2D/3D rendering, immediate-mode GUIs, GPU shaders, Vulkan demos, image codecs, glTF 2.0 assets, and terminal user interfaces:

- [`hlwin`](#hlwin)
- [`hlgpu`](#hlgpu)
- [`hlgraphics`](#hlgraphics)
- [`hlgui`](#hlgui)
- [`hlshaders`](#hlshaders)
- [`hlflock`](#hlflock)
- [`hl_image`](#hl_image)
- [`hl_gltf`](#hl_gltf)
- [`hl_tui`](#hl_tui)

---

## `hlwin`

Windowing and input library with a unified `@[nogc]` API across Wayland, X11/XWayland, and Win32.

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hlwin` | Package root re-exporting all submodules |
| `hlwin/events` | `WinInput`, `MouseButton` (`left`, `right`, `middle`), `EditKey`, `CursorShape`, `DisplayBackend` (`auto`, `wayland`, `x11`, `win32`), `WinPixelBuffer`, `win_input_ctrl_shortcut`, and keymap helpers (`win_evdev_to_ascii`, `win_evdev_to_edit_key`, `win_x11_keysym_to_edit_key`, `win_vk_to_edit_key`) |
| `hlwin/wayland` | Pure-H AF_UNIX Wayland wire client (`WlWindow`, `wl_window_open`, `wl_window_open_mode`, `wl_window_set_fullscreen`, `wl_window_set_pointer_lock`, `wl_window_is_pointer_locked`, `wl_window_set_clipboard`, `wl_window_get_clipboard`, `wl_pump_events`, `wl_window_present`, `wl_window_close`) |
| `hlwin/x11` | Dynamic `libX11.so.6` backend (`X11Window`, `x11_window_open`, `x11_window_open_mode`, `x11_window_set_fullscreen`, `x11_window_set_pointer_lock`, `x11_window_is_pointer_locked`, `x11_window_set_clipboard`, `x11_window_get_clipboard`, `x11_pump_events`, `x11_window_present`, `x11_window_close`) |
| `hlwin/win32` | Dynamic `user32.dll` / `gdi32.dll` / `kernel32.dll` backend via `std/ffi` (`Win32Window`, `win32_is_available`, `win32_window_open`, `win32_window_open_mode`, `win32_window_set_fullscreen`, `win32_window_set_pointer_lock`, `win32_window_is_pointer_locked`, `win32_window_set_clipboard`, `win32_window_get_clipboard`, `win32_pump_events`, `win32_window_present`, `win32_window_close`) |
| `hlwin/window` | Unified `Window` interface selecting Wayland, X11/XWayland, or Win32 at runtime (`window_open`, `window_open_mode`, `window_set_fullscreen`, `window_is_fullscreen`, `window_set_pointer_lock`, `window_is_pointer_locked`, `window_set_clipboard`, `window_get_clipboard`, `window_pump_events`, `window_present`, `window_pixel_buffer`, `window_input`, `window_set_cursor`, `window_close`) |

### Capabilities and Behavior

- **Wayland (`hlwin/wayland`)**: Speaks the Wayland binary wire protocol directly over AF_UNIX without `libwayland-client`, using platform-aware socket/control-message definitions across Linux, FreeBSD, and macOS. Supports double-buffered `wl_shm`, `xdg-shell`, `wp_cursor_shape_v1`, `wp_fractional_scale_v1`, `wp_linux_drm_syncobj_v1` detection, `zwp_relative_pointer_manager_v1` / `zwp_pointer_constraints_v1` pointer lock, and `wl_data_device_manager` clipboard selection.
- **X11 / XWayland (`hlwin/x11`)**: Loads `libX11.so.6` (including FreeBSD `/usr/local/lib/libX11.so.6` and `libX11.so` fallback paths) dynamically at runtime with pointer grab/warp lock and `CLIPBOARD` selection support.
- **Win32 (`hlwin/win32`)**: Loads `user32.dll`, `gdi32.dll`, and `kernel32.dll` via `std/ffi`. Compiles on Linux and reports unavailable via `win32_is_available` when Win32 DLLs are absent.
- **Input (`WinInput`)**: Tracks mouse button states, pointer coordinates (`mouse_x`, `mouse_y`), per-pump deltas (`mouse_dx`, `mouse_dy`), horizontal/vertical scroll (`scroll_x`, `scroll_y`), pointer focus (`mouse_inside`), modifiers (`shift_down`, `ctrl_down`, `alt_down`, `super_down`), UTF-8 text (`text_utf8`, `text_len`), editing/navigation key edges (`key_enter`, `key_backspace`, `key_delete`, `key_tab`, `key_left`, `key_right`, `key_up`, `key_down`, `key_home`, `key_end`, `key_escape`, `f11_pressed`), and Ctrl shortcuts (`win_input_ctrl_shortcut`).

### Limits

- Presentation uses software pixel buffers (`WinPixelBuffer`) rather than creating an OpenGL or Vulkan window swapchain directly.

---

## `hlgpu`

Standalone pure-H Vulkan 1.1+ compute runtime, SPIR-V 1.3 kernel builder, structural verifier, disassembler, memory sub-allocator, and built-in compute kernel library. Licensed under the BSD 3-Clause License (`0.1.0`, active development).

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hlgpu` | Package root importing `kernel`, `vk_compute`, `device`, and `kernels` |
| `hlgpu/kernel` | SPIR-V 1.3 `KernelBuilder` (`ScalarType`, `KernelVal`, `VecVal`, `BufferHandle`, `VecBufferHandle`, `SharedArrayHandle`, `PushField`, `LocalVar`), structural verifier (`verify_spirv`, `SpirvVerifyResult`), `spirv_to_bytes`, and pure-H disassembler (`disassemble_spirv`, `spv_opcode_name`) |
| `hlgpu/vk_compute` | `@[nogc]` dynamic Vulkan 1.1+ compute loader via `dlopen`/`dlsym` (Linux, FreeBSD, macOS/MoltenVK) and `vulkan-1.dll` (`LoadLibraryA`/`GetProcAddress` on Windows) with persistent host mapping, staging buffers, and slab/free-list `VkDeviceMemory` sub-allocator |
| `hlgpu/device` | High-level compute API (`GpuDevice`, `GpuDeviceInfo`, `GpuMemoryStats`, `GpuBuffer`, `BufferBinding`, `ComputePipeline`, `ComputeEncoder`, `GpuFence`, `SpecConstants`, `PushPacker`, `gpu_create_device`, `gpu_create_device_from_vulkan`, `gpu_enumerate_devices`, `gpu_load_spirv_file`, `gpu_save_spirv_file`, `div_ceil_u32`) |
| `hlgpu/kernels` | Built-in SPIR-V 1.3 compute kernels and `*_builder` factories for vector math, activations, reductions, prefix scan, histogram, transpose, GEMM, quantized GEMV, and Transformer ops |

### Capabilities

- **SPIR-V 1.3 `KernelBuilder`**: Emits `GLCompute` SPIR-V 1.3 modules directly in H with storage buffers (`F32`/`F64`/`I32`/`U32`/`I64`/`U64`/`F16` and `Vec4[F32]`), push constants, specialization constants (`spec_const_*`), workgroup shared memory, structured `if`/`else` and loops, control/memory barriers, buffer atomics (including CAS-loop `atomic_add_f32_buffer`), subgroup/wavefront built-ins and operations, and `GLSL.std.450` math intrinsics.
- **Runtime & Memory Management**: Multi-GPU enumeration (`gpu_enumerate_devices`), persistent host-visible buffer mapping, reusable staging buffers for device-local transfers, 64 MiB slab and coalescing free-list `VkDeviceMemory` sub-allocator (`memory_stats()`), `VkPipelineCache` disk persistence (`save_pipeline_cache`, `load_pipeline_cache`), named in-memory pipeline caching (`get_or_create_pipeline`), hardware `VkQueryPool` timestamps (`write_timestamp`, `timestamp_ns`, `timestamp_ms`), async submission (`begin_compute_async`, `submit_async`, `GpuFence`), indirect dispatch (`dispatch_indirect`), buffer sub-range bindings (`BufferBinding`, `dispatch_ranges`), and external Vulkan context attachment (`gpu_create_device_from_vulkan`, `wrap_external_buffer`) for zero-copy sharing with `hlgraphics`.
- **Built-in Kernels (`hlgpu/kernels`)**: `vec_add_f32`, `saxpy_f32`, `relu_f32`, `gelu_f32`, `silu_f32`, `sigmoid_f32`, `swiglu_f32`, `rope_f32`, `softmax_f32`, `rmsnorm_f32`, `layernorm_f32`, `transpose_f32`, `matmul_f32` (tiled shared memory), `matmul_reg_f32` (2D 4x4 register-tiled), `batched_matmul_f32`, `gemv_f32`, `gemv_q8_0_f32` (36-byte block ABI), `gemv_q4_0_f32` (20-byte block ABI), `dot_f32`, `reduce_sum_f32`, `reduce_max_f32`, `reduce_sum_subgroup_f32`, `prefix_sum_u32`, and `histogram_u32`.

### Example

```hln
import "hlgpu"

def run_vec_add() -> Array[F32]
  dev_opt = gpu_create_device()
  if dev_opt == nil
    return []
  end
  dev = dev_opt
  defer dev.destroy()

  a: Array[F32] = [1.0.to_f32, 2.0.to_f32, 3.0.to_f32, 4.0.to_f32]
  b: Array[F32] = [10.0.to_f32, 20.0.to_f32, 30.0.to_f32, 40.0.to_f32]
  ba = dev.create_buffer_f32(a.as_slice, false)
  bb = dev.create_buffer_f32(b.as_slice, false)
  bo = dev.create_storage_buffer(16, false)
  pipe = dev.create_pipeline_from_builder(kernel_vec_add_f32_builder(64))
  if ba == nil or bb == nil or bo == nil or pipe == nil
    return []
  end
  defer ba.destroy()
  defer bb.destroy()
  defer bo.destroy()
  defer pipe.destroy()

  pk = PushPacker.new()
  _ = pk.push_u32(4)
  bufs: Array[GpuBuffer] = [ba, bb, bo]
  _ = dev.dispatch(pipe, bufs.as_slice, pk.as_slice(), div_ceil_u32(4, 64))
  bo.download_f32(4)
end
```

### Testing and Limits

```sh
make -C hlgpu test
make -C hlgpu bench
```

- Requires a Vulkan 1.1+ compute driver at runtime for live GPU dispatches (`gpu_create_device()` returns `nil` when unavailable); offline SPIR-V building, verification, and disassembly work without a GPU.
- `hlgpu` is under active `0.1.0` development and APIs may change.

---

## `hlgraphics`

Low-level `@[nogc]` 2D canvas, typography, CPU/Vulkan 3D offscreen and swapchain renderers, zero-copy `hlgpu` compute interop, and GPU capability probe.

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hlgraphics` | Package root importing all submodules |
| `hlgraphics/color` | ARGB8888 color math, alpha blending, interpolation, and dark/light themes |
| `hlgraphics/font8x8` | Embedded 8x8 ASCII fallback bitmap font |
| `hlgraphics/font` | Dynamic `libfreetype.so.6` glyph rasterizer (with FreeBSD `/usr/local/lib/` library and font lookup paths), `@[nogc]` UTF-8 codepoint decoding, 1024-entry Unicode glyph cache (2 MB alpha pool), 16 size/weight buckets (`10, 11, 12, 13, 14, 16, 18, 24` px regular and bold), and Roboto + `FT_Get_Char_Index`-based DejaVu fallback |
| `hlgraphics/canvas` | `@[nogc]` 2D ARGB8888 framebuffer renderer (including `*_parallel` variants), SDF shapes, clip stack, gradients, shadows, anti-aliased lines and checkmarks (`canvas_draw_line_aa`, `canvas_draw_checkmark`), FreeType text (`canvas_draw_text_px`), and PPM export |
| `hlgraphics/gpu` | Dynamic `libvulkan.so.1` device probe (`gpu_probe_system`) and WSI quirk classification for AMD, NVIDIA, Intel, Apple, and `llvmpipe` |
| `hlgraphics/render3d` | `@[nogc]` 3D math (`Vec3`, `Mat4`), procedural meshes (`Mesh3D`, `MeshKind`), `ParticleSystem`, and CPU Z-buffer Blinn-Phong renderer (`CpuRenderer3D`) |
| `hlgraphics/vk` | Hardware-accelerated Vulkan 3D offscreen renderer (`VkRenderer3D` with `B8G8R8A8_UNORM` + `D32_SFLOAT` targets, `VERTEX_BUFFER_BIT | STORAGE_BUFFER_BIT` vertex buffer, solid/wireframe/custom SPIR-V pipelines, and canvas readback) |
| `hlgraphics/vk_shaders` | `spirv-val`-verified Blinn-Phong + rim-light SPIR-V 1.0 shaders |
| `hlgraphics/vk_swapchain` | Cross-platform `@[nogc]` Vulkan WSI swapchain presenter (`VkSwapchainRenderer`) and double-buffered `VkStreamBuffer` (`VERTEX_BUFFER_BIT | STORAGE_BUFFER_BIT`) for Wayland, X11/XWayland, and Win32 instanced rendering (`GlowTriInstance`) |
| `hlgraphics/vk_compute_interop` | Zero-copy shared-device `hlgpu` interop (`vk_win_attach_compute`, `vk_win_wrap_stream_buffer`, `vk_win_stream_slot_binding`, `vk3d_attach_compute`, `vk3d_wrap_vertex_buffer`) allowing compute kernels to write directly into renderer vertex/instance buffers without CPU readback |

### Runtime Requirements and Limits

- Software 2D canvas rendering and `CpuRenderer3D` work standalone using the embedded 8x8 bitmap font.
- `hlgraphics/font` dynamically loads `libfreetype.so.6` at runtime; `hlgraphics/gpu`, `hlgraphics/vk`, and `hlgraphics/vk_swapchain` dynamically load `libvulkan.so.1` at runtime.
- `hlgraphics/vk_compute_interop` depends on sibling package `hlgpu`.
- `VkRenderer3D` renders to offscreen Vulkan attachments and reads back into a software canvas; use `VkSwapchainRenderer` (`hlgraphics/vk_swapchain`) for direct WSI swapchain presentation.

---

## `hlgui`

Immediate-mode GUI toolkit built on `hlwin`, `hlgraphics`, and `hlshaders`.

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hlgui` | Package root re-exporting `hlgui/ui` |
| `hlgui/ui` | `LayoutFrame`, `ScrollState`, `TextEditState`, `InputState`, and `Ui` immediate-mode widget renderer |

### Containers, Widgets, and Input

- **Containers and clipping**: `vstack`, `hstack`, `columns`, `panel`, `panel_w`, `scroll_area` (`push_clip`, `pop_clip`, `current_clip`, wheel scrolling, clamping, and scrollbars), and `modal` (dimmed backdrop, centered dialog, close button, and `Escape` dismissal).
- **Controls and overlays**: `header_bar`, `tabs`, `combo_box` (deferred overlay dropdown), `context_menu` / `context_menu_for` (right-click deferred popup), `button`, `compact_button`, `accent_button`, `toggle`, `checkbox`, `slider`, `progress_bar`, `label`, `muted_label`, `heading`, `subheading`, `kv_row`, `badge`, `separator`, `gradient_preview`, `viewport_box`, and `text_input` (UTF-8 cursor movement, `Shift` selection, `Backspace`/`Delete`, `Home`/`End`, and `Ctrl+A`/`Ctrl+C`/`Ctrl+X`/`Ctrl+V`).
- **Input and clipboard**: `InputState.sync_from_win` maps `hlwin` `WinInput` state (mouse buttons, deltas, scroll wheels, modifiers, UTF-8 text, editing keys, and Ctrl shortcuts) into `Ui`. `Ui` supports `Tab` / `Shift+Tab` keyboard focus cycling and clipboard integration via `set_clipboard_hooks`, `set_clipboard`, and `get_clipboard` with an in-memory fallback for headless rendering.

### Demo and Headless Testing

```sh
make -C hlgui test
make -C hlgui demo
./hlgui/build/hlgui-demo
./hlgui/build/hlgui-demo --headless /tmp/hlgui_demo.ppm
```

### Limits

- Requires sibling packages `hlwin`, `hlgraphics`, and `hlshaders`.
- UI widgets rasterize through `hlgraphics`'s software 2D canvas.

---

## `hlshaders`

SPIR-V 1.0 graphics shader packs, pure-H SPIR-V assembler, typed ABI contracts, PBR material presets, ocean mesh generators, `@[nogc]` Verlet cloth simulation, and SPIR-V 1.3 GPU compute simulation kernels. No external C libraries are required.

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hlshaders` | Package root re-exporting all submodules |
| `hlshaders/spv_pack` | `spirv-val`-verified SPIR-V 1.0 shaders in `.rodata` (`*_ptr()`, `*_slice()`, `hlsh_fill_*`) for Cook-Torrance GGX PBR + Studio IBL, 3D SDF raymarched liquid metaballs, fullscreen quad pass, and 4-octave Gerstner ocean waves |
| `hlshaders/spv_builder` | Pure-H SPIR-V 1.0 module assembler (`SpvBuilder`) |
| `hlshaders/custom_shaders` | Pure-H authored SPIR-V 1.0 passes built with `SpvBuilder` (unlit vertex/fragment, shadow depth vertex/fragment, fullscreen procedural sky, ACES filmic tone mapping) |
| `hlshaders/types` | C-ABI vertex and push-constant contracts (`Vertex3D`, `TexStyle`, `PushFrame`, `PushTonemap`) and `@[nogc]` SPIR-V framing checks (`spv_inspect`, `spv_validate_structure`) |
| `hlshaders/materials` | PBR material presets (Titanium, Chrome, Gold, Obsidian, Velvet Crimson, Terracotta) and fluid presets |
| `hlshaders/ocean` | Parameterized (`ocean_build_grid_ex`) and shared-vertex indexed (`ocean_build_indexed_grid`) 3D ocean mesh generators |
| `hlshaders/cloth` | `@[nogc]` 3D Verlet spring-mass cloth simulator with turbulent wind, gravity, pin/unpin controls, sphere/plane collisions, smooth normals, and unindexed/indexed mesh builders |
| `hlshaders/gpu_sim` | SPIR-V 1.3 GPU compute simulation kernels built on `hlgpu` (`kernel_ocean_gerstner_f32_builder` / `kernel_ocean_gerstner_f32` writing `Vertex3D` 9-float stride with analytic normals, and `kernel_cloth_verlet_step_f32_builder` / `kernel_cloth_verlet_step_f32` Verlet cloth particle step with wind, gravity, pinning, and floor collision) |

### Limits

- Graphics shader passes target SPIR-V 1.0 and match the vertex/push-constant layouts used by `hlgraphics/vk`.
- `hlshaders/gpu_sim` targets SPIR-V 1.3 compute and depends on sibling package `hlgpu`.

---

## `hlflock`

100,000-bird neon murmuration demo built in H using sibling packages `hlwin`, `hlgraphics`, and `hlgpu`. Supports both a `@[nogc]` worker-thread spatial-hash CPU boids simulation and a zero-copy Vulkan compute boids simulation (`hlflock/gpu_flock`: `kernel_flock_step_f32`, `GpuFlock`, `gpu_flock_attach`) that writes `GlowTriInstance` directly into `hlgraphics`'s `VkStreamBuffer`, with dynamic RGB spectrum cycling and Vulkan swapchain instanced rendering.

### Controls and CLI Flags

- **Controls**: Move mouse to scatter the flock like a hawk; hold left mouse button to widen scatter radius; hold right mouse button to draw the flock toward the cursor; `F11` toggles fullscreen; `Esc` exits.
- **Flags**: `--gpu` (zero-copy Vulkan compute boids via `hlgpu`), `--cpu` (multi-threaded CPU spatial-hash boids), `--count <n>` (default `100000`), `--width <px>` / `--height <px>` (default `1600x900`), `--fullscreen`, `--vsync` (FIFO vsync instead of Mailbox/Immediate), and `--seconds <sec>` (timed run printing average FPS).

### Building and Running

```sh
make -C hlflock build
./hlflock/build/hlflock --gpu
make -C hlflock test
make -C hlflock install    # installs ~/.local/bin/hlflock
```

### Limits

- Requires sibling packages `hlwin`, `hlgraphics`, and `hlgpu` plus a Vulkan-capable runtime (`libvulkan.so.1`).

---

## `hl_image`

Pure-H RGBA8 image container, transforms, CPU and optional Vulkan compute filters, and codecs for PPM, QOI, PNG, BMP, TGA, and Baseline JPEG.

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hl_image` | Top-level helpers (`new_image`, `filled_image`, `from_rgba`, `get_pixel`, `set_pixel`, transforms, filters, `open_image_gpu`, and `decode_*`/`encode_*` entry points) |
| `hl_image/image` | `Rgba` value struct and `Image` container (`width: U32`, `height: U32`, `pixels: Array[U8]` RGBA8) |
| `hl_image/ppm` | Binary `P6` PPM `decode` and `encode` |
| `hl_image/qoi` | QOI `decode`, `encode`, and `encode_ex` |
| `hl_image/png` | PNG `decode`, `encode`, `encode_with_filter`, and `png_filter_*` constants |
| `hl_image/bmp` | BMP `decode`, `encode`, and `encode_rgb24` |
| `hl_image/tga` | Truevision TGA `decode`, `encode`, `encode_rgb24`, and `encode_tga_bpp` |
| `hl_image/jpeg` | Baseline JPEG `decode`, `encode`, `encode_ex`, and `jpeg_mode_*` constants |
| `hl_image/gpu_ops` | Optional Vulkan compute filters (`ImageGpu`, `open_image_gpu`, `kernel_rgba8_grayscale_builder`, `kernel_rgba8_invert_builder`, `kernel_rgba8_box_blur_pass_builder`) for bit-exact RGBA8 `grayscale` and `invert` plus 2-pass separable `box_blur` built on `hlgpu` |

### Transforms and Filters

- **Geometry**: `crop`, `flip_h`, `flip_v`, `rotate_90_cw`, `rotate_180`, `rotate_270_cw`.
- **Resampling**: `resize_nearest`, `resize_bilinear`, `resize_bicubic` (Catmull-Rom), plus `resize_nearest_parallel`, `resize_bilinear_parallel`, and `resize_bicubic_parallel`.
- **Color and alpha**: `grayscale`, `grayscale_parallel`, `invert`, `invert_parallel`, `adjust_brightness`, `blend_over`, `premultiply_alpha`, `unpremultiply_alpha`.
- **Filtering**: `box_blur`, `box_blur_parallel`, `convolve_3x3`, `gaussian_blur_3x3`, `sharpen_3x3`.
- **GPU compute filters (`ImageGpu`)**: `open_image_gpu()` returns `ImageGpu?` (or `nil` when no Vulkan 1.1+ compute driver is present) with `grayscale`, `invert`, and separable 2-pass `box_blur`.

### Codec Support and Limits

- Image dimensions are capped at `268,435,456` pixels.
- **PPM**: Binary `P6` RGB (8-bit and 16-bit maxval on decode, 8-bit on encode). ASCII `P3` is not supported.
- **QOI**: RGB/RGBA decode and encode (`OP_RGB`, `OP_RGBA`, `OP_INDEX`, `OP_DIFF`, `OP_LUMA`, `OP_RUN`, and 8-byte end-marker validation).
- **PNG**: Built on `std/compress/flate`, `std/hash/crc32`, and `std/hash/adler32`. Decodes color types `0, 2, 3, 4, 6`, bit depths 8 and 16 (downsampled to RGBA8; indexed is 8-bit only), all 5 scanline filters, non-interlaced and Adam7 interlaced images, `tRNS` transparency, and per-chunk CRC-32 validation. Encodes 8-bit RGBA PNGs. 1/2/4-bit PNGs are not supported.
- **BMP**: Uncompressed 24-bit BGR and 32-bit BGRA decode/encode (top-down and bottom-up, including 32-bit `BI_BITFIELDS` decode).
- **TGA**: Uncompressed 24-bit BGR and 32-bit BGRA encode/decode plus RLE (type 10) decode with top-left, bottom-left, and right-to-left origin handling.
- **JPEG**: Baseline DCT (`SOF0`) decode and encode for 1-component grayscale and 3-component YCbCr (4:4:4, 4:2:2, 4:2:0, and general MCU subsampling), 8-bit and 16-bit DQT, DHT, DRI/RST restart intervals, and APP/COM marker skipping. Progressive (`SOF2`) and arithmetic-coded JPEGs are not supported.

---

## `hl_gltf`

Pure-H glTF 2.0 and GLB v2 binary asset loader built on `std/json`, `std/base64`, `hl_linalg`, and `hl_image`.

### Key APIs (`import "hl_gltf" as gltf`)

- **GLB container**: `parse_glb`, `glb_pack`, `GlbContainer`.
- **Loaders**: `parse_gltf`, `load_gltf_json`, `load_gltf_file`, `load_glb`, `load_glb_file` returning `GltfDocument` (`asset`, `buffers`, `bufferViews`, `accessors`, `meshes`, `materials`, `textures`, `samplers`, `images`, `nodes`, `scenes`, `animations`).
- **Buffer resolution**: Supports GLB BIN chunks, embedded `data:*;base64,...` URIs, and external file URIs.
- **Typed accessor readers**: `read_positions`, `read_normals`, `read_uvs`, `read_vec4s`, `read_scalars_f32`, and `read_indices` (`U8`, `U16`, `U32`) with `byteStride` interleaved buffer support, normalized integer conversion, and overflow-safe bounds checks.
- **Images and transforms**: `decode_image` (decodes PNG, JPEG, BMP, or QOI into an `hl_image` `Image`) and `compute_world_transforms` (hierarchical `Mat4` world transforms with cycle protection).

### Example

```hln
import "hl_gltf" as gltf
import "std/result"

def load_example(path: String) -> Result[Void, String]
  doc = gltf.load_glb_file(path)?
  worlds = gltf.compute_world_transforms(doc)
  if doc.meshes.len > 0 and doc.meshes[0].primitives.len > 0
    prim = doc.meshes[0].primitives[0]
    if prim.position >= 0
      _ = gltf.read_positions(doc, prim.position.to_usize)?
    end
    if prim.indices >= 0
      _ = gltf.read_indices(doc, prim.indices.to_usize)?
    end
  end
  _ = worlds
  Result[Void, String].ok(nil)
end
```

### Limits

- Sparse accessors (`accessor.sparse`), Draco mesh compression, KTX2/Basis textures, morph targets, and skinning inverse-bind matrix evaluation are not implemented.
- External URI paths resolve directly against `base_dir` without URL percent-decoding or HTTP fetching.
- Parsed document structures use GC-managed `class` and `Array` types.

---

## `hl_tui`

Terminal UI library with a 2D character cell buffer, minimal ANSI diff renderer, constraint-based layout, core widgets, key sequence parser, POSIX raw-mode terminal control, and a headless `VirtualTerminal`.

### Key APIs (`import "hl_tui" as tui`)

- **Cells, colors, and diff rendering**: `Color`, `ColorKind` (`default`, ANSI 16, 256-color indexed, 24-bit RGB), `Style` (`bold`, `dim`, `italic`, `underline`, `reverse`), `Cell`, `Buffer` (UTF-8 text writing, clipping, rectangle fills, resizing), `render_diff` (emits cursor moves and SGR updates only for changed cells), and `render_full`.
- **Layout**: `Rect` (`inner`, `intersect`), `Constraint` (`constraint_fixed`, `constraint_percent`, `constraint_fill`), `split_h`, and `split_v`.
- **Widgets**: `BorderStyle` (`single`, `double`, `rounded`, `ascii`, `none`), `draw_box`, `draw_paragraph`, `draw_list`, `draw_table`, `draw_progress_bar`, `spinner_frame`, `spinner_frame_ascii`, `TextInputState`, and `draw_text_input`.
- **Input and terminal control**: `KeyCode`, `KeyEvent`, `parse_key_sequence`, `parse_all_keys` (ASCII, UTF-8, arrows, Home/End, PageUp/PageDown, Insert/Delete, Ctrl/Alt/Shift modifiers, F1–F12), `TermSize`, `Terminal` (POSIX `tcgetattr`/`tcsetattr`, `ioctl TIOCGWINSZ`, alternate screen, cursor visibility, with safe non-TTY fallbacks), and `VirtualTerminal` (double-buffered headless terminal for deterministic testing).

### Example

```hln
import "hl_tui" as tui

def render_frame() -> String
  vt = tui.VirtualTerminal.new(40, 10)
  root = tui.rect_new(0, 0, 40, 10)
  rows = root.split_v([tui.constraint_fixed(3), tui.constraint_fill(1)])
  inner = tui.draw_box(vt.buffer(), rows[0], "Status", tui.BorderStyle.rounded)
  _ = vt.buffer().put_str(inner.x, inner.y, "Ready", tui.style_default().with_fg(tui.color_green()))
  vt.flush()
end
```

### Limits

- Raw-mode `Terminal` control uses platform-aware POSIX `termios` and `TIOCGWINSZ` `ioctl` definitions across Linux, FreeBSD, and macOS (falling back safely when stdout/stdin is not a TTY).
