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

Thread pool, synchronization primitives, channels, futures, structured concurrency, typed parallel combinators, and delayed task scheduling built on `std/thread`, `std/sync`, and `std/cpu`. Manual page: `man 3 hl_pool`.

### Primitives and API (`import "hl_pool" as pool`)

- **Synchronization:**
  - `WaitGroup`: `add`, `done`, `count_value`, `wait`, `wait_timeout_ms`, `destroy`.
  - `Barrier`: generation-based cyclic barrier returning `true` for one leader thread per phase.
  - `Once`: atomic fast-path (`0/1/2` state) with mutex-serialized single initialization and `@[nogc]` `is_done` / `state_value`.
  - `RwLock`: writer-fair readers-writer lock (`read_lock`, `try_read_lock`, `read_unlock`, `write_lock`, `try_write_lock`, `write_unlock`, `destroy`).
  - `Semaphore`: counting semaphore (`acquire`, `acquire_many`, `try_acquire`, `try_acquire_many`, `try_acquire_timeout_ms`, `try_acquire_many_timeout_ms`, `release`, `release_many`, `available`, `close`, `destroy`).
  - `Latch`: one-shot countdown latch (`count_down`, `count_down_n`, `wait`, `wait_timeout_ms`, `arrive_and_wait`, `remaining`, `try_wait`, `destroy`).
  - `AtomicFlag`: `@[nogc]` lock-free boolean flag (`atomic_flag_new`, `is_set`, `set`, `clear`, `test_and_set`).
- **Communication and Tasks:**
  - `Channel[T]`: bounded MPMC channel (`send`, `try_send`, `try_send_timeout_ms`, `recv`, `try_recv`, `try_recv_timeout_ms`, `close`, `destroy`).
  - `Future[T]`: async task handle (`complete`, `cancel`, `await_opt`, `await_or`, `await_timeout_ms`, `try_get`, `is_done`, `destroy`) returned by `submit_future` and `submit_result`.
  - `CancelToken` and `TaskScope`: lexical structured concurrency via `tp.scope do |sc| ... end` and `scope_with(tp) do |sc| ... end`, joining child tasks on scope exit and propagating shared cancellation, plus monotonic deadline tokens (`cancel_token_with_timeout_ms`, `with_timeout_ms`, `cancel_after_ms`, `remaining_ms`, `@[nogc]` `is_cancelled`).
- **Worker Pool, Combinators, and Scheduler:**
  - `ThreadPool` & `ThreadPoolConfig`: worker threads auto-sized from `cpu.logical_count()` when `0` is passed, optional bounded-queue backpressure (`pool_with_config`, `max_queue`), `submit`, `try_submit`, `try_submit_timeout_ms`, `parallel_for`, `scope`, `wait_idle`, `queued_count`, `worker_count`, and idempotent `shutdown`.
  - Typed parallel combinators: `submit_future`, `submit_result`, `parallel_map`, `parallel_map_array`, `parallel_reduce`, `parallel_reduce_slice`, `parallel_reduce_array`, `parallel_filter`, `parallel_filter_array`, `future_all`, `future_all_timeout_ms`, and `future_any`.
  - `ScheduledExecutor`: min-heap delayed and periodic task scheduler (`schedule_after_ms`, `schedule_periodic_ms`, `cancel_task`, `pending_count`, `shutdown`).

### Limits

- Synchronization primitives (`WaitGroup`, `Barrier`, `RwLock`, `Semaphore`, `Latch`, `Channel[T]`, `Future[T]`) wrap OS mutexes/condvars and require calling `.destroy()` (or `.shutdown()` for `ThreadPool` and `ScheduledExecutor`) when finished to release native handles.
- `ThreadPool` runs OS threads (not green/async coroutines); blocking I/O inside a worker occupies that thread until it completes.

### Example

