# Networking and Web

This guide covers the event loop, WebSocket, HTTP web framework, Redis client, SQLite3 driver, and zero-GC I/O/parser packages in [`hlangdev/hllibs`](https://github.com/hlangdev/hllibs).

| Package | Purpose | Transport / Runtime Notes |
| :--- | :--- | :--- |
| [`hlev`](https://github.com/hlangdev/hllibs/tree/main/hlev) | Cross-platform `epoll` / `kqueue` / IOCP event loop with H and C11 ABIs | `@[nogc]` core; standalone `libhlev.so`, `libhlev.a`, `hlev.dll`; IPv4 sockets |
| [`hl_ws`](https://github.com/hlangdev/hllibs/tree/main/hl_ws) | RFC 6455 / RFC 7692 WebSocket framing, `ws://`/`wss://` client, and server | Client supports TLS (`std/tls`); server is plain TCP only |
| [`hl_web`](https://github.com/hlangdev/hllibs/tree/main/hl_web) | HTTP/1.1 router, middleware, cookies, static `ETag`/`Range`, SSE, worker-pool server | HTTP/1.1 plain TCP only (no server-side TLS); bounded worker pool |
| [`hl_redis`](https://github.com/hlangdev/hllibs/tree/main/hl_redis) | Redis RESP2/RESP3 codec, `redis://`/`rediss://` client, pipelining, pub/sub, `RedisPool` | Client supports TCP and client-side TLS 1.2/1.3 (`std/tls`) |
| [`hl_sqlite`](https://github.com/hlangdev/hllibs/tree/main/hl_sqlite) | Dynamic SQLite3 driver via `std/ffi` with WAL `SqlitePool`, BLOB I/O, migrations, UDFs | Loads `libsqlite3` / `sqlite3.dll` at runtime; no `-lsqlite3` link flag |
| [`hl_nogc_io`](https://github.com/hlangdev/hllibs/tree/main/hl_nogc_io) | `@[nogc]` and `--no-gc` file I/O, IPv4 TCP/UDP sockets, and zero-copy/arena parsers | Compiles with `--no-gc`; IPv4-only sockets; freestanding byte/protocol parsers |

Each package can be pinned individually (`hlpkg pin hl_web`, then `import "hl_web" as web`) or imported through a monorepo pin (`hlpkg pin hllibs`, then `import "hllibs/hl_web" as web`).

---

## `hlev`

`hlev` is a cross-platform asynchronous I/O event loop written in H with both an idiomatic H API (`import "hlev"`) and a freestanding C11/C++ ABI (`hlev/include/hlev.h`).

### Backends and Handles

- **Linux:** `epoll` reactor, `eventfd` cross-thread wakeups, and `clock_gettime(CLOCK_MONOTONIC)` timers.
- **FreeBSD & macOS:** `kqueue` reactor (`src/backend_bsd.hln`), self-pipe cross-thread wakeups, and monotonic timers.
- **Windows:** I/O Completion Port (`CreateIoCompletionPort` / `PostQueuedCompletionStatus` / `GetQueuedCompletionStatus`) wakeups, `WSAPoll` socket readiness, and `QueryPerformanceCounter` timers.
- **H API** (`EventLoop`): `open_loop()`, `run_default()`, `run_once()`, `run_nowait()`, `stop()`, `now_ms()`, `update_time()`, `is_alive()`, `close()`.
  - Handles: `Timer` (`start`, `stop`, `again`, `ref`, `unref`), `AsyncHandle` (`loop.async_wake(...)`), `PollHandle` (`loop.poll(fd)`), and `HookHandle` (`loop.idle()`, `loop.prepare()`, `loop.check()`).
  - Non-blocking IPv4 sockets: `tcp_listen`, `tcp_connect`, `udp_bind` (`TcpListener`, `TcpStream`, `UdpSocket`).

### H Example

```h
import "hlev" as ev

def run_timer() -> Void
  lp = ev.open_loop()
  if lp == nil
    return
  end
  defer lp.close()

  t = lp.timer()
  if t != nil
    _ = t.start(50, 0, fn() -> Void do
      lp.stop()
    end)
  end
  _ = lp.run_default()
end
```

### C11 ABI (`include/hlev.h`)

`hlev`'s core (`src/core.hln` and `src/capi.hln`) compiles without the H garbage collector into shared or static native libraries:

```sh
make -C hlev shared    # builds hlev/build/libhlev.so
make -C hlev static    # builds hlev/build/libhlev.a
make -C hlev test-c    # builds and runs tests/capi_smoke.c
make -C hlev win-dll   # cross-compiles hlev/build/hlev.dll (requires mingw-w64)
```

Exported C11 entry points in `hlev/include/hlev.h` cover:
- **Loop:** `hlev_loop_new`, `hlev_loop_close`, `hlev_loop_free`, `hlev_loop_run` (`HLEV_RUN_DEFAULT`, `HLEV_RUN_ONCE`, `HLEV_RUN_NOWAIT`), `hlev_loop_stop`, `hlev_loop_now`, `hlev_loop_update_time`, `hlev_loop_alive`.
- **Handles:** `hlev_timer_*`, `hlev_async_*`, `hlev_poll_*` (`HLEV_READABLE`, `HLEV_WRITABLE`, `HLEV_ERR`, `HLEV_HUP`), `hlev_idle_new`/`hlev_prepare_new`/`hlev_check_new`/`hlev_hook_*`, and common helpers `hlev_ref`, `hlev_unref`, `hlev_is_active`, `hlev_is_closing`, `hlev_set_data`, `hlev_get_data`.
- **Sockets & Clock:** `hlev_now_ms`, `hlev_sleep_ms`, `hlev_tcp_listen`, `hlev_tcp_accept`, `hlev_tcp_connect`, `hlev_tcp_connect_status`, `hlev_sock_read`, `hlev_sock_write`, `hlev_udp_bind`, `hlev_udp_send`, `hlev_udp_recv`.

```c
#include "hlev.h"

static void on_tick(void *handle, void *user_data) {
  HlevLoop *loop = (HlevLoop *)user_data;
  hlev_timer_close((HlevTimer *)handle, NULL);
  hlev_loop_stop(loop);
}

int main(void) {
  HlevLoop *loop = hlev_loop_new();
  HlevTimer *timer = hlev_timer_new(loop);
  hlev_timer_start(timer, on_tick, loop, 50, 0);
  hlev_loop_run(loop, HLEV_RUN_DEFAULT);
  hlev_timer_free(timer);
  hlev_loop_close(loop);
  hlev_loop_free(loop);
  return 0;
}
```

### Limits and Behavior

- The built-in socket helpers (`TcpListener`, `TcpStream`, `UdpSocket`, and `hlev_tcp_*` / `hlev_udp_*`) are IPv4-only.
- On Windows, `HLEV_STATIC` disables `__declspec(dllimport)` when linking `hlev` statically.

---

## `hl_ws`

`hl_ws` implements RFC 6455 WebSocket framing, RFC 7692 `permessage-deflate` compression (`std/compress/flate`), HTTP/1.1 Upgrade handshakes, streaming fragments, heartbeat tracking, a `ws://`/`wss://` client, and a TCP server.

### Key APIs

- **Framing** (`@[nogc]`): `WsOpcode` (`cont`, `text`, `bin`, `close`, `ping`, `pong`), `WsFrameHeader`, `pack_frame_header`, `pack_frame_header_rsv`, `unpack_frame_header`, `unpack_frame_header_ext`, `apply_mask`, `header_size_for`, `is_valid_utf8`, `is_valid_close_code`, plus `encode_frame` / `decode_frame`.
- **Handshake & Deflate:** `parse_ws_url`, `compute_accept_key`, `generate_ws_key`, `strip_crlf_or_nul`, `format_upgrade_request`, `parse_upgrade_request`, `format_upgrade_response`, `format_upgrade_response_checked`, `parse_upgrade_response`, `negotiate_protocol`, `offer_has_permessage_deflate`, `negotiate_deflate_extension`, `deflate_compress_message`, `deflate_decompress_message`.
- **Connections** (`WsConn`):
  - Client: `connect_url`, `connect_with`, `connect_deflate`, `handshake`, `handshake_with`, `handshake_tls`.
  - Server: `accept_conn`, `accept_conn_deflate`, `accept_conn_with_request`, `accept_conn_with_protocols`.
  - Messaging & Heartbeat: `send_text`, `send_binary`, `send_fragment_start`/`cont`/`end`, `recv_frame`, `recv_stream_frame`, `recv_message`, `recv_message_limited`, `set_max_message_size`, `send_ping`, `send_ping_with_id`, `ping_roundtrip`, `set_heartbeat` (`HeartbeatConfig`, `default_heartbeat_config`), `check_alive`, `needs_ping`, `close_handshake`, `close`.

### Example

```h
import "hl_ws" as ws

def ws_echo_client(url: String) -> Result[String, String]
  conn = ws.connect_url(url, 5000)?
  defer conn.close()

  _ = conn.send_text("hello")?
  frame = conn.recv_message()?
  _ = conn.close_handshake(1000, "done")
  Result[String, String].ok(frame.as_text())
end
```

### Limits and Behavior

- **Server-side TLS is not included:** `accept_conn*` wraps plain `std/net` `TcpStream` because H's `std/tls` is client-only. Terminate TLS at a reverse proxy if you need `wss://` on a server.
- Default `max_frame_size` and `max_message_size` are 16 MiB, HTTP upgrade headers are capped at 64 KiB, and control frame payloads are capped at 125 bytes per RFC 6455.

---

## `hl_web`

`hl_web` is an HTTP/1.1 web framework and concurrent server library with pattern routing, composable middleware, cookie and content-negotiation helpers, form and multipart parsing, static file serving with `ETag` and `Range` support, Server-Sent Events (SSE), and a bounded worker-pool TCP server built on `std/net`, `std/http`, `std/thread`, and `std/sync`.

### Key APIs

- **Router & App** (`App`, `RouteGroup`): `get`, `post`, `put`, `patch`, `delete`, `head`, `options`, `route`, `group`, `use`, `on_not_found`, `on_method_not_allowed`, `on_error`, `handle_error`, `mount_static`, `mount_static_with_config`, `handle_request` (in-memory dispatch for tests), `serve_conn`, `serve_conn_with_config`, `serve_once`, `serve_listener`, `serve_listener_threaded`, `serve`, `serve_threaded`. Supports `:param` segments, `*wildcard` suffixes, and automatic 404 Not Found vs. 405 Method Not Allowed (with `Allow` header).
- **Requests, Responses & Context:** `Context` (`method`, `path`, `body`, `header`, `param`, `query`, `cookie`, `cookies`, `json_body`, `set_local`, `get_local`, `set_error`, `error`), `WebRequest` (`header`, `set_header`, `param`, `query`, `cookie`, `cookies`, `form_params`, `multipart_parts`), `WebResponse` (`set_header`, `add_header`, `header`, `headers_all`, `set_cookie`, `set_cookie_obj`), and constructors `response`, `text`, `html`, `json`, `bytes`, `redirect`, `status_only`.
- **Cookies, Content Negotiation & Parsers:** `SameSite`, `CookiePair`, `Cookie`, `default_cookie`, `format_set_cookie`, `parse_cookies`, `accepts`, `percent_decode`, `parse_query`, `parse_form_urlencoded`, `extract_multipart_boundary`, and `parse_multipart` (`MultipartPart`).
- **Middleware** (`hl_web/middleware`, re-exported): `Handler`, `Next`, `Middleware`, `ErrorHandler`, `cors_middleware` (`CorsConfig`, `default_cors_config`), `logger_middleware`, `security_headers_middleware`, `gzip_middleware` (`GzipConfig`, `default_gzip_config`), `basic_auth_middleware`, `bearer_auth_middleware`, `body_limit_middleware`, and thread-safe token-bucket `rate_limit_middleware` / `rate_limit_middleware_with_limiter` (`RateLimitConfig`, `default_rate_limit_config`, `RateLimiter`).
- **Static Files & SSE:** `StaticConfig`, `default_static_config`, `static_dir`, `static_dir_with_config` (directory `index_file`, `Cache-Control`, weak `ETag` / `304 Not Modified`, HTTP `Range` / `206` / `416`, and path-traversal / symlink containment checks), `mime_type_for_path`, `sanitize_static_rel_path`, `SseEvent`, `format_sse_event`, `sse_response`.
- **Concurrent HTTP/1.1 Server** (`hl_web/server`, re-exported): `ServerConfig` (`max_workers` default `8`, `read_timeout_ms`, `write_timeout_ms`, `keep_alive_max`, `max_header_bytes` default 64 KiB, `max_body_bytes` default 16 MiB), `default_server_config`, `ServerHandle` (`shutdown`, `is_running`, `active_connections`, `requests_served`), `read_request_with_config` (chunked transfer decoding with header/trailer smuggling rejection), `serve_listener_threaded`, and `serve_threaded`.

### Example

```h
import "hl_web" as web

def start_server() -> Result[Bool, String]
  app = web.App.new()
  app.use(web.security_headers_middleware())
  app.use(web.gzip_middleware(web.default_gzip_config()))
  app.get("/users/:id", fn(ctx: web.Context) -> web.WebResponse do
    id = ctx.param("id") ?? "unknown"
    web.json("{\"id\":\"#{id}\"}")
  end)
  app.serve_threaded("127.0.0.1", 8080, web.default_server_config())
end
```

### Limits and Behavior

- `hl_web` serves HTTP/1.1 over plain TCP only; HTTP/2 and server-side TLS are not included (matching `std/http` and client-only `std/tls`). Terminate TLS at a reverse proxy if HTTPS is needed.
- `serve_listener` handles connections sequentially; use `serve_listener_threaded` or `serve_threaded` with `ServerConfig` for concurrent worker-pool serving and clean shutdown via `ServerHandle.shutdown()`.

---

## `hl_redis`

`hl_redis` implements a pure-H Redis RESP2 and RESP3 wire codec, URL parsing, a buffered TCP/TLS client covering core Redis data structures, single-write pipelining, transactions, structured pub/sub, and a thread-safe connection pool.

### Key APIs

- **RESP2/RESP3 Codec** (`hl_redis/resp`, re-exported): `RespValue` (`simple_str`, `simple_err`, `integer`, `bulk_str`, `null_val`, `array`, `boolean`, `double_val`, `big_num`, `verbatim_str`, `map_val`, `set_val`, `push_val`), `RespPair`, `RespDecodeResult` (`complete(RespValue, Usize)` / `incomplete`), `encode_command`, `encode_command_bytes`, `encode_value`, `decode_value`, and inspection/numeric helpers (`as_string`, `as_bytes`, `as_i64`, `as_f64`, `as_bool`, `format_double`, `parse_double`, `is_null`, `is_err`, `err_message`, `bytes_to_string`, `string_to_bytes`).
- **URLs & Connections** (`hl_redis/client`, re-exported): `RedisUrl`, `parse_redis_url` (`redis://` and `rediss://` with percent-decoded credentials and bracketed IPv6 hosts), `connect`, `connect_timeout`, `connect_tls`, `connect_tls_timeout`, `connect_tls_insecure`, `connect_url`, `connect_url_insecure`, `from_tcp`, `from_tls`.
- **Client** (`RedisClient`):
  - Session & generic: `is_open`, `has_buffered_unread`, `set_max_read_buf`, `set_timeout_ms`, `close`, `command`, `command_bytes`, `read_value`, `write_all`, `ping`, `auth`, `auth_user`, `hello`, `select_db`.
  - Strings & keys: `SetOpts`, `set_opts_default`, `RedisKv`, `get`, `get_bytes`, `set`, `set_ex`, `set_opts`, `set_opts_get`, `set_nx`, `mget`, `mset`, `del`, `unlink`, `exists`, `expire`, `pexpire`, `ttl`, `pttl`, `persist`, `rename_key`, `key_type`, `dbsize`, `incr`, `decr`, `incrby`, `decrby`.
  - Hashes & lists: `hset`, `hget`, `hdel`, `hgetall`, `hmget`, `hincrby`, `hlen`, `hexists`, `hkeys`, `lpush`, `rpush`, `lpop`, `rpop`, `llen`, `lrange`, `blpop`, `brpop`.
  - Sets, sorted sets & streams: `sadd`, `srem`, `smembers`, `sismember`, `scard`, `sinter`, `sunion`, `sdiff`; `ZScoreEntry`, `zadd`, `zadd_many`, `zrem`, `zscore`, `zcard`, `zrank`, `zrange`, `zrange_with_scores`, `zrangebyscore`, `zincrby`; `StreamEntry`, `StreamReadBatch`, `xadd`, `xlen`, `xrange`, `xread`, `xgroup_create`, `xack`.
  - Cursor scans & Lua scripting: `ScanPage`, `scan`, `hscan`, `sscan`, `zscan`, `eval_script`, `evalsha`, `script_load`.
  - Pub/Sub & transactions: `PubSubEventKind`, `PubSubEvent`, `parse_pubsub_event`, `publish`, `subscribe`, `unsubscribe`, `psubscribe`, `punsubscribe`, `read_message`, `read_pubsub_event`, `multi`, `exec_tx`, `discard`.
- **Pipelining** (`RedisPipeline`): `queue`, `queue_bytes`, `get`, `set`, `set_ex`, `del`, `incr`, `decr`, `hset`, `hget`, `sadd`, `zadd`, `mget`, `lpush`, `rpush`, `len`, `clear`, `exec(client)`.
- **Connection Pool** (`hl_redis/pool`, re-exported): `RedisPoolConfig`, `pool_config_default`, `pool_config_from_url`, `RedisPool` (`acquire`, `release`, `discard`, `idle_count`, `open_count`, `close_all`, `is_closed`), and scoped checkout `with_client[T](pool, work)`.

### Example

```h
import "hl_redis" as redis

def cache_roundtrip() -> Result[String?, String]
  client = redis.connect_url("redis://127.0.0.1:6379/0")?
  defer client.close()

  pipe = redis.RedisPipeline.new()
  pipe.set_ex("session:1", "active", 60)
  pipe.incr("visits")
  _ = pipe.exec(client)?

  client.get("session:1")
end
```

### Limits and Behavior

- The incremental decoder enforces CRLF line endings, bulk/collection length caps, and a maximum container recursion depth of `64` (`max_depth = 64`), returning `RespDecodeResult.incomplete` for partial frames and `Result.err(...)` for malformed input.
- TLS connections use `std/tls` (client TLS 1.2/1.3 only). `RedisPool.acquire` health-checks pooled connections (`PING == "PONG"`) and evicts dead or transaction-poisoned connections.

---

## `hl_sqlite`

`hl_sqlite` is a dynamic SQLite3 driver that loads the system SQLite shared library at runtime via `std/ffi` (`libsqlite3.so.0` / `libsqlite3.so` on Linux, `/usr/local/lib/libsqlite3.so` on FreeBSD, `libsqlite3.dylib` on macOS, `sqlite3.dll` / `winsqlite3.dll` on Windows) without requiring `-lsqlite3` at link time.

### Key APIs

- **Opening, Transactions & Mapping:** `open(path)`, `open_flags(path, flags)`, `open_memory()`, `open_readonly(path)`, `with_transaction[T](db, work)`, `query_map[T](db, sql, params, mapper)`.
- `SqliteDb`:
  - Execution & queries: `exec`, `exec_params`, `batch_insert`, `prepare`, `query_i64`, `query_str`, `query_one_row`, `query_rows`, `table_exists`, `explain_query_plan` (`QueryPlanRow`).
  - Transactions & savepoints: `begin`, `commit`, `rollback`, `transaction`, `savepoint`, `release_savepoint`, `rollback_to`.
  - Incremental BLOB I/O: `open_blob(db_name, table, column, rowid, read_write = false)` returning `SqliteBlob` (`bytes`, `read_at`, `read_into`, `write_at`, `reopen`, `is_open`, `close`).
  - Migrations & caching: `user_version`, `set_user_version`, `migrate(migrations: Array[Migration])`, `stmt_cache(capacity)` (`StmtCache`: `prepare_cached`, `len`, `capacity`, `contains`, `evict`, `clear`, `is_closed`, `close`).
  - Configuration, pragmas & maintenance: `pragma_i64`, `pragma_str`, `fts5_available`, `integrity_check`, `vacuum`, `enable_wal`, `journal_mode`, `enable_foreign_keys`, `busy_timeout`, `autocommit`, `is_readonly`, `backup_to`, `last_insert_rowid`, `changes`, `errcode`, `extended_errcode`, `errmsg`, `is_open`, `close`.
  - Custom SQL functions: `register_scalar_fn`, `register_scalar_fn_raw`, `register_aggregate_fn`, `unregister_fn`, and `@[nogc]` `aggregate_context(ctx, n_bytes)` (with `SqlContext`, `SqlArgs`, `SqlValue`).
- `SqliteStmt`: positional and `*_named` bindings (`bind_i64`, `bind_f64`, `bind_bool`, `bind_text`, `bind_blob`, `bind_null`), `param_count`, `param_index`, `clear_bindings`, `step`, `reset`, column accessors (`col_count`, `col_type`, `col_decltype`, `col_name`, `col_i64`, `col_f64`, `col_bool`, `col_text`, `col_blob`, `col_blob_opt`, `col_*_opt`, `col_is_null`), `is_valid`, and `finalize`.
- `SqlitePool`: thread-safe WAL connection pool (`SqlitePoolConfig`, `pool_config_default(path)`, `open_pool(cfg)`) with bounded concurrent read-only handles (`acquire_reader`, `release_reader`, `idle_readers`, `open_readers`, `max_readers`, `is_closed`, `close`), serialized write access, and helpers `pool_with_read[T]`, `pool_with_write[T]`, and `pool_with_write_tx[T]`.

### Example

```h
import "hl_sqlite" as sqlite

def sqlite_example() -> Result[String?, String]
  db = sqlite.open_memory()?
  defer db.close()

  _ = db.exec("CREATE TABLE items (id INTEGER PRIMARY KEY, name TEXT NOT NULL)")?
  stmt = db.prepare("INSERT INTO items (name) VALUES (?1)")?
  defer stmt.finalize()
  _ = stmt.bind_text(1, "widget")?
  _ = stmt.step()?

  db.query_str("SELECT name FROM items WHERE id = 1")
end
```

### Limits and Behavior

- SQLite bind parameter indices are **1-based**, while result column indices are **0-based**.
- Custom scalar and aggregate callbacks registered with `register_scalar_fn` or `register_aggregate_fn` must be `@[nogc]` and should use `as_text_ptr`, `bytes_len`, `result_text_bytes`, `result_error_cstr`, and `aggregate_context` rather than GC-allocating `String` helpers.
- Requires a compatible system `libsqlite3` / `sqlite3.dll` library at runtime; if none is found, `open*` returns `Result.err(...)`.

---

## `hl_nogc_io`

`hl_nogc_io` provides `@[nogc]` and `--no-gc` file I/O, cross-platform IPv4 TCP/UDP sockets, and zero-copy or arena-backed byte, KV, HTTP, CSV, and JSON parsers.

### Modules

| Import Path | Contents |
| :--- | :--- |
| `hl_nogc_io/io_nogc` | `NogcFile`, `open_read`, `open_write_trunc`, `open_append`, `read_file_arena`, `read_file_heap`, `read_file_into`, `write_file_slice`, `SliceLineReader` (`line_reader`), and IPv4 sockets (`tcp_listen_ipv4` / `NogcTcpListener`, `tcp_connect_ipv4` / `NogcTcpStream`, `udp_bind_ipv4` / `NogcUdpSocket`) across Linux, macOS, FreeBSD, and Windows Winsock2 |
| `hl_nogc_io/parse_nogc` | Freestanding-safe byte-slice helpers (`str_slice`, `slice_eq`, `slice_eq_ignore_ascii_case`, `slice_starts_with`, `slice_ends_with`, `slice_find_byte`, `slice_find_subslice`, `trim_ascii_ws`, `trim_http_ows`), `ByteScanner`, overflow-checked numeric parsers (`parse_u64`, `parse_i64`, `parse_hex_u64`, `parse_f64`), zero-copy parsers (`parse_kv_line`, `parse_http_request_head`, `headers_scanner`, `next_http_header`, `parse_csv_row_into`), and arena-backed `parse_csv_row_arena` and `parse_json_arena` (`ArenaJson`) |
| `hl_nogc_io` | Package root importing both submodules and exporting `str_slice` |

### Key APIs

- **File I/O** (`hl_nogc_io/io_nogc`):
  - `NogcFile`: `is_open`, `read_into`, `read_exact`, `write_all`, `seek_set`, `size_bytes`, `flush`, `close`.
  - Whole-file helpers: `read_file_arena(a, path, max_bytes)`, `read_file_heap(path, max_bytes)`, `read_file_into(path, dst)`, `write_file_slice(path, data)`.
  - Streaming lines: `SliceLineReader` (`line_reader(file, scratch)`, `next_line_in_buf`, `next_line(a)`).
- **IPv4 Sockets** (`hl_nogc_io/io_nogc`):
  - `NogcTcpListener`: `is_open`, `local_port`, `set_timeout_ms`, `accept`, `close`.
  - `NogcTcpStream`: `is_open`, `local_port`, `set_timeout_ms`, `send_all`, `recv_some`, `recv_exact`, `recv_until_arena`, `send_frame_u32be`, `recv_frame_u32be_arena`, `close`.
  - `NogcUdpSocket`: `is_open`, `local_port`, `set_timeout_ms`, `send_to_ipv4`, `recv_into`, `close`.
- **Parsers** (`hl_nogc_io/parse_nogc`):
  - `ByteScanner`: `from_slice`, `eof`, `remaining`, `peek`, `next_byte`, `skip_ascii_ws`, `eat_byte`, `eat_bytes`, `take_while`, `read_ident`, `read_until_byte`, `next_line`, `split_next`.
  - Protocol & table parsing: `KvPair` (`parse_kv_line`, `strip_hash_comment`), `HttpReqHead` (`parse_http_request_head`, `headers_scanner`, `next_http_header`), `parse_csv_row_into`, and `parse_csv_row_arena`.
  - Arena JSON: `parse_json_arena(a, src)` returning `Ptr[ArenaJson]?` (`ArenaJsonKind`, `is_null`, `as_bool`, `as_i64`, `as_f64`, `as_str_slice`, `arr_get`, `obj_get`).

### Example

```h
import "hl_nogc_io/parse_nogc" as pn

@[nogc]
def read_service_port(raw_json: Slice[U8]) -> I64
  port: I64 = 0
  with_arena(8192) do |a|
    root = pn.parse_json_arena(a, raw_json)
    if root != nil
      p_node = pn.obj_get(root, pn.str_slice("port"))
      if p_node != nil
        port = pn.as_i64(p_node) ?? 0
      end
    end
  end
  port
end
```

### Limits and Behavior

- Import `hl_nogc_io/io_nogc` and `hl_nogc_io/parse_nogc` directly; the `hl_nogc_io` package root only re-exports `str_slice`.
- Sockets are IPv4-only (`tcp_listen_ipv4`, `tcp_connect_ipv4`, `udp_bind_ipv4`) with no TLS support.
- `parse_json_arena` enforces a maximum nesting depth of `64`. Arena-backed helpers (`parse_csv_row_arena`, `parse_json_arena`) require a hosted `Arena` (`@[cfg(not(freestanding))]`), while `ByteScanner`, byte/numeric parsers, and zero-copy KV/HTTP/CSV parsers work in `--freestanding` builds.
