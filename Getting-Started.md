# Getting Started

This guide covers installing packages from `hllibs`, importing them in H programs, running test suites, building standalone CLI tools and C libraries, and reading per-package manual pages.

## Prerequisites

- The [H toolchain](https://github.com/hlangdev/h-lang) (`hlc`, `hlpkg`, and `hlcheck`, `v0.5.3+` recommended for the full 32-package collection).
- Most packages are pure H with no link-time C dependencies. Certain platform backends dynamically load system shared libraries at runtime via `std/ffi` (for example `libX11.so.6`, `libfreetype.so.6`, `libvulkan.so.1` / MoltenVK, `libsqlite3`, including FreeBSD `/usr/local/lib/` lookup paths; macOS `AppKit.framework` / `CoreGraphics.framework` / `IOKit.framework`; or Windows `user32.dll` / `gdi32.dll` / `vulkan-1.dll` / `sqlite3.dll`).
- Packages with optional Vulkan compute backends (`hlgpu`, `hltensor/gpu`, `hlgraphics/vk_compute_interop`, `hlshaders/gpu_sim`, `hlflock`, `hl_image/gpu_ops`, `hl_physics/gpu_batch`) require a Vulkan 1.1+ compute driver at runtime for live GPU dispatches; offline tests and CPU paths still run when no Vulkan driver is present.
- Top-level and per-package Makefiles are compatible with both GNU Make and BSD Make.

## Adding Packages to an H Project

Initialize a project with `hlpkg seed` (or create an `h.toml`), then choose one of three dependency layouts.

### 1. Pin an individual package

For registered package aliases in `hlpkg`:

```sh
hlpkg pin hl_image
hlpkg sync --locked
```

Packages with underscores in their directory names also accept hyphenated aliases where supported (for example `hl_image` or `hl-image`, `hl_gltf` or `hl-gltf`, `hl_tui` or `hl-tui`). You can also specify any package subdirectory explicitly in `h.toml` using `subdir = "<pkg>"` (for example `subdir = "hl_prism"`).

Import the package directly in your `.hln` source:

```hln
import "hl_image" as img
```

Or import a specific submodule when a package exposes submodules:

```hln
import "hlwin/window"
import "hlgraphics/canvas"
import "hl_nogc_io/io_nogc" as io_ng
import "hl_nogc_io/parse_nogc" as pn
```

### 2. Pin the whole `hllibs` repository

To make all 32 packages available under a single dependency:

```sh
hlpkg pin hllibs
hlpkg sync --locked
```

Import packages with the `hllibs/` prefix:

```hln
import "hllibs/hl_image" as img
import "hllibs/hlwin/window"
```

### 3. Depend on a local checkout

If you have cloned `hlangdev/hllibs` alongside your project, you can pin a package directory directly:

```sh
hlpkg pin ../hllibs/hl_tui
```

Or declare the relative path in `h.toml`:

```toml
[package]
name = "my_app"
version = "0.1.0"

[build]
entry = "src/main.hln"
opt = 2

[dependencies]
hl_tui = "../hllibs/hl_tui"
```

### Inter-Package Dependencies

A few packages depend on sibling packages inside `hllibs` (for example, `hlgui` depends on `hlwin`, `hlgraphics`, and `hlshaders`; `hl_prism` depends on `hlgui`, `hlgraphics`, `hlwin`, `hl_tui`, and `hl_image`; `hl_gltf` depends on `hl_linalg` and `hl_image`; `hlgpu` is used by `hltensor`, `hlgraphics`, `hlshaders`, `hlflock`, `hl_image`, and `hl_physics`; and `hl_zbench` depends on `hl_zip` and `hltensor`). When using a local checkout, keep sibling directories in place so relative paths in each package's `h.toml` resolve cleanly.

## Running Tests and Generating `hllibs.sig`

From the root of a `hllibs` checkout:

```sh
hlcheck .     # run static hygiene checks across the repository
make test     # run every package's test suite (32 packages)
make test-c   # build libhlev.so / libhlev.a and run C11 smoke tests against hlev/include/hlev.h
make sig      # regenerate hllibs.sig compact API signature index (32 packages, 170 modules, 8,645 symbols)
make clean    # remove build/ directories across all packages
```

To test a single package:

```sh
make -C hl_image test
make -C hlgui test
make -C hl_nogc_io build test   # verifies --no-gc compilation and test suite
```

For OS-specific packages (`hlev`, `hlwin`, `hl_datetime`, `hl_gamepad`, `hl_tui`, `hl_sqlite`, `hl_audio`, `hl_nogc_io`), CI also cross-compiles object files for `x86_64-unknown-freebsd`, `aarch64-apple-darwin`, and `x86_64-pc-windows-msvc` with `hlc -c --target <triple> -I <pkg>/src <pkg>/src/lib.hln`, and runs native `hlc.exe test` checks on Windows. See [CONTRIBUTING.md](https://github.com/hlangdev/hllibs/blob/main/CONTRIBUTING.md) for local verification and contribution guidelines.

## CLI Tools and C ABI Targets

Several packages ship standalone executables or C-linkable libraries:

```sh
make -C hl_zip install     # builds and installs hlz and hl-zip(3) into PREFIX (default ~/.local)
make -C hl_zbench install  # builds and installs hl-zbench and hl-zbench(3) into PREFIX
make -C hltensor cli       # builds hltensor/build/hltensor
make -C hlgui demo         # builds hlgui/build/hlgui-demo
make -C hlgpu bench        # builds and runs hlgpu/build/hlgpu-bench GPU throughput benchmark
make -C hlflock build      # builds hlflock/build/hlflock (install with make -C hlflock install)
make -C hl_prism build     # builds hl_prism/build/prism (optional HV worker: make -C hl_prism worker)
make -C hlev shared static # builds hlev/build/libhlev.so and hlev/build/libhlev.a
```

Additional package targets:

- `make -C hlgui demo` produces an interactive GUI/Vulkan demo; run `./hlgui/build/hlgui-demo --headless /tmp/hlgui_demo.ppm` to render a single frame without opening a window.
- `make -C hlev win-dll` cross-compiles `hlev/build/hlev.dll` targeting `x86_64-pc-windows-gnu`.
- Override `PREFIX` on install targets if needed (for example `make -C hl_zip install PREFIX=/usr/local`).

## Manual Pages

Most packages ship a section-3 man page under `<pkg>/man/man3/`. You can read any page directly from a checkout without installing it:

```sh
man hlwin/man/man3/hlwin.3
man hl_image/man/man3/hl_image.3
```

After running an install target (such as `make -C hl_zip install`), installed man pages can be opened with `man 3 hl-zip` or `man 3 hl-zbench`.

## Using `hllibs` with HV

The [HV ("H Vigil")](https://github.com/hlangdev/hv-lang) compiler (`hvc`) imports `.hln` packages directly via `-I <path/to/hllibs>/<pkg>/src`. See [HV Compatibility](HV-Compatibility) for which packages pass `--policy=strict`, which have been run live inside a Linux Target sandbox, and which require `--allow-trusted-ffi` or plain H host code.