```hln
import "hl_pool" as pool

def example() -> Void
  tp = pool.pool_with_config(pool.ThreadPoolConfig.new(4, 64))
  defer tp.shutdown()

  fut = pool.submit_result[I64](tp, fn() -> I64 do
    6 * 7
  end)
  defer fut.destroy()
  _ = fut.await_timeout_ms(100)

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

Declarative command-line parser for flags, typed options, validation constraints, positionals, nested subcommands, precedence-aware config/env defaults, generated `--help`/`--version` output, shell completions, man pages, and Markdown help. Manual page: `man 3 hl_cli`.

### Capabilities (`import "hl_cli" as cli`)

- **Builders** (`CliApp`, `Subcommand`, `ArgDef`, `ArgGroup`):
  - Flags: `flag`, `global_flag`, and `count_flag` (repeatable counted flags like `-vvv`).
  - Options: `opt`, `global_opt`, `multi_opt`, `i64_opt`, `f64_opt`, `choice_opt`, and `add_arg` with constructors (`flag_arg`, `count_arg`, `opt_arg`, `multi_opt_arg`, `i64_arg`, `f64_arg`, `choice_arg`, `pos_arg`, `rest_pos_arg`).
  - `ArgDef` modifiers: `with_i64_range`, `with_f64_range`, `with_delimiter`, `with_default_missing`, `with_value_name`, `with_choices`, `with_hidden`, `with_alias`, `with_multiple`, and `with_global`.
  - Positionals, constraints, and subcommands: `positional`, `rest_positional`, `conflicts_with`, `requires_arg`, `add_group` (`ArgGroup` mutually exclusive and/or required groups), and `add_subcommand`.
- **Parsing syntax and precedence:**
  - Flags: `-v`, `-vvv`, `--verbose`, `--flag=true`, `--flag=false`, and bundled short flags (`-vh`).
  - Options: `--port 8080`, `--port=8080`, `-p 8080`, `-p=8080`, `-p8080`, plus delimited values and `--flag` default-when-missing values.
  - End-of-options `--`, required-argument checks, defaults, environment variable fallbacks, `parse_with_defaults(argv, config_defaults)` enforcing **CLI > Environment > Config defaults > Built-in default**, and edit-distance typo suggestions for unknown options and subcommands.
- **Matching and output:**
  - `parse`, `parse_from`, `parse_env`, `parse_with_defaults`, `format_help`, `format_version`, `render_completions` (bash, zsh, fish), `render_manpage` (troff `man(1)`), and `render_markdown_help` (GFM Markdown).
  - `CliMatches` accessors: `get_flag`, `get_count`, `get_str`, `get_strs`, `get_str_or`, `get_i64`, `get_i64_or`, `get_u64`, `get_u64_or`, `get_f64`, `get_f64_or`, `get_bool_or`, `is_present`, `positionals`, `subcommand`, `sub_matches`, `subcommand_matches`, `is_help`, `is_version`.

### Limits

- `parse` returns `CliMatches` with `is_help()` / `is_version()` flags instead of printing and exiting directly, so the caller decides how to output `m.help_text` / `m.version_text` and exit.

### Example

```hln
import "hl_cli" as cli
import "std/map" as map
import "std/result" as result

def example(argv: Array[String]) -> Void
  app = cli.CliApp.new("srv", "1.0.0", "HTTP server")
  app.global_flag("verbose", "v", "verbose", "Verbose logging")
  app.add_arg(cli.i64_arg("port", "p", "port", "Listen port", "8080", "SRV_PORT").with_i64_range(1, 65535))

  cfg = map.Map[String, String].new()
  cfg.set("port", "9000")

  match app.parse_with_defaults(argv, cfg)
  when .ok(m)
    if m.is_help()
      puts(m.help_text)
    elsif m.is_version()
      puts(m.version_text)
    else
      _ = m.get_flag("verbose")
      _ = m.get_u64_or("port", 8080)
    end
  when .err(msg)
    puts(msg)
  end
