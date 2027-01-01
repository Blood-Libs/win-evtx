# `win_evtx` — Pure Blood Zero-Alloc Windows Event Log (`.evtx`) & Binary XML (`BinXml`) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/win-evtx/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/win-evtx/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/win-evtx@v0.1.0 --name win_evtx`
> **Docs & Benchmarks:** [blood-libs.github.io/win-evtx/](https://blood-libs.github.io/win-evtx/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.665 ms | 0.358 ms | Rust 1.86× faster |
| WASM32 `Oz` gz | 46.0 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 245.1 KiB / 2184 KiB | 1026.0 KiB / 3372 KiB | -76% ELF |
| LLVM Tests | 18/18 passed (1.04s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for **Windows Event Log (`.evtx` `ElfFile` / `ElfChnk`)**
and **Microsoft Binary XML (`BinXml`, `[MS-EVEN6]`)** in pure **Blood `v0.0.26`**, inspired by
`omerbenamram/EVTX` (`evtx 0.18.0`).

## Capabilities & Scope

- **EVTX File Header (`header.blood`):**
  - 4,096-byte `"ElfFile\0"` header parser & serializer (`first_chunk_number`, `last_chunk_number`,
    `next_record_identifier`, `header_size = 128`, `minor_version = 1`, `major_version = 3`,
    `header_block_size = 4096`, `chunk_count`, flags `DIRTY` / `FULL` / `NO_CRC32`).
  - Slicing-by-4 **IEEE CRC-32** (`0xEDB88320`) verification over bytes `0..120`.
  - Zero-allocation `@derive(Copy)` `EvtxFileView`, `ChunkIter`, and `OrderedChunkIter` (starts at
    the chunk holding the oldest record ID and wraps around cleanly for circular logs).
- **EVTX Chunk Header (`chunk.blood`):**
  - 65,536-byte `"ElfChnk\0"` chunk parser with `EvtxChunkMeta` / `EvtxChunkHeader`, inline
    `common_string_offsets: [u32; 64]` and `template_offsets: [u32; 32]`.
  - Strict IEEE CRC-32 verification of both `header_checksum` (`0..120` + `128..512`) and
    `event_records_checksum` (`512..free_space_offset`).
  - Chunk string-table lookup (`read_chunk_name_entry`, Windows 65599 name hash) and XML 1.0
    `Name` validation (`is_xml_name`).
- **Event Record Framing & Windows Types (`record.blood`):**
  - Zero-allocation `EvtxRecordView` and `RecordIter` enforcing magic `0x00002A2A` (`"**\0\0"`),
    bounds, and strict `size == size_copy` symmetry.
  - Exact Howard Hinnant proleptic Gregorian calendar math for 64-bit Windows `FILETIME` (100 ns
    ticks since `1601-01-01T00:00:00Z`) ↔ ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SS.fffffffZ`) and Unix
    timestamps, 16-byte `SysTime`, RFC-4122 Windows mixed-endian `Guid`, and binary `SidView`
    (`S-<rev>-<auth>-<sub0>-...`).
- **Complete `BinXml` Decoder & Streaming XML Renderer (`binxml.blood`):**
  - All official `BinXml` tokens: `EOF` (`0x00`), `OpenStartElement` (`0x01`/`0x41`),
    `CloseStartElement` (`0x02`), `CloseEmptyElement` (`0x03`), `EndElement` (`0x04`),
    `Value` (`0x05`/`0x45`), `Attribute` (`0x06`/`0x46`), `CDataSection` (`0x07`/`0x47`),
    `CharRef` (`0x08`/`0x48`), `EntityRef` (`0x09`/`0x49`), `PITarget` (`0x0A`), `PIData` (`0x0B`),
    `TemplateInstance` (`0x0C`), `NormalSubstitution` (`0x0D`), `OptionalSubstitution` (`0x0E`),
    and `FragmentHeader` (`0x0F`).
  - All `BinXml` scalar value types (`0x00..0x21`) and array bit (`0x80`): `Null`, UTF-16LE
    `String`, Windows-1252 `AnsiString`, `Int8`..`UInt64`, `Real32`/`Real64`, `Bool` (preserving
    Windows irregular non-0/1 bitmask integers), `Binary`, `Guid`, `SizeT`, `FileTime`, `SysTime`,
    `Sid`, `HexInt32`, `HexInt64`, and nested `BinXml`.
  - Byte-for-byte XML output parity with `evtx 0.18.0` (both indented 2-space default and compact
    modes), template reuse by chunk offset, `DependencyId` omission, `MS-EVEN6 §3.1.4.7.5` array
    element expansion, reusable `RenderScratch` + `std.bytes.Bytes` buffers, and anti-recursion /
    output-budget guards (`MAX_DEPTH = 32`, `MAX_OUTPUT_BYTES = 16 MiB`).
- **Canonical `.evtx` Writer (`writer.blood`):**
  - `EvtxWriter`, `TemplateDef`, and `SubstValue` generating 100% spec-compliant `.evtx` files
    (4 KiB File Header + 64 KiB Chunks with IEEE CRC-32s, populated 65599 string buckets and
    template buckets, shared per-chunk `TemplateInstance` reuse, automatic multi-chunk rollover)
    fully readable by Windows Event Viewer and `evtx 0.18.0`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — compiles cleanly to native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports** (unlike Rust `evtx 0.18.0`, whose default
  `ahash` / `getrandom` dependency requires JS imports on `wasm32-unknown-unknown`).
- **Proven zero-allocation container & CRC walk:** `EvtxFileView`, `ChunkIter`, `OrderedChunkIter`,
  `EvtxChunkView`, `RecordIter`, `EvtxRecordView`, `Guid`, `SidView`, and IEEE CRC-32 validation
  are all `@derive(Copy)` and perform **0 heap allocations** — proven by `@budget(max_heap_allocs: 0)`
  tests in the Blood BIR VM (including reusable-buffer XML rendering with 0 per-record allocations).
- **Fuzz-hardened:** Checked `u64` offset arithmetic, `MAX_DEPTH = 32` recursion cap, and zero-trap
  fuzzing across arbitrary and mutated `.evtx` / `BinXml` inputs.

## Installation

Add `win_evtx` to your `package.blood`:

```blood
Package {
    name: "my_evtx_inspector"
    src: "."
    deps: [
        Dep { name: "win_evtx", git: "https://github.com/Blood-Libs/win-evtx", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing & Rendering `.evtx` Records

```blood
let file: win_evtx.EvtxFileView = win_evtx.EvtxFileView.parse_strict(evtx_bytes)?
let chunks: win_evtx.OrderedChunkIter = file.chunks_in_record_order(true)
let scratch: win_evtx.RenderScratch = win_evtx.RenderScratch.new()
let xml_buf: std.bytes.Bytes = std.bytes.Bytes.with_capacity(2048u64)

loop {
    let .Some(chunk) = chunks.next()? else { break }
    let recs: win_evtx.RecordIter = chunk.records_strict()
    loop {
        let .Some(rec) = recs.next()? else { break }
        xml_buf.clear()
        win_evtx.render_record_xml_with_scratch(
            rec,
            win_evtx.RenderOptions.default(),
            mut scratch,
            mut xml_buf,
        )?
        let _ = (rec.event_record_id, rec.filetime, xml_buf.len())
    }
}
```

### Writing Spec-Compliant `.evtx` Files

```blood
let prov_guid: win_evtx.Guid = win_evtx.Guid.parse_str("54849625-5478-4994-A5BA-3E3B0328C30D") ?? win_evtx.Guid {
    data1: 0u32, data2: 0u16, data3: 0u16, data4: [0u8; 8],
}
let tpl: win_evtx.TemplateDef = win_evtx.TemplateDef.new(prov_guid)
tpl.open("Event", true)
tpl.attr("xmlns", false)
tpl.value_str("http://schemas.microsoft.com/win/2004/08/events/event", false)
tpl.close_start()
tpl.elem_subst("EventID", 0u16, win_evtx.VAL_UINT16)
tpl.elem_subst("User", 1u16, win_evtx.VAL_STRING)
tpl.end_element()

let w: win_evtx.EvtxWriter = win_evtx.EvtxWriter.new()
let ft: u64 = win_evtx.fields_to_filetime(2026u16, 10u8, 27u8, 12u8, 0u8, 0u8, 0u32)?
let vals: Vec<win_evtx.SubstValue> = [
    .UInt16 { value: 4624u16 },
    .String { value: "Administrator" },
]
w.write_template_record(1u64, ft, tpl, vals.view_of())?
let evtx_file: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `EvtxError`, checked `u64` math, slicing-by-4 IEEE CRC-32 (`0xEDB88320`), Windows 65599 name hash, UTF-8 scalar decoding |
| `header.blood` | 4 KiB `EvtxFileHeader` parser/writer, zero-alloc `EvtxFileView`, `ChunkIter`, `OrderedChunkIter`, oldest-chunk discovery |
| `chunk.blood` | 64 KiB `EvtxChunkMeta`, `EvtxChunkHeader` (`common_string_offsets[64]`, `template_offsets[32]`), zero-alloc `EvtxChunkView`, header & records CRC-32 validation, string table & XML 1.0 `Name` validation |
| `record.blood` | Zero-alloc `EvtxRecordView` & `RecordIter` (`0x00002A2A` magic, `size == size_copy`), Howard Hinnant `FILETIME` ↔ ISO-8601 UTC / Unix, `SysTime`, RFC-4122 `Guid`, and `SidView` |
| `binxml.blood` | Complete `BinXml` token (`0x00..0x0F`) & value (`0x00..0x21` + `0x80` arrays) decoder, streaming XML renderer (`render_record_xml*`), `RenderScratch`, `DependencyId`, array expansion, `MAX_DEPTH = 32` guard |
| `writer.blood` | Canonical `EvtxWriter`, `TemplateDef`, `SubstValue`, automatic multi-chunk rollover, populated string/template hash tables, valid IEEE CRC-32s |
| `evtx_tests.blood` | Unit & integration tests covering CRC-32, headers, chunks, records, GUID/SID/FILETIME/SysTime, all BinXml tokens & value types, template reuse, XML escaping, multi-chunk rollover, corruption & depth guards |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trip suites, and zero-trap fuzzing |

## Feature Parity vs Upstream (`omerbenamram/EVTX` `0.18.0`)

| Feature | Status | Notes |
|---|---|---|
| 4 KiB `ElfFile` Header + IEEE CRC-32 | Full | Zero-alloc `EvtxFileView`; `DIRTY`/`FULL`/`NO_CRC32` flags |
| 64 KiB `ElfChnk` Header + Dual CRC-32 + Inline Tables | Full | Zero-alloc `EvtxChunkView`; circular-log `OrderedChunkIter` |
| Event Record Framing (`0x00002A2A` + `size_copy`) | Full | Zero-alloc `RecordIter`; strict and lenient modes |
| `BinXml` Tokens `0x00..0x0F` & Value Types `0x00..0x21` + `0x80` Arrays | Full | Indented & compact XML output matching `evtx 0.18.0` byte-for-byte |
| `TemplateInstance` Reuse, `OptionalSubstitution`, `DependencyId`, Array Expansion | Full | Protected by `MAX_DEPTH = 32` and `MAX_OUTPUT_BYTES = 16 MiB` |
| Canonical `.evtx` Writer (`EvtxWriter`) | Beyond upstream | Emits full valid multi-chunk `.evtx` files readable by `evtx 0.18.0` |
| Freestanding `wasm32-unknown-unknown` (0 host imports) | Beyond upstream | `evtx 0.18.0` pulls `ahash`/`getrandom` requiring JS imports on WASM32 |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `evtx` 0.18.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`8266275382666730053`), ABBA interleaving, and `5×` liveness gates. Full harness and all 180 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 179-win-evtx Benchmark Workload (Windows Event Log `.evtx` + Binary XML `BinXml`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.665 ms/call | 0.358 ms/call | Rust 1.86× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2184 KiB | 3372 KiB | -35% |
| **Native ELF binary** (stripped release) | 245.1 KiB | 1026.0 KiB | -76% |
| **Release build time** (cold) | 2.2s | 24.4s | 11.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.975 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 131.1 KiB / **56.5 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 75.7 KiB / **46.0 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=18 executed=18 passed=18 failed=0 skipped=0 refused=0` (1.04s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.86×** natively (`0.665 ms` vs `0.358 ms`) and Blood runs **100% freestanding in WASM32** (`0.975 ms`, `46.0 KiB` `Oz` gz, `0` host imports), whereas `evtx` 0.18.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -76% native ELF, and -35% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions.
