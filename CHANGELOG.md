# Changelog

All notable changes to `win_evtx` (`Blood-Libs/win-evtx`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Checked Math & Hashing (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `EvtxError` covering container headers, CRC-32
    mismatches, record framing, `BinXml` tokens/values, XML name validation, recursion limits,
    and writer bounds.
  - Slicing-by-4 IEEE CRC-32 (`0xEDB88320`) and Windows 65599 UTF-16LE name hash.
- **4 KiB EVTX File Header & Zero-Alloc Views (`header.blood`):**
  - `EvtxFileHeader` parser/serializer (`"ElfFile\0"`, flags `EMPTY`/`DIRTY`/`FULL`/`NO_CRC32`,
    CRC-32 over bytes `0..120`).
  - Zero-allocation `@derive(Copy)` `EvtxFileView`, `ChunkIter`, `OrderedChunkIter`, and
    `oldest_chunk_index` for wrapped circular event logs.
- **64 KiB EVTX Chunk Header & String/Template Tables (`chunk.blood`):**
  - `EvtxChunkMeta`, `EvtxChunkHeader` (including inline `common_string_offsets: [u32; 64]` and
    `template_offsets: [u32; 32]`), and zero-allocation `EvtxChunkView`.
  - Strict verification of `header_checksum` (`0..120` + `128..512`) and `event_records_checksum`
    (`512..free_space_offset`), chunk string-table reader, and XML 1.0 `Name` validation.
- **Event Record Framing & Windows Primitive Types (`record.blood`):**
  - Zero-allocation `EvtxRecordView` and `RecordIter` enforcing magic `0x00002A2A` (`"**\0\0"`)
    and `size == size_copy`.
  - Exact Howard Hinnant `FILETIME` ↔ ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SS.fffffffZ`) & Unix
    timestamps, `SysTime`, RFC-4122 Windows mixed-endian `Guid`, and binary `SidView` / encoder.
- **Complete `BinXml` Decoder & Streaming XML Renderer (`binxml.blood`):**
  - All `BinXml` tokens (`0x00..0x0F` + `0x40` flag) and all scalar/array value types
    (`0x00..0x21` + `0x80` array flag), Windows-1252 `AnsiString`, UTF-16LE XML escaping,
    `TemplateInstance` / `TemplateDefinition` resolution, `NormalSubstitution` /
    `OptionalSubstitution`, `DependencyId` omission, `MS-EVEN6 §3.1.4.7.5` array element expansion,
    nested `BinXml`, and `MAX_DEPTH = 32` / `MAX_OUTPUT_BYTES = 16 MiB` guards.
  - Indented (default) and compact XML rendering (`render_record_xml`, `render_record_xml_with`,
    `render_record_xml_into`, `render_record_xml_with_scratch`) matching `evtx 0.18.0` byte-for-byte.
- **Canonical `.evtx` Writer (`writer.blood`):**
  - `EvtxWriter`, `TemplateDef`, and `SubstValue` generating valid 4 KiB headers, 64 KiB chunks
    with dual IEEE CRC-32s, populated 65599 string buckets and template buckets, shared per-chunk
    templates, and automatic multi-chunk rollover.
- **Verification Suite (`evtx_tests.blood`, `property_tests.blood`):**
  - 18 VM-verified tests covering IEEE CRC-32, file/chunk/record validation, GUID/SID/FILETIME/SysTime,
    all `BinXml` tokens and value types, template reuse, XML escaping, multi-chunk rollover,
    corruption & anti-recursion guards, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property
    tests, and zero-trap fuzzing.