end
```

---

## `hl_datetime`

Proleptic Gregorian calendar dates, fixed-offset and IANA/TZif datetimes, durations, date/datetime ranges, RFC 3339, RFC 2822, RFC 9110 HTTP dates, ISO 8601 durations, and strftime/strptime patterns. Manual page: `man 3 hl_datetime`.

### Capabilities (`import "hl_datetime" as dt`)

- **Types:** `Date`, `TimeOfDay`, `DateTime` (with `offset_sec: I32`), `Duration`, `IsoWeek`, `DateRange`, `DateTimeRange`, `TimeZone`, `TzInfo`, `PosixTzRule`, and `@[repr(I32)]` `Weekday` (`0` = Sunday .. `6` = Saturday). `Date`, `TimeOfDay`, `DateTime`, and `Duration` support `==`, `<`, `<=`, `>`, `>=`, and `compare`; `Duration` supports arithmetic operators.
- **Validated constructors:** `make_date`, `make_time`, `make_datetime`, `datetime_from_parts`, `from_iso_week`, `duration_ms`, `duration_seconds`, `duration_minutes`, `duration_hours`, `duration_days`.
- **`@[nogc]` calendar and timestamp math**: `is_leap_year`, `days_in_month`, `weekday`, `datetime_weekday`, `day_of_year`, `iso_week`, `nth_weekday_of_month`, `last_weekday_of_month`, `add_business_days`, `business_days_between`, `start_of_week`, `end_of_week`, `start_of_year`, `end_of_year`, `from_unix_ms`, `to_unix_ms`, `from_unix_ns`, `to_unix_ns`, `to_utc`, `with_offset`, `add_seconds`, `add_days`, `add_days_date`, `add_months`, `add_months_date`, `add_years`, `add_duration`, `diff`, `now_utc`.
- **Timezones** (`hl_datetime/tzif`, re-exported): RFC 8536 TZif v1–v4 binary parser (`parse_tzif`), POSIX TZ rule parser and evaluator (`parse_posix_tz`, including negative DST and southern-hemisphere rules), host zoneinfo loader (`load_timezone` checking `/usr/share/zoneinfo/` and `/var/db/timezone/zoneinfo/` with fallback to 52 bundled static IANA zones via `builtin_timezone` / `builtin_timezone_names`), and conversion/query APIs (`offset_at`, `is_dst_at`, `abbr_at`, `to_timezone`, `from_local_in_timezone`).
- **Text codecs** (`hl_datetime/format`, re-exported): `parse_date`, `parse_time`, `parse_rfc3339`, `format_rfc3339` (`Z`, `+HH:MM`, `-HH:MM`, optional fractional milliseconds), `parse_rfc2822`, `format_rfc2822`, `parse_http_date` (IMF-fixdate, RFC 850, ANSI C asctime), `format_http_date` (RFC 9110 IMF-fixdate), `format_pattern`, `parse_pattern`, `parse_iso_duration`, `format_iso_duration`, and `format_human_duration`.

### Limits

- `load_timezone` reads system TZif files when available and falls back offline to the 52 bundled IANA zones; unknown zone names return `Result.err(...)`.
- Leap-second `:60` values are rejected.

### Example

```hln
import "hl_datetime" as dt
import "std/result" as result

def example() -> Void
  match dt.parse_rfc3339("2026-03-15T14:30:00+05:30")
  when .ok(t)
    _ = dt.to_utc(t)
    _ = dt.format_rfc2822(t)
    match dt.load_timezone("America/New_York")
    when .ok(ny)
      _ = dt.to_timezone(t, ny)
    when .err(_)
      _ = 0
    end
  when .err(msg)
    puts(msg)
  end
