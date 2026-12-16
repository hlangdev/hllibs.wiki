# Networking and Web

This guide covers the event loop, WebSocket, HTTP web framework, Redis client, and SQLite3 driver packages in [`buntatoes/hllibs`](https://github.com/buntatoes/hllibs).

| Package | Purpose | Transport / Runtime Notes |
| :--- | :--- | :--- |
| [`hlev`](../hlev) | Cross-platform `epoll` / `kqueue` / IOCP event loop with H and C11 ABIs | `@[nogc]` core; standalone `libhlev.so`, `libhlev.a`, `hlev.dll`; IPv4 sockets |
| [`hl_ws`](../hl_ws) | RFC 6455 / RFC 7692 WebSocket framing, `ws://`/`wss://` client, and server | Client supports TLS (`std/tls`); server is plain TCP only |
| [`hl_web`](../hl_web) | HTTP/1.1 router, middleware, form/multipart parsing, static files, SSE, server | HTTP/1.1 plain TCP only (no server-side TLS) |
| [`hl_redis`](../hl_redis) | Redis RESP2/RESP3 wire codec and TCP/TLS client with pipelining and pub/sub | Client supports TCP and client-side TLS 1.2/1.3 (`std/tls`) |
| [`hl_sqlite`](../hl_sqlite) | Dynamic SQLite3 driver via `std/ffi` with WAL, migrations, cache, and UDFs | Loads `libsqlite3` / `sqlite3.dll` at runtime; no `-lsqlite3` link flag |

Each package can be pinned individually (`hlpkg pin hl_web`, then `import "hl_web" as web`) or imported through a monorepo pin (`hlpkg pin hllibs`, then `import "hllibs/hl_web" as web`).

---

## `hlev`

`hlev` is a cross-platform asynchronous I/O event loop written in H with both an idiomatic H API (`import "hlev"`) and a freestanding C11/C++ ABI (`hlev/include/hlev.h`).

### Backends and Handles

- **Linux:** `epoll` reactor, `eventfd` cross-thread wakeups, and `clock_gettime(CLOCK_MONOTONIC)` timers.
- **FreeBSD & macOS:** `kqueue` reactor (`src/backend_bsd.hln`), self-pipe cross-thread wakeups, and monotonic timers.
- **Windows:** I/O Completion Port (`CreateIoCompletionPort` / `PostQueuedCompletionStatus` / `GetQueuedCompletionStatus`) wakeups, `WSAPoll` socket readiness, and `QueryPerformanceCounter` timers.
- **H API (`EventLoop`):** `open_loop()`, `run_default()`, `run_once()`, `run_nowait()`, `stop()`, `now_ms()`, `update_time()`, `is_alive()`, `close()`.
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

- **Framing (`@[nogc]`):** `WsOpcode` (`cont`, `text`, `bin`, `close`, `ping`, `pong`), `WsFrameHeader`, `pack_frame_header`, `pack_frame_header_rsv`, `unpack_frame_header`, `unpack_frame_header_ext`, `apply_mask`, `header_size_for`, `is_valid_utf8`, `is_valid_close_code`, plus `encode_frame` / `decode_frame`.
- **Handshake & Deflate:** `parse_ws_url`, `compute_accept_key`, `generate_ws_key`, `format_upgrade_request`, `parse_upgrade_request`, `format_upgrade_response`, `parse_upgrade_response`, `negotiate_protocol`, `offer_has_permessage_deflate`, `negotiate_deflate_extension`, `deflate_compress_message`, `deflate_decompress_message`.
- **Connections (`WsConn`):**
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

`hl_web` is an HTTP/1.1 web framework with pattern routing, middleware composition, form and multipart parsing, static file serving, Server-Sent Events (SSE), and a keep-alive TCP server built on `std/net` and `std/http`.

### Key APIs

- **Router & App (`App`, `RouteGroup`):** `get`, `post`, `put`, `patch`, `delete`, `head`, `options`, `route`, `group`, `use`, `mount_static`, `handle_request` (in-memory dispatch for tests), `serve_conn`, `serve_once`, `serve_listener`, `serve`. Supports `:param` segments, `*wildcard` suffixes, and automatic 404 Not Found vs. 405 Method Not Allowed (with `Allow` header).
- **Requests & Responses:** `Context` (`method`, `path`, `body`, `header`, `param`, `query`, `set_local`, `get_local`), `WebRequest`, `WebResponse` (`set_header`, `add_header`, `set_cookie`), and constructors `response`, `text`, `html`, `json`, `bytes`, `redirect`, `status_only`.
- **Parsers:** `percent_decode`, `parse_query`, `parse_form_urlencoded`, `extract_multipart_boundary`, and `parse_multipart` (`MultipartPart`).
- **Middleware:** `Handler`, `Next`, `Middleware`, `cors_middleware` (`CorsConfig`, `default_cors_config`), `logger_middleware`, `security_headers_middleware`.
- **Static Files & SSE:** `static_dir`, `mime_type_for_path`, `sanitize_static_rel_path` (with `index.html` fallback and path-traversal / realpath containment checks), `SseEvent`, `format_sse_event`, `sse_response`.

### Example

```h
import "hl_web" as web

def start_server() -> Result[Bool, String]
  app = web.App.new()
  app.use(web.security_headers_middleware())
  app.get("/users/:id", fn(ctx: web.Context) -> web.WebResponse do
    id = ctx.param("id") ?? "unknown"
    web.json("{\"id\":\"#{id}\"}")
  end)
  app.serve("127.0.0.1", 8080)
end
```

### Limits and Behavior

- `hl_web` serves HTTP/1.1 over plain TCP only; HTTP/2 and server-side TLS are not included (matching `std/http` and client-only `std/tls`).
- `serve_listener` handles connections sequentially in a loop; for concurrent workloads, place it behind a worker pool or reverse proxy.

---

## `hl_redis`

`hl_redis` implements a pure-H Redis RESP2 and RESP3 wire codec and a buffered TCP/TLS client with typed command helpers, single-write pipelining, transactions, and pub/sub.

### Key APIs

- **RESP2/RESP3 Codec:** `RespValue` (`simple_str`, `simple_err`, `integer`, `bulk_str`, `null_val`, `array`, `boolean`, `double_val`, `big_num`, `verbatim_str`, `map_val`, `set_val`, `push_val`), `RespPair`, `RespDecodeResult` (`complete(RespValue, Usize)` / `incomplete`), `encode_command`, `encode_command_bytes`, `encode_value`, `decode_value`, and inspection helpers (`as_string`, `as_bytes`, `as_i64`, `is_null`, `is_err`, `err_message`).
- **Client (`RedisClient`):**
  - Connections: `connect`, `connect_timeout`, `connect_tls`, `connect_tls_timeout`, `connect_tls_insecure`, `from_tcp`, `from_tls`, `set_timeout_ms`, `close`.
  - Session & generic: `command`, `command_bytes`, `read_value`, `ping`, `auth`, `auth_user`, `hello`, `select_db`.
  - Strings, hashes, lists: `get`, `get_bytes`, `set`, `set_ex`, `del`, `exists`, `expire`, `ttl`, `incr`, `decr`, `hset`, `hget`, `hdel`, `lpush`, `rpush`, `lpop`, `rpop`, `lrange`.
  - Pub/Sub & transactions: `publish`, `subscribe`, `read_message`, `multi`, `exec_tx`, `discard`.
- **Pipelining (`RedisPipeline`):** `queue`, `queue_bytes`, `get`, `set`, `set_ex`, `del`, `incr`, `decr`, `len`, `clear`, `exec(client)`.

### Example

```h
import "hl_redis" as redis

def cache_roundtrip() -> Result[String?, String]
  client = redis.connect("127.0.0.1", 6379)?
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
- TLS connections use `std/tls` (client TLS 1.2/1.3 only).

---

## `hl_sqlite`

`hl_sqlite` is a dynamic SQLite3 driver that loads the system SQLite shared library at runtime via `std/ffi` (`libsqlite3.so.0` / `libsqlite3.so` on Linux, `/usr/local/lib/libsqlite3.so` on FreeBSD, `libsqlite3.dylib` on macOS, `sqlite3.dll` / `winsqlite3.dll` on Windows) without requiring `-lsqlite3` at link time.

### Key APIs

- **Opening & Transactions:** `open(path)`, `open_flags(path, flags)`, `open_memory()`, `open_readonly(path)`, `with_transaction[T](db, work)`.
- **`SqliteDb`:**
  - Execution & queries: `exec`, `exec_params`, `prepare`, `query_i64`, `query_str`, `query_rows`, `table_exists`.
  - Transactions & savepoints: `begin`, `commit`, `rollback`, `transaction`, `savepoint`, `release_savepoint`, `rollback_to`.
  - Migrations & caching: `user_version`, `set_user_version`, `migrate(migrations: Array[Migration])`, `stmt_cache(capacity)` (`StmtCache`: `prepare_cached`, `evict`, `clear`, `close`).
  - Configuration & inspection: `enable_wal`, `journal_mode`, `enable_foreign_keys`, `busy_timeout`, `autocommit`, `is_readonly`, `backup_to`, `last_insert_rowid`, `changes`, `errcode`, `extended_errcode`, `errmsg`, `is_open`, `close`.
  - Custom SQL functions: `register_scalar_fn`, `register_scalar_fn_raw`, `unregister_fn` (with `SqlContext`, `SqlArgs`, `SqlValue`).
- **`SqliteStmt`:** positional and `*_named` bindings (`bind_i64`, `bind_f64`, `bind_bool`, `bind_text`, `bind_blob`, `bind_null`), `param_count`, `param_index`, `clear_bindings`, `step`, `reset`, column accessors (`col_count`, `col_type`, `col_name`, `col_i64`, `col_f64`, `col_bool`, `col_text`, `col_blob`, `col_*_opt`, `col_is_null`), and `finalize`.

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
- Custom scalar callbacks registered with `register_scalar_fn` must be `@[nogc]` and should use `as_text_ptr`, `bytes_len`, `result_text_bytes`, and `result_error_cstr` rather than GC-allocating `String` helpers.
- Requires a compatible system `libsqlite3` / `sqlite3.dll` library at runtime; if none is found, `open*` returns `Result.err(...)`.
