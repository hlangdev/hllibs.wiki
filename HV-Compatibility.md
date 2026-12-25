# HV Compatibility

[HV ("H Vigil")](https://github.com/hlangdev/hv-lang) is a separate hosted-userspace dialect that shares H's syntax, `hlc` compiler, and `@[nogc]` drop-downs. The HV compiler (`hvc`) imports `.hln` packages from `hllibs` directly with no separate fork.

```sh
hvc check -I <path/to/hllibs>/<pkg>/src app.hlv
hvc build -I <path/to/hllibs>/<pkg>/src app.hlv
```

Because HV separates code into a Broker and a kernel-sandboxed Target (Linux default-deny `seccomp-bpf` allowlist + Landlock, FreeBSD Capsicum, macOS Seatbelt, Windows Restricted Token + Job Object), package compatibility depends on whether a library uses direct or transitive `extern "C"` declarations and whether it opens OS files, sockets, or devices at runtime.

## Package Breakdown (32 Total)

Across the 32 packages in `hllibs`, 18 have zero `extern "C"` declarations (direct or transitive) and 14 contain direct or transitive `extern "C"` declarations.

### Zero `extern "C"` Packages (18 Total)

#### Compute, Parsing, and Crypto (13 Verified with `hvc check --policy=strict`, plus `hl_pool`)

These packages contain pure-H computation, parsing, or crypto code and do not declare `extern "C"` directly.

- Tested with `hvc check` under strict policy (13 packages): `hl_linalg`, `hl_crypto`, `hl_yaml`, `hl_xml`, `hl_markdown`, `hl_wire`, `hl_image`, `hl_gltf`, `hl_physics`, `hl_ecs`, `hl_audio`, `hl_cli`, `hl_datetime`.
- Also zero-`extern "C"` (not yet run through `hvc check`): `hl_pool`.

Five of these packages have also been verified running live inside a Linux `seccomp-bpf` + Landlock Target:

- `hl_linalg` (`Vec2`)
- `hl_crypto` (`sha512_hash`)
- `hl_yaml` (`yaml.parse`)
- `hl_xml` (`xml.parse`)
- `hl_markdown` (`md.parse` / `md.to_html`)

Note on `hl_audio`: its DSP and codec modules (WAV, QOA, FLAC, HLAV) are pure H, while `sink.hln` loads OS audio backends dynamically via `std/ffi`. The package passes static `extern "C"` checks, but opening audio devices or shared libraries is blocked inside a locked-down Target sandbox.

#### I/O and Protocol Packages (4 Packages)

These packages pass `hvc`'s static `extern "C"` checks:

- `hl_sqlite` (loads `libsqlite3` dynamically via `std/ffi`)
- `hl_web`
- `hl_ws`
- `hl_redis`

The Target sandbox blocks direct file, socket, and dynamic-library syscalls. Inside HV, keep these packages to in-memory parsing and codec helpers, or run the actual I/O inside the HV Broker.

### Packages with `extern "C"` (14 Total)

Under `--policy=strict`, `hvc` rejects transitive unannotated `extern "C"` declarations in imported `.hln` modules. This includes bare unquoted imports such as `import codec` in `hl_zip`.

#### Compute and Compression Libraries (3 Packages)

- `hl_zip`
- `hltensor`
- `hl_zbench`

Use these packages with `--allow-trusted-ffi` when your threat model permits it. `hl_zip` has been verified to be rejected under `--policy=strict` and to run with `--allow-trusted-ffi`.

#### Windowing, GPU, Hardware, and Host-App Libraries (11 Packages)

These packages bind OS windowing systems, GPU drivers, terminal raw mode, hardware input, event loops, or low-level file/process/socket APIs (directly or through sibling dependencies such as `hlgui`, `hlshaders/gpu_sim`, and `hl_prism`):

- `hlwin`
- `hlgpu`
- `hlgraphics`
- `hlgui`
- `hlshaders` (pure-H graphics packs work standalone; `gpu_sim` depends on `hlgpu`)
- `hl_gamepad`
- `hl_tui`
- `hlev`
- `hlflock`
- `hl_nogc_io`
- `hl_prism` (host analyzer/GUI/TUI runs as plain H and can spawn its bundled `src/prism_worker.hlv` inside HV Host-Worker Mode over `HVHM` IPC)

Keep these libraries in plain H host code rather than inside an HV Target sandbox (and offload untrusted parsing or scanning to an HV worker via Host-Worker Mode when needed, as `hl_prism` does).

## Summary Table

| Group | Count | Packages | HV Status |
| :--- | ---: | :--- | :--- |
| Pure-H compute, parsing, and crypto | 13 | `hl_linalg`, `hl_crypto`, `hl_yaml`, `hl_xml`, `hl_markdown`, `hl_wire`, `hl_image`, `hl_gltf`, `hl_physics`, `hl_ecs`, `hl_audio`, `hl_cli`, `hl_datetime` | Verified with `hvc check` strict policy (`hl_linalg`, `hl_crypto`, `hl_yaml`, `hl_xml`, `hl_markdown` verified live in Linux Target) |
| Zero-`extern "C"` concurrency | 1 | `hl_pool` | No `extern "C"` declarations (not yet verified live in HV) |
| Pure-H I/O and protocols | 4 | `hl_sqlite`, `hl_web`, `hl_ws`, `hl_redis` | Pass strict FFI checks; direct file/socket/FFI syscalls blocked in Target (use in-memory helpers or Broker) |
| `extern "C"` compute and compression | 3 | `hl_zip`, `hltensor`, `hl_zbench` | Rejected under `--policy=strict`; require `--allow-trusted-ffi` (`hl_zip` verified) |
| `extern "C"` windowing, GPU, hardware, and host apps | 11 | `hlwin`, `hlgpu`, `hlgraphics`, `hlgui`, `hlshaders`, `hl_gamepad`, `hl_tui`, `hlev`, `hlflock`, `hl_nogc_io`, `hl_prism` | Belong in plain H host code (`hl_prism` includes an optional `prism_worker.hlv` HV worker) |

## Related Links

- [HV repository](https://github.com/hlangdev/hv-lang)
- [HV overview](https://h-lang.dev/hv/)
- [Getting Started](Getting-Started)
