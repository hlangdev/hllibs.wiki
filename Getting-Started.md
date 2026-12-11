# Getting Started

This guide covers installing packages from `hllibs`, importing them in H programs, running test suites, building standalone CLI tools and C libraries, and reading per-package manual pages.

## Prerequisites

- The [H toolchain](https://github.com/buntatoes/h-lang) (`hlc` and `hlpkg`, `v0.4.0+` recommended for the full collection).
- Most packages are pure H with no link-time C dependencies. Certain platform backends dynamically load system shared libraries at runtime via `std/ffi` (for example `libX11.so.6`, `libfreetype.so.6`, `libvulkan.so.1`, `libsqlite3`, or Windows `user32.dll` / `gdi32.dll` / `sqlite3.dll`).

## Adding Packages to an H Project

Initialize a project with `hlpkg seed` (or create an `h.toml`), then choose one of three dependency layouts.

### 1. Pin an individual package

For registered package aliases in `hlpkg`:

```sh
hlpkg pin hl_image
hlpkg sync --locked
```

Packages with underscores in their directory names also accept hyphenated aliases where supported (for example `hl_image` or `hl-image`, `hl_gltf` or `hl-gltf`, `hl_tui` or `hl-tui`). You can also specify a subdirectory explicitly in `h.toml` using `subdir = "<pkg>"`.

Import the package directly in your `.hln` source:

```hln
import "hl_image" as img
```

Or import a specific submodule when a package exposes submodules:

```hln
import "hlwin/window"
import "hlgraphics/canvas"
```

### 2. Pin the whole `hllibs` repository

To make all 28 packages available under a single dependency:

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

If you have cloned `buntatoes/hllibs` alongside your project, you can pin a package directory directly:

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

A few packages depend on sibling packages inside `hllibs` (for example, `hlgui` depends on `hlwin`, `hlgraphics`, and `hlshaders`; `hl_gltf` depends on `hl_linalg` and `hl_image`). When using a local checkout, keep sibling directories in place so relative paths in each package's `h.toml` resolve cleanly.

## Running Tests

From the root of a `hllibs` checkout:

```sh
make test     # run every package's test suite
make test-c   # build libhlev.so / libhlev.a and run C11 smoke tests against hlev/include/hlev.h
make clean    # remove build/ directories across all packages
```

To test a single package:

```sh
make -C hl_image test
make -C hlgui test
```

## CLI Tools and C ABI Targets

Several packages ship standalone executables or C-linkable libraries:

```sh
make -C hl_zip install     # builds and installs hlz and hl-zip(3) into PREFIX (default ~/.local)
make -C hl_zbench install  # builds and installs hl-zbench and hl-zbench(3) into PREFIX
make -C hltensor cli       # builds hltensor/build/hltensor
make -C hlgui demo         # builds hlgui/build/hlgui-demo
make -C hlev shared static # builds hlev/build/libhlev.so and hlev/build/libhlev.a
```

Additional package targets:

- `make -C hlgui demo` produces an interactive GUI/Vulkan demo; run `./hlgui/build/hlgui-demo --headless /tmp/hlgui_demo.ppm` to render a single frame without opening a window.
- `make -C hlev win-dll` cross-compiles `hlev/build/hlev.dll` targeting `x86_64-pc-windows-gnu`.
- Override `PREFIX` on install targets if needed (for example `make -C hl_zip install PREFIX=/usr/local`).

## Manual Pages

Every package ships a section-3 man page under `<pkg>/man/man3/`. You can read any page directly from a checkout without installing it:

```sh
man hlwin/man/man3/hlwin.3
man hl_image/man/man3/hl_image.3
```

After running an install target (such as `make -C hl_zip install`), installed man pages can be opened with `man 3 hl-zip` or `man 3 hl-zbench`.
