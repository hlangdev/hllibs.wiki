# Concurrency, CLI, Date/Time, and AI

This guide covers the concurrency, command-line parsing, calendar/timestamp, and tensor/LLM packages in `hllibs`.

Each package can be pinned on its own (`hlpkg pin <pkg>`) and imported as `"<pkg>"`, or pinned through the full collection (`hlpkg pin hllibs`) and imported as `"hllibs/<pkg>"`.

## Contents

- [hl_pool](#hl_pool)
- [hl_cli](#hl_cli)
- [hl_datetime](#hl_datetime)
- [hltensor](#hltensor)

---

## `hl_pool`

Thread pool, synchronization primitives, channels, futures, and lexical structured concurrency built on `std/thread`, `std/sync`, and `std/cpu`. Manual page: `man 3 hl_pool`.

### Primitives and API (`import "hl_pool" as pool`)

- **Synchronization:**
  - `WaitGroup`: `add`, `done`, `count_value`, `wait`, `destroy`.
  - `Barrier`: generation-based cyclic barrier returning `true` for one leader thread per phase.
  - `Once`: atomic fast-path (`0/1/2` state) with mutex-serialized single initialization.
  - `RwLock`: writer-fair readers-writer lock (`read_lock`, `try_read_lock`, `read_unlock`, `write_lock`, `try_write_lock`, `write_unlock`, `destroy`).
  - `Semaphore`: counting semaphore (`acquire`, `try_acquire`, `release`, `available`, `close`, `destroy`).
  - `Latch`: one-shot countdown latch (`count_down`, `wait`, `arrive_and_wait`, `remaining`, `try_wait`, `destroy`).
- **Communication and Tasks:**
  - `Channel[T]`: bounded MPMC channel (`send`, `try_send`, `recv`, `try_recv`, `close`, `destroy`).
  - `Future[T]`: async task handle (`await_opt`, `await_or`, `try_get`, `is_done`, `destroy`) returned by `submit_future`.
  - `CancelToken` and `TaskScope`: lexical structured concurrency via `tp.scope do |sc| ... end` and `scope_with(tp) do |sc| ... end`, joining child tasks on scope exit and propagating shared cancellation.
- **Worker Pool:**
  - `ThreadPool`: worker threads auto-sized from `cpu.logical_count()` when `0` is passed, plus `submit`, `parallel_for`, `parallel_map`, `parallel_reduce`, `scope`, `wait_idle`, `worker_count`, and idempotent `shutdown`.

### Limits

- Synchronization primitives (`WaitGroup`, `Barrier`, `RwLock`, `Semaphore`, `Latch`, `Channel[T]`, `Future[T]`) wrap OS mutexes/condvars and require calling `.destroy()` (or `tp.shutdown()` for `ThreadPool`) when finished to release native handles.
- `ThreadPool` runs OS threads (not green/async coroutines); blocking I/O inside a worker occupies that thread until it completes.

### Example

```hln
import "hl_pool" as pool

def example() -> Void
  tp = pool.ThreadPool.new(4)
  defer tp.shutdown()

  tp.parallel_for(1000, 100, fn(s: Usize, e: Usize) -> Void do
    _ = s
    _ = e
  end)

  _ = tp.scope do |sc|
    _ = sc.spawn(fn(tok: CancelToken) -> Void do
      if !tok.is_cancelled()
        sc.cancel()
      end
    end)
  end
end
```

---

## `hl_cli`

Declarative command-line parser for flags, typed options, positionals, nested subcommands, generated `--help`/`--version` output, and shell completion scripts. Manual page: `man 3 hl_cli`.

### Capabilities (`import "hl_cli" as cli`)

- **Builders (`CliApp`, `Subcommand`, `ArgDef`):**
  - Flags: `flag` (boolean) and `count_flag` (repeatable counted flags like `-vvv`).
  - Options: `opt`, `multi_opt` (repeatable), `i64_opt`, `f64_opt`, `choice_opt`, plus `ArgDef` modifiers (`with_choices`, `with_hidden`, `with_alias`, `with_multiple`).
  - Positionals and subcommands: `positional`, `rest_positional`, `add_subcommand`.
- **Parsing syntax:**
  - Flags: `-v`, `-vvv`, `--verbose`, `--flag=true`, `--flag=false`, and bundled short flags (`-vh`).
  - Options: `--port 8080`, `--port=8080`, `-p 8080`, `-p=8080`, `-p8080`.
  - End-of-options `--`, required-argument checks, defaults, environment variable fallbacks, and edit-distance typo suggestions for unknown options and subcommands.
- **Matching and output:**
  - `parse`, `parse_from`, `parse_env`, `format_help`, `format_version`, and `render_completions` (bash, zsh, fish).
  - `CliMatches` accessors: `get_flag`, `get_count`, `get_str`, `get_strs`, `get_str_or`, `get_i64`, `get_i64_or`, `get_f64`, `get_f64_or`, `positionals`, `subcommand`, `sub_matches`, `subcommand_matches`, `is_help`, `is_version`.

### Limits

- `parse` returns `CliMatches` with `is_help()` / `is_version()` flags instead of printing and exiting directly, so the caller decides how to output `m.help_text` / `m.version_text` and exit.

### Example

```hln
import "hl_cli" as cli
import "std/result" as result

def example(argv: Array[String]) -> Void
  app = cli.CliApp.new("srv", "1.0.0", "HTTP server")
  app.flag("verbose", "v", "verbose", "Verbose logging")
  app.i64_opt("port", "p", "port", "Listen port", "8080", "SRV_PORT")
  match app.parse(argv)
  when .ok(m)
    if m.is_help()
      puts(m.help_text)
    elsif m.is_version()
      puts(m.version_text)
    else
      _ = m.get_flag("verbose")
      _ = m.get_i64("port")
    end
  when .err(msg)
    puts(msg)
  end
end
```

---

## `hl_datetime`

Proleptic Gregorian calendar dates, fixed-offset datetimes, durations, RFC 3339, ISO 8601 durations, and RFC 9110 HTTP dates. Manual page: `man 3 hl_datetime`.

### Capabilities (`import "hl_datetime" as dt`)

- **Types:** `Date`, `TimeOfDay`, `DateTime` (with `offset_sec: I32`), `Duration`, `IsoWeek`, and `@[repr(I32)]` `Weekday` (`0` = Sunday .. `6` = Saturday). `Date`, `TimeOfDay`, `DateTime`, and `Duration` support `==`, `<`, `<=`, `>`, `>=`, and `compare`; `Duration` supports arithmetic operators.
- **Validated constructors:** `make_date`, `make_time`, `make_datetime`, `datetime_from_parts`, `duration_ms`, `duration_seconds`, `duration_minutes`, `duration_hours`, `duration_days`.
- **`@[nogc]` calendar and timestamp math:** `is_leap_year`, `days_in_month`, `weekday`, `datetime_weekday`, `day_of_year`, `iso_week`, `from_unix_ms`, `to_unix_ms`, `to_utc`, `with_offset`, `add_seconds`, `add_days`, `add_days_date`, `add_months`, `add_months_date`, `add_years`, `add_duration`, `diff`, `now_utc`.
- **Text codecs:** `parse_date`, `parse_time`, `parse_rfc3339`, `format_rfc3339` (`Z`, `+HH:MM`, `-HH:MM`, optional fractional milliseconds), `parse_http_date` (IMF-fixdate, RFC 850, ANSI C asctime), `format_http_date` (RFC 9110 IMF-fixdate), `parse_iso_duration`, and `format_iso_duration`.

### Limits

- Timezones use fixed numeric offsets (`offset_sec` in `-86399..86399`); IANA named timezones and DST rules are not supported.
- Leap-second `:60` values are rejected.

### Example

```hln
import "hl_datetime" as dt
import "std/result" as result

def example() -> Void
  match dt.parse_rfc3339("2026-03-15T14:30:00+05:30")
  when .ok(t)
    _ = dt.to_utc(t)
    _ = dt.format_http_date(t)
  when .err(msg)
    puts(msg)
  end
end
```

---

## `hltensor`

Tensor compression, block and super-block quantization, CPU SIMD and Vulkan `TensorGpu` GEMV/GEMM kernels, streaming `.safetensors` / `HLTS` I/O, BPE tokenization, and Transformer inference. Manual page: `man 3 hltensor`.

### Modules

| Import path | Key exports |
| :--- | :--- |
| `hltensor` | Unified public API re-exporting plane, quant, gpu (`open_tensor_gpu`), safetensors, tokenizer, weights, model, and sampler functions |
| `hltensor/plane`, `hltensor/tans` | `@[nogc]` `BF16`/`FP16`/`FP32` scalar and buffer conversions, byte-plane splitting (`bf16_split_forward`/`inverse`, `fp16_split_*`, `fp32_split_*`), `PlanePool`, and lossless `HLT1` packing (`bf16_pack_slice`, `fp16_pack_slice`, `fp32_pack_slice`, `hlt1_unpack_slice`) |
| `hltensor/quant`, `hltensor/simd_x86`, `hltensor/simd_arm64` | `Q8_0`, `Q4_0`, `Q8_K`, `Q4_K`, and repacked (`Q8_K_REP`, `Q4_K_REP`) quantize/dequantize kernels, `MetricsAccum`, `compare_f32_tensors`, `QuantPool` (`quantize_dispatch`, `repack_dispatch`, `gemv_dispatch`, `gemm_dispatch`), and runtime x86_64 AVX2/AVX-512 VNNI + ARM64 NEON dispatch (Linux and FreeBSD, with BSD Make and GNU Make support) |
| `hltensor/gpu` | Vulkan 1.1+ compute backend (`TensorGpu`, `GpuWeightBuffer`, `open_tensor_gpu`) built on `hlgpu` with VRAM-resident `FP32`, `Q8_0`, and `Q4_0` GEMV (`upload_weights_*`, `gemv_resident`, `gemv_f32`/`q8_0`/`q4_0` matching `quant.hln` block layouts with zero repacking), register-tiled `matmul_f32`, `batched_matmul_f32`, `rmsnorm`, `softmax`, `swiglu`, and `apply_rope` |
| `hltensor/safetensors`, `hltensor/weights` | Streaming `inspect_safetensors_file`, `resolve_safetensors_shards`, `pack_safetensors_file`, `pack_safetensors_quant_file`, `unpack_safetensors_file`, `eval_safetensors_file`, `load_config_json`, `load_transformer_weights` |
| `hltensor/tokenizer`, `hltensor/model`, `hltensor/sample` | `load_tokenizer_json`, `parse_tokenizer_json_str`, `BpeTokenizer`, `TransformerSession`, `new_transformer_session`, `new_sampler_config`, `format_chat_prompt`, `format_chat_followup`, `generate_from_session`, `run_transformer_eval_suite` |

### Limits

- `TensorGpu` (`hltensor/gpu`) accelerates standalone `FP32`/`Q8_0`/`Q4_0` GEMV, `FP32` GEMM, batched GEMM, RMSNorm, Softmax, SwiGLU, and RoPE on Vulkan 1.1+ GPUs via sibling `hlgpu` (returning `nil` from `open_tensor_gpu()` when no compute device is present); full `TransformerSession` CLI generation still runs on CPU (x86_64 AVX2/AVX-512 VNNI, ARM64 NEON, or scalar fallback).
- The CLI KV-cache defaults to `min(model_max, 4096)` tokens unless overridden with `--ctx <N>`.
- Cross-codec, cold-DRAM CPU, and Vulkan `TensorGpu` matrix benchmarks live in sibling package `hl_zbench` (`hl-zbench --tensor`).

### Library Example

```hln
import "hltensor" as hlt
import "std/result" as result

def inspect_checkpoint(path: String) -> Void
  match hlt.inspect_safetensors_file(path)
  when .ok(summary)
    _ = summary
  when .err(msg)
    puts(msg)
  end
end
```

### CLI Installation and Usage

Build with `make -C hltensor cli` or install via `hlpkg install hltensor --name hltensor`.

```sh
hltensor inspect path/to/model.safetensors
hltensor pack-st path/to/model.safetensors out.hlt --quant q4_k_rep -T 16
hltensor unpack-st out.hlt restored.safetensors -T 16
hltensor eval-st path/to/model.safetensors 32 -T 16
hltensor generate path/to/model_dir -p "Explain tANS." --quant q4_k_rep --stats
hltensor chat path/to/model_dir --quant q4_k_rep --ctx 4096
hltensor bench
hltensor bench-model
```
