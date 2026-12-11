# hllibs Wiki

`hllibs` is the official library collection for the [H programming language](https://github.com/buntatoes/h-lang), licensed under the Apache License, Version 2.0.

The repository contains 28 packages covering windowing, 2D/3D graphics, immediate-mode GUI, terminal UIs, game engines, networking, web servers, cryptography, compression, data formats, concurrency, CLI parsing, and tensor inference. Each package lives in its own subdirectory with an `h.toml`, `Makefile`, `README.md`, manual page (`man/man3/`), and test suite.

## Documentation Map

| Guide | Topics & Packages |
| :--- | :--- |
| [Getting Started](Getting-Started.md) | Pinning packages with `hlpkg`, `h.toml` setup, import paths, running tests, CLI tools, C ABI targets, and man pages |
| [Desktop and Graphics](Desktop-and-Graphics.md) | `hlwin`, `hlgraphics`, `hlgui`, `hlshaders`, `hl_image`, `hl_gltf`, `hl_tui` |
| [Game and Simulation](Game-and-Simulation.md) | `hl_linalg`, `hl_physics`, `hl_ecs`, `hl_audio`, `hl_gamepad` |
| [Networking and Web](Networking-and-Web.md) | `hlev`, `hl_web`, `hl_ws`, `hl_redis` |
| [Data, Crypto, and Compression](Data-Crypto-and-Compression.md) | `hl_crypto`, `hl_zip`, `hl_zbench`, `hl_sqlite`, `hl_wire`, `hl_yaml`, `hl_xml`, `hl_markdown`, `hl_datetime` |
| [Concurrency, CLI, and AI](Concurrency-CLI-and-AI.md) | `hl_pool`, `hl_cli`, `hltensor` |

## Package Index

### Desktop and Graphics

- `hlwin` — Native `@[nogc]` Wayland wire client, dynamic X11 / XWayland, and dynamic Win32 windowing with pointer lock and clipboard
- `hlgraphics` — `@[nogc]` 2D SDF canvas, FreeType text rasterizer, CPU Z-buffer and Vulkan 3D offscreen renderer, and GPU quirk probe
- `hlgui` — Immediate-mode GUI toolkit built on `hlwin`, `hlgraphics`, and `hlshaders`
- `hlshaders` — `spirv-val`-verified SPIR-V 1.0 shader packs, pure-H SPIR-V assembler, PBR materials, ocean grid generators, and `@[nogc]` Verlet cloth
- `hl_image` — Pure-H RGBA8 image container, transforms, 3x3 filters, and PPM/QOI/PNG/BMP/TGA/JPEG codecs
- `hl_gltf` — Pure-H glTF 2.0 and GLB v2 asset loader with interleaved accessors, PBR materials, animations, and world transforms
- `hl_tui` — Terminal UI cell buffer, minimal ANSI diff renderer, constraint layout, widgets, key parser, and `VirtualTerminal`

### Game and Simulation

- `hl_linalg` — `@[nogc]` 2D/3D/4D vectors, `Mat3`/`Mat4`, quaternions, rays, planes, frustums, AABBs, and `F64` variants
- `hl_physics` — `@[nogc]` 2D/3D collision shapes, `Obb2D`, sweeps, flat BVH, layers/sensors, sleeping, 3D joints, and rigid-body simulation
- `hl_ecs` — Generational entity allocator, sparse-set stores, change-detection ticks, staged `Scheduler`, `Hierarchy`, `CommandBuffer`, and queries
- `hl_audio` — `@[nogc]` sample DSP, WAV/QOA/FLAC codecs, biquad/delay/reverb, 3D spatial audio, ring buffer, mixer, and dynamic OS audio sinks
- `hl_gamepad` — Normalized gamepad input, stick deadzones, Linux `evdev`, Windows XInput probe, and `GamepadManager`

### Networking and Web

- `hlev` — Cross-platform `epoll` / IOCP event loop with H and C11 APIs
- `hl_web` — HTTP/1.1 web framework with `:param`/`*wildcard` router, middleware, query/form/multipart parsers, static files, SSE, and keep-alive server
- `hl_ws` — RFC 6455 WebSocket framing, `permessage-deflate`, streaming fragments, heartbeat tracking, `ws://`/`wss://` client, and TCP server
- `hl_redis` — Pure-H Redis RESP2/RESP3 wire codec and TCP/TLS client with pipelining, transactions, and pub/sub

### Data, Crypto, and Compression

- `hl_crypto` — SHA-384/512, SHA-3, HMAC, HKDF, PBKDF2, Argon2id, BLAKE3, ChaCha20/XChaCha20-Poly1305, AES-128/256-GCM, X25519, and Ed25519
- `hl_zip` — Parallel `HLZ1`, `LZ4`, and `Zstandard` (RFC 8878) lossless compression library and `hlz` CLI
- `hl_zbench` — Compression and tensor benchmark library and `hl-zbench` CLI
- `hl_sqlite` — Dynamic SQLite3 driver (`libsqlite3` / `sqlite3.dll`) via `std/ffi` with WAL, migrations, statement cache, and custom scalar functions
- `hl_wire` — MessagePack, CBOR (RFC 8949), and Protobuf binary wire codecs with dynamic `WireVal` tree
- `hl_yaml` — YAML subset parser, anchors and merges, multi-document streams, writer, and typed accessors
- `hl_xml` — Streaming XML 1.0 tokenizer, DOM tree, entity codec, and serializer
- `hl_markdown` — CommonMark and GFM Markdown parser with safe HTML and plain-text renderers
- `hl_datetime` — Gregorian calendar dates, durations, UTC/offset arithmetic, RFC 3339, and HTTP dates

### Concurrency, CLI, and AI

- `hl_pool` — Thread pool, `WaitGroup`, `Barrier`, `Once`, `RwLock`, `Semaphore`, `Latch`, `Channel[T]`, `Future[T]`, and `TaskScope`
- `hl_cli` — Declarative CLI flags, options, subcommands, `--help` generator, and shell completions
- `hltensor` — Tensor compression, quantized GEMV/GEMM kernels, `.safetensors` I/O, BPE tokenizer, and LLM inference

## Quick Links

- Repository: [github.com/buntatoes/hllibs](https://github.com/buntatoes/hllibs)
- H compiler and toolchain: [github.com/buntatoes/h-lang](https://github.com/buntatoes/h-lang)
- Per-package manuals: `<pkg>/README.md` and `<pkg>/man/man3/<pkg>.3`