end
```

---

## `hltensor`

Tensor compression, block and super-block quantization, CPU SIMD and Vulkan `TensorGpu` GEMV/GEMM + single-submit decode graph, mixed-precision VRAM planning, streaming `.safetensors` / `HLTS` I/O, BPE tokenization, and dense, hybrid Mamba-2/MoE (`nemotron_h`), and Qwen3-MoE Transformer inference (`0.3.0+`). Manual page: `man 3 hltensor`.

### Modules

| Import path | Key exports |
| :--- | :--- |
| `hltensor` | Unified public API re-exporting plane, quant, gpu (`open_tensor_gpu`), safetensors, tokenizer, weights, model, and sampler functions |
| `hltensor/plane`, `hltensor/tans` | `@[nogc]` `BF16`/`FP16`/`FP32` scalar and buffer conversions, byte-plane splitting (`bf16_split_forward`/`inverse`, `fp16_split_*`, `fp32_split_*`), `PlanePool`, and lossless `HLT1` packing (`bf16_pack_slice`, `fp16_pack_slice`, `fp32_pack_slice`, `hlt1_unpack_slice`) |
| `hltensor/quant`, `hltensor/simd_x86`, `hltensor/simd_arm64` | `Q8_0`, `Q4_0`, `Q8_K`, `Q4_K`, and repacked (`Q8_K_REP`, `Q4_K_REP`) quantize/dequantize kernels, `MetricsAccum`, `compare_f32_tensors`, `QuantPool` (`quantize_dispatch`, `repack_dispatch`, `gemv_dispatch`, `gemm_dispatch`), and runtime x86_64 AVX2/AVX-512 VNNI + ARM64 NEON dispatch (Linux and FreeBSD, with BSD Make and GNU Make support) |
| `hltensor/gpu`, `hltensor/gpu_graph`, `hltensor/vram_planner` | Vulkan 1.1+ compute backend (`TensorGpu`, `GpuWeightBuffer`, `open_tensor_gpu`) built on `hlgpu` with VRAM-resident `FP32`, `Q8_0`, and `Q4_0` GEMV (`upload_weights_*`, `gemv_resident`, `gemv_f32`/`q8_0`/`q4_0` matching `quant.hln` block layouts with zero repacking), register-tiled `matmul_f32`, `batched_matmul_f32`, `rmsnorm`, `softmax`, `swiglu`, and `apply_rope`; `gpu_graph` single-submit Vulkan decode forward graph (VRAM-resident weights, activations, and per-layer KV caches); `vram_planner` mixed-precision VRAM auto-fill planner and bit-exact BF16 residual codecs over HLG1 |
| `hltensor/safetensors`, `hltensor/weights` | Streaming `inspect_safetensors_file`, `resolve_safetensors_shards`, `pack_safetensors_file`, `pack_safetensors_quant_file`, `unpack_safetensors_file`, `eval_safetensors_file`, `load_config_json` (including nested `text_config` parsing, multimodal `model.language_model.*`/`language_model.model.*` prefix stripping with vision-tower skipping, and optional `self_attn.gate_proj.weight`), `load_transformer_weights` |
| `hltensor/tokenizer`, `hltensor/model`, `hltensor/sample` | `load_tokenizer_json`, `parse_tokenizer_json_str`, `BpeTokenizer`, `TransformerSession`, `new_transformer_session`, `@[nogc]` hybrid-attention and state-space kernels (`rmsnorm_noscale`, `rmsnorm_unit_offset`, `gqa_attention_decode_window`, `sigmoid_gate_inplace`, `apply_logit_softcap_inplace`, `relu2_inplace`, `mamba2_step_nogc`, `moe_route_sigmoid_topk`), `new_sampler_config`, `format_chat_prompt`, `format_chat_followup`, `generate_from_session`, `run_transformer_eval_suite` |
| `hltensor/nemotron`, `hltensor/qwen3_moe` | Standalone `nemotron_h` (`M`/`E`/`*` Mamba-2 + Squared-ReLU MoE + NoPE GQA) loader/forward runtime (`nemotron.hln`) and `qwen3_moe` decoder loader with QK-Norm, NeoX RoPE, softmax top-k routing, pinned non-expert VRAM weights, LRU VRAM expert cache, and parallel CPU `QuantPool` cold-miss streaming (`qwen3_moe.hln`) |

### Limits

- `TensorGpu` (`hltensor/gpu`) and `gpu_graph` accelerate standalone `FP32`/`Q8_0`/`Q4_0` GEMV, `FP32` GEMM, batched GEMM, RMSNorm, Softmax, SwiGLU, RoPE, and single-submit Vulkan decode on Vulkan 1.1+ GPUs via sibling `hlgpu` (returning `nil` from `open_tensor_gpu()` when no compute device is present); CPU paths run via x86_64 AVX2/AVX-512 VNNI, ARM64 NEON, or scalar fallback.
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
