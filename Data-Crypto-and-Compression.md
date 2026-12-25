# Data, Crypto, and Compression

This guide covers the cryptography, lossless compression, benchmarking, binary wire serialization, and text-format packages in `hllibs`.

Each package can be pinned on its own (`hlpkg pin <pkg>`) and imported as `"<pkg>"`, or pinned through the full collection (`hlpkg pin hllibs`) and imported as `"hllibs/<pkg>"`.

## Contents

- [hl_crypto](#hl_crypto)
- [hl_zip](#hl_zip)
- [hl_zbench](#hl_zbench)
- [hl_wire](#hl_wire)
- [hl_yaml](#hl_yaml)
- [hl_xml](#hl_xml)
- [hl_markdown](#hl_markdown)

---

## `hl_crypto`

Pure-H cryptographic primitives covering hashes, MACs, KDFs, AEAD ciphers, classical and post-quantum key exchange/KEMs, classical and post-quantum digital signatures, and OS CSPRNG helpers (`std/rand`). Manual page: `man 3 hl_crypto`.

### Modules

| Import path | Key exports |
| :--- | :--- |
| `hl_crypto` | Top-level re-exports (including HMAC, BLAKE3 hex, Argon2id verify, ML-KEM, X-Wing, and ML-DSA entry points) plus `random_bytes`, `random_key32`, `random_nonce12`, `random_nonce24`, `constant_time_eq` |
| `hl_crypto/sha512` | FIPS 180-4 SHA-384 and SHA-512 (`hash`, `hash_bytes`, `hash_str`, `sha384_hash`, `sha384_hash_bytes`, `@[nogc]` streaming `Sha512State`) |
| `hl_crypto/sha3` | FIPS 202 `sha3_256*`, `sha3_512*`, `shake128`, `shake256`, `keccak_f1600`, and streaming `KeccakState` |
| `hl_crypto/hmac` | RFC 2104 / RFC 4231 `hmac_sha256`, `hmac_sha512`, `hmac_sha256_hex`, `hmac_sha512_hex`, `@[nogc]` `HmacSha256State`, `@[nogc]` streaming `HmacSha512State` (`hmac_sha512_init`), `constant_time_eq` |
| `hl_crypto/hkdf` | RFC 5869 `hkdf_sha256_extract`, `hkdf_sha256_expand`, `hkdf_sha256` |
| `hl_crypto/kdf` | RFC 5869 `@[nogc]` `hkdf_sha512_extract` / `hkdf_sha512*` and RFC 8018 `pbkdf2_hmac_sha256`, `pbkdf2_hmac_sha512` |
| `hl_crypto/argon2` | RFC 9106 Argon2id (`argon2id_hash`, `argon2id_hash_with_ad`) with internal RFC 7693 BLAKE2b |
| `hl_crypto/blake3` | BLAKE3 256-bit `hash`, `hash_hex`, `keyed_hash`, `keyed_hash32`, `derive_key`, `@[nogc]` streaming `Blake3Hasher` |
| `hl_crypto/chacha20_poly1305` | RFC 8439 ChaCha20, Poly1305 (`Poly1305State`), combined/detached AEAD `seal`/`open`, and HChaCha20 / XChaCha20-Poly1305 (`xchacha20_seal*`, `xchacha20_open*`) |
| `hl_crypto/aes_gcm` | NIST SP 800-38D AES-128-GCM and AES-256-GCM (`aes128_gcm_seal*`, `aes128_gcm_open*`, `aes256_gcm_seal*`, `aes256_gcm_open*`, `AesGcmSealed`) |
| `hl_crypto/x25519` | RFC 7748 constant-time `x25519`, `x25519_public_key`, `x25519_shared_secret`, `x25519_keypair`, `X25519Keypair` |
| `hl_crypto/ed25519` | RFC 8032 pure Ed25519 (`ed25519_public_key`, `ed25519_keypair_from_seed`, `ed25519_keypair`, `ed25519_sign`, `ed25519_verify`, `Ed25519Keypair`) |
| `hl_crypto/ml_kem` | NIST FIPS 203 `ML-KEM-512`, `ML-KEM-768`, and `ML-KEM-1024` (`ml_kem_{512,768,1024}_{keygen,keygen_from_seed,encaps,encaps_deterministic,decaps}`, `MlKemKeypair`, `MlKemEncapsResult`) with constant-time field arithmetic, §7.2/§7.3 key validation, and constant-time implicit rejection |
| `hl_crypto/xwing` | IETF X-Wing hybrid KEM (`ML-KEM-768` + `X25519`: `xwing_keygen`, `xwing_keygen_from_seed`, `xwing_encaps`, `xwing_encaps_deterministic`, `xwing_decaps`, `XWingKeypair`, `XWingEncapsResult`) with 1216-byte public key, 32-byte secret key seed, 1120-byte ciphertext, and 32-byte shared secret |
| `hl_crypto/ml_dsa` | NIST FIPS 204 `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` (`ml_dsa_{44,65,87}_{keygen,keygen_from_seed,sign,sign_deterministic,verify}`, `MlDsaKeypair`) with hedged and deterministic signing, context-string domain separation (`ctx`), and hint verification |

### Limits

- `hkdf_sha256` output length is bounded to `255 * 32 = 8160` bytes per RFC 5869.
- AES-GCM enforces 12-byte nonces, 16-byte tags, constant-time tag verification, and NIST SP 800-38D length bounds.
- `argon2id_hash_with_ad` validates `U32` parallelism and input/output length bounds.
- ML-DSA context strings (`ctx`) are bounded to `255` bytes per NIST FIPS 204. ML-KEM, X-Wing, and ML-DSA are cross-verified against OpenSSL 3.5.10 test vectors.
- Implementations are pure-H software routines without hardware AES-NI or SHA-NI intrinsics.

### Example

```hln
import "hl_crypto" as crypto
import "hl_crypto/sha512" as sha512
import "hl_crypto/blake3" as blake3

def example() -> Void
  digest = sha512.hash_str("abc")
  b3 = blake3.hash("abc".slice(0, 3))
  key = crypto.random_key32()
  nonce = crypto.random_nonce12()
  kp = crypto.ed25519_keypair()
  _ = digest
  _ = b3
  _ = key
  _ = nonce
  _ = kp
end
```

---

## `hl_zip`

Lossless compression library and `hlz` CLI supporting the parallel `HLZ1` container alongside pure-H `LZ4` and `Zstandard` (RFC 8878) frame codecs. Manual page: `man 3 hl-zip`.

### Modules

- `hl_zip` (`src/lib.hln`): `default_config`, `compress_bytes`, `decompress_bytes`, `parse_header`, `compress_lz4`, `decompress_lz4`, `parse_lz4_header`, `compress_zstd`, `decompress_zstd`, `parse_zstd_header`.
- `hl_zip/codec`: `HLZ1` multi-threaded frame and block worker-pool codec (`1 MiB` default blocks at `-1`..`-6`, `2 MiB` at `-7`..`-9`, per-block CRC-32).
- `hl_zip/lz`: `@[nogc]` split-stream LZ77 and optimal parser (`-1`..`-9`).
- `hl_zip/tans`: `@[nogc]` 4-way interleaved 11-bit tANS entropy coder.
- `hl_zip/filter`: `@[nogc]` reversible `bcj_x86`, `delta1`, and `delta4` pre-filters.
- `hl_zip/lz4`: `@[nogc]` `xxh32`, bounds-checked raw `compress_block` / `decompress_block`, and LZ4 frame codec (independent and dependent blocks, uncompressed fallback, skippable and concatenated frames).
- `hl_zip/zstd`: `@[nogc]` `xxh64`, FSE and Huffman entropy primitives, and RFC 8878 Zstandard frame encoder and decoder interoperable with reference `zstd`.

### Limits

- `HLZ1` parallelizes compression and decompression across worker threads (`-T`); `LZ4` and `Zstandard` encode and decode single-threaded per frame in memory.
- External pre-shared dictionaries (`DictID`) are not supported for `LZ4` or `Zstandard` frames.
- `Zstandard` decompression enforces a `128 MiB` maximum window size; `Zstandard` encoding uses up to a `2 MiB` sliding window (`Single_Segment` up to `8 MiB`, `Window_Descriptor` above `8 MiB`).

### Library Example

```hln
import "hl_zip" as zip
import "std/result" as result

def compress_sample(src: Slice[U8]) -> Void
  cfg = zip.default_config(5, 4)
  match zip.compress_bytes(src, cfg)
  when .ok(packed)
    _ = zip.decompress_bytes(packed.as_slice(), 4)
  when .err(msg)
    puts(msg)
  end

  _ = zip.compress_zstd(src, 3, true)
end
```

### CLI Installation and Usage

Install `hlz` via `hlpkg install hl_zip --name hlz` or `make -C hl_zip install`.

```sh
hlz -5 input.bin                    # compress to input.bin.hlz
hlz --format lz4 -5 input.bin       # compress to input.bin.lz4
hlz --format zstd -5 input.bin      # compress to input.bin.zst
hlz -9 -T16 archive.tar             # maximum HLZ1 compression with 16 threads
hlz -d archive.zst                  # decompress (auto-detects HLZ1 / LZ4 / Zstd)
hlz -t archive.lz4                  # verify frame integrity and checksums
hlz -l archive.zst                  # inspect frame metadata
hlz --bench --format zstd file.bin  # time compress + decompress in memory
```

---

## `hl_zbench`

Benchmark library and `hl-zbench` CLI for `hl_zip` and `hltensor`. Manual page: `man 3 hl-zbench`.

### Capabilities

- Deterministic compression corpora (`make_text_corpus`, `make_elf_corpus`, `make_telemetry_corpus`, `make_random_corpus`, `read_corpus_file`) and `hlz` timing with `memcmp` round-trip verification (`run_bench`).
- Synthetic tensor corpora (`make_bf16_dense_corpus`, `make_bf16_sparse_corpus`, `make_fp16_corpus`, `make_fp32_corpus`) and `hltensor` runners (`run_hlt1_bench`, `run_plane_hlz_bench`, `run_quant_matrix_suite`, `run_dram_gemv_suite`, `run_gpu_tensor_suite`) covering CPU `FP32`, `Q8_0`, `Q8_K`, `Q8_K_REP`, `Q4_0`, `Q4_K`, and `Q4_K_REP` alongside VRAM-resident Vulkan `TensorGpu` `FP32`/`Q8_0`/`Q4_0` GEMV and register-tiled `FP32` GEMM (`GpuBenchRow`).
- Worker-thread scaling sweeps (`--scaling`), `.safetensors` inspection/pack/eval checks, and side-by-side comparisons (`--vs`) against installed external tools (`zstd`, `lz4`, `gzip`, `bzip2`, `xz`).
- Formatting and system helpers: `detect_cpus`, `parse_levels_arg`, `fmt_fixed1`, `fmt_fixed2`, `fmt_fixed4`, `fmt_pct`, `fmt_mbs`, `fmt_gbs`.

### Limits

- Depends on sibling packages `hl_zip`, `hltensor`, and `hlgpu` (Makefile supports both GNU Make and BSD Make). GPU rows in `--tensor` skip cleanly when no Vulkan 1.1+ compute device is available.
- `--vs` comparisons require the corresponding external binaries (`zstd`, `lz4`, `gzip`, `bzip2`, `xz`) to be installed on `PATH`.

### CLI Installation and Usage

Install `hl-zbench` via `hlpkg install hl_zbench --name hl-zbench` or `make -C hl_zbench install`.

```sh
hl-zbench                                            # run zip + tensor suites (4 MiB corpora)
hl-zbench --zip -L all -s 8 --scaling                # hl_zip levels 1..9 with thread scaling
hl-zbench --tensor --vs --scaling -s 8 --shape 4096x4096 -T 32
hl-zbench --vs large_file.bin                        # benchmark a file against system tools
hl-zbench path/to/model.safetensors                  # inspect, pack/unpack HLT1, and eval-st
```

---

## `hl_wire`

Binary serialization library covering MessagePack, CBOR (RFC 8949), and the Protobuf binary wire format. Manual page: `man 3 hl_wire`.

### Modules

- `hl_wire` (`src/lib.hln`): Unified top-level exports across all codecs.
- `hl_wire/val`: Dynamic `WireVal` tree (`wnil`, `wundefined`, `wsimple`, `wbool`, `wi64`, `wu64`, `wnint`, `wf32`, `wf64`, `wstr`, `wbytes`, `wext`, `wtag`, `warr`, `wmap`), `WireMap`, `WireExt`, `WireTag`, `WireMapEntry`, IEEE 754 `f16` / `f32` / `f64` helpers, and bounds-checked BE/LE `WireReader` / `WireWriter` with a configurable recursion depth guard (default `256`).
- `hl_wire/msgpack`: Full MessagePack encoder and decoder (`fixint`, `bin`, `ext`/`fixext`, `float 32/64`, `uint`/`int`, `str`, `array`, `map`). Strict `decode` rejects trailing bytes while `decode_cursor` advances through streams. Rejects `0xC1`, invalid UTF-8 strings, truncated buffers, and excessive nesting.
- `hl_wire/cbor`: RFC 8949 CBOR encoder and decoder covering major types `0..7`, semantic tags (`WireTag`), negative integers down to `-2^64`, simple values, `f16`/`f32`/`f64`, and indefinite-length strings/arrays/maps with `0xFF` break checks. `encode_canonical` implements RFC 8949 Section 4.2.1 deterministic encoding (shortest integer/float forms, canonical NaN `0xf97e00`, bytewise map key sorting, duplicate key rejection).
- `hl_wire/protobuf`: Schema-less Protobuf wire codec with LEB128 varints (10-byte limit and overflow check), `zigzag32`/`zigzag64`, wire types `0`, `1`, `2`, and `5`, and dynamic `PbMessage` (`add_*`, `get_*`, packed repeated fields, submessage merging, and lossless unknown-field round-trip).

### Limits

- MessagePack cannot encode CBOR-only variants (`wtag`, `wundefined`, `wsimple`) or integers below `I64` minimum; payload lengths follow MessagePack 32-bit bounds.
- CBOR cannot encode MessagePack `WireExt` values.
- Protobuf is a schema-less wire codec only: it does not parse `.proto` files or emit JSON/TextFormat, and it rejects deprecated group wire types (`3`, `4`), invalid wire types (`6`, `7`), and field numbers outside `1..536870911`.

### Example

```hln
import "hl_wire" as wire
import "hl_wire/cbor" as cbor

def example() -> Void
  m = wire.w_map_new()
  m.put_str("ok", wire.w_bool(true))
  m.put_str("count", wire.w_i64(42))

  mp = wire.msgpack_encode(wire.w_map_from(m))
  cb = cbor.encode_canonical(wire.w_map_from(m))

  msg = wire.pb_new()
  msg.add_i32(1, 150)
  msg.add_string(2, "testing")
  pb_bytes = msg.encode()
  _ = mp
  _ = cb
  _ = pb_bytes
end
```

---

## `hl_yaml`

YAML 1.2 Core Schema parser, typed value tree, path query/mutation engine, JSON bridge, and emitter. Manual page: `man 3 hl_yaml`.

### Capabilities

- Types: `YamlValue` (`ynull`, `ybool`, `yint`, `yfloat`, `ystr`, `ybinary`, `yseq`, `ymap`, `ytagged`), `YamlEntry`, and `YamlTagged`.
- Syntax & tags: block mappings and `-` sequences (including compact `- key: val` lists), single-line and multiline flow collections (`[...]` and `{...}`), plain scalars (`null`/`~`, `true`/`false`, decimal/hex/octal `I64`, `F64`, `.inf`, `-.inf`, `.nan`), single- and double-quoted strings, literal (`|`) and folded (`>`) block scalars, YAML 1.2 Core Schema tags (`!!str`, `!!int`, `!!float`, `!!bool`, `!!null`, `!!seq`, `!!map`, `!!binary` Base64 via `std/base64`, and canonical `!<tag:yaml.org,2002:...>` URIs), custom `!tag` and `!<tag:...>` preservation in `ytagged`, document-scoped `&anchor` / `*alias` references, `<<:` merge keys, `#` comments, and `---` / `...` document markers.
- API: `parse`, `parse_all`, `parse_with_options`, `parse_all_with_options` (`YamlParseOptions` with `max_depth` and `max_alias_expansions`), `stringify`, `stringify_all`, `stringify_pretty`, `stringify_all_pretty` (`YamlEmitOptions`: `indent`, `sort_keys`, `flow_threshold`, `quote_all_strings`), `to_json`, `from_json`, constructors (`y_null`, `y_bool`, `y_int`, `y_float`, `y_str`, `y_binary`, `y_seq`, `y_map`, `y_tagged`), path queries and mutations (`get_path`, `get_path_*`, `set_path`, `delete_path`), non-mutating `deep_merge`, and accessors (`is_null`, `as_*`, `map_has`, `map_keys`, `map_set`, `map_get*`, `map_get_binary`, `seq_len`, `seq_get`, `tag_of`, `unwrap_tag`).

### Limits

- Default `YamlParseOptions` limits are `max_depth = 64` and `max_alias_expansions = 10000` (configurable to guard against nesting and alias-expansion DoS); tab indentation is rejected with a parse error.
- `%TAG` / `%YAML` directives, complex non-string mapping keys (`?`), and YAML 1.1 legacy booleans/sexagesimals are not implemented.

### Example

```hln
import "hl_yaml" as yaml
import "std/result" as result

def example() -> Void
  doc = "service: api\nports: [8080, 8443]\npayload: !!binary SGVsbG8=\n"
  match yaml.parse(doc)
  when .ok(v)
    _ = yaml.get_path_str(v, "service")
    _ = yaml.map_get_binary(v, "payload")
    _ = yaml.to_json(v)
    _ = yaml.stringify_pretty(v, yaml.YamlEmitOptions.new(2, true, 4, false))
  when .err(msg)
    puts(msg)
  end
end
```

---

## `hl_xml`

Streaming XML 1.0 tokenizer, W3C Namespaces parser, mutable DOM tree, entity codec, serializer, streaming `XmlWriter`, and XPath-lite selector. Manual page: `man 3 hl_xml`.

### Capabilities

- Pull tokenizer (`XmlLexer`, `XmlToken`, `XmlTokenKind`): handles `<?xml ...?>`, processing instructions, start/end/self-closing elements, text, `<![CDATA[...]]>`, comments, and `<!DOCTYPE ...>` declarations (including `[...]` internal subsets) with 1-based line and column tracking.
- W3C XML 1.0 Namespaces (`parse_ns`, `XmlNsDecl`): resolves default `xmlns` and prefixed `xmlns:pfx` bindings, pre-bound `xml`, shadowing, and unbinding. Strict `parse_ns` rejects unbound prefixes, malformed QNames, reserved `xml`/`xmlns` misuse, and duplicate expanded attributes; `parse` populates valid namespace metadata while tolerating non-namespace XML. Query helpers include `child_ns()`, `children_ns()`, `find_all_ns()`, `attr_ns()`, and `resolve_prefix()`.
- DOM tree & mutations (`XmlDoc`, `XmlNode`, `XmlNodeKind`, `XmlAttr`): supports mixed content, navigation (`attr()`, `has_attr()`, `set_attr()`, `child()`, `children_named()`, `find_all()`, `text_content()`), in-place edits (`remove_attr()`, `remove_child()`, `insert_child()`, `replace_child()`, `set_text()`), and deep cloning (`clone_node()`).
- Serializer & streaming writer (`hl_xml/writer`, re-exported): `to_xml`, `to_pretty_xml`, `node_to_xml`, `node_to_pretty_xml`, and forward-only `XmlWriter` (`writer_compact`, `writer_pretty`, `write_decl`, `start_elem`, `start_elem_ns`, `attr`, `text`, `cdata`, `comment`, `pi`, `empty_elem`, `empty_elem_attrs`, `end_elem`, `end_all`, `finish`) with safe `]]>` CDATA splitting.
- XPath-lite query selector (`hl_xml/query`, re-exported): `select`, `select_first`, `select_text`, `select_attr`, `query_eval`, and `XmlQueryResult` supporting absolute (`/root/a/b`), relative (`a/b`), recursive descendant (`//item`, `a//b`), wildcard (`*`), current node (`.`), chained predicates (`[@attr]`, `[@attr="val"]`, `[@attr='val']`, 1-based `[N]`), and terminal `/@attr` and `/text()`.
- Entity codec: `decode_entities`, `encode_entities`, `encode_text`, and `encode_attr` supporting predefined XML entities plus decimal `&#N;` and hex `&#xH;` UTF-8 character references.
- Well-formedness validation returns `Result[..., String]` with 1-based line and column diagnostics on mismatched/unclosed tags, duplicate or unquoted attributes, `<` in attribute values, `--` in comments, `]]>` in text, invalid XML names, and disallowed character references.

### Limits

- Maximum element nesting depth is bounded to `512`.
- External DTD entity expansion is not performed.

### Example

```hln
import "hl_xml" as xml
import "std/result" as result

def example() -> Void
  src = "<catalog xmlns=\"urn:books\"><book id=\"1\"><title>H Guide</title></book></catalog>"
  match xml.parse_ns(src)
  when .ok(doc)
    _ = doc.child_ns("urn:books", "book")&.attr("id")
    _ = doc.select_text("//book[@id=\"1\"]/title/text()")
    _ = xml.to_pretty_xml(doc, 2)
  when .err(msg)
    puts(msg)
  end
end
```

---

## `hl_markdown`

CommonMark and GFM Markdown parser with YAML/TOML frontmatter, footnotes, safe HTML renderer, AST helpers, canonical Markdown serializer, and plain-text renderer. Manual page: `man 3 hl_markdown`.

### Capabilities

- Frontmatter (`parse_with_frontmatter`, `MdParsedDoc`, `MdFrontmatter`, `FrontmatterKind`): extracts leading YAML (`---`) and TOML (`+++`) frontmatter blocks with optional UTF-8 BOM and CRLF normalization, falling back to normal Markdown if unclosed.
- Block constructs (`MdDoc`, `MdBlock`): ATX and Setext headings, thematic breaks, fenced (` ``` `, `~~~`) and 4-space indented code blocks, nested blockquotes, tight/loose unordered and ordered lists, GFM task list checkboxes (`- [ ]`, `- [x]`, `- [X]`), GFM pipe tables with column alignment, multi-line GFM footnotes (`[^label]: ...`), link reference definitions, and raw HTML blocks.
- Inline constructs (`MdInline`): emphasis and strong emphasis (CommonMark flanking and rule-of-3), `~~strike~~`, single- and multi-backtick code spans, inline and reference links, images, URI/email autolinks, footnote references (`[^label]`), ASCII punctuation backslash escapes, and soft/hard line breaks.
- Renderers & AST tools: `to_html(doc, opts)` and `to_html_with_code_hook(doc, opts, code_renderer)` with `MdHtmlOptions` (`escape_raw_html` default `true`, `safe_links_only` default `true` blocking `javascript:`, `data:`, and `vbscript:` schemes with whitespace/entity normalization, optional deduplicated `heading_ids`, `hard_breaks`, GFM §6.9 `autolink_literals` default `true`, and optional `smart_punctuation` default `false` via `.with_autolink_literals` / `.with_smart_punctuation`), `extract_toc(doc)` (`Array[TocEntry]`), `walk_blocks(doc, visitor)`, canonical `to_markdown(doc)`, and `to_plain_text(doc)`.

### Limits

- Block and inline recursion depth is bounded to `128`.
- Frontmatter extraction returns raw YAML or TOML text without parsing structured metadata values directly.

### Example

```hln
import "hl_markdown" as md

def example() -> Void
  parsed = md.parse_with_frontmatter("---\ntitle: Hello\n---\n# Hello\n\n- [x] **Ready** with `code`[^1]\n\n[^1]: Note.\n")
  opts = md.MdHtmlOptions.new(true, true, true, false).with_smart_punctuation(true)
  _ = md.to_html(parsed.doc, opts)
  _ = md.extract_toc(parsed.doc)
  _ = md.to_markdown(parsed.doc)
  _ = md.to_plain_text(parsed.doc)
end
```
