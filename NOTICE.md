# NOTICE

`win_evtx` (`Blood-Libs/win-evtx`) is an independent, clean-room pure Blood implementation of
the Windows XML Event Log (`.evtx` `ElfFile` / `ElfChnk`) container and Microsoft Binary XML
(`BinXml`) codec, featuring zero-allocation header/chunk/record views, IEEE CRC-32 validation,
streaming XML rendering, and a canonical `.evtx` writer.

## Upstream Reference Studied

- **Project:** `omerbenamram/EVTX` (crate `evtx` `0.18.0`)
  - **Repository:** <https://github.com/omerbenamram/EVTX>
  - **Commit SHA studied:** `af41bd7040e42f58cb2567ab330618f12e19ad1d` (matching crates.io `evtx 0.18.0` parser and XML rendering sources)
  - **Original Author:** Omer Ben-Amram
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Windows XML Event Log (`.evtx`) Binary Format:**
  - 4,096-byte `ElfFile\0` File Header (first/last chunk numbers, next record identifier, version
    `3.1`, flags `DIRTY` / `FULL` / `NO_CRC32`, IEEE CRC-32 over bytes `0..120`).
  - 65,536-byte `ElfChnk\0` Chunk Header (record number/ID ranges, `last_event_record_data_offset`,
    `free_space_offset`, event records IEEE CRC-32 over `512..free_space_offset`, chunk header
    IEEE CRC-32 over `0..120` + `128..512`, 64-bucket `common_string_offsets` with Windows 65599
    UTF-16 hashing, and 32-bucket `template_offsets`).
  - Event Record framing (`0x00002A2A` / `"**\0\0"` magic, `size`, `event_record_id`, 64-bit
    Windows `FILETIME`, `BinXml` payload, trailing `size_copy` symmetry verification).
- **Microsoft EventLog Remoting Protocol (`[MS-EVEN6]`) Binary XML (`BinXml`):**
  - Tokens `0x00..0x0F` (and `0x40` continuation flag): `EOF`, `OpenStartElement`,
    `CloseStartElement`, `CloseEmptyElement`, `EndElement`, `Value`, `Attribute`, `CDataSection`,
    `CharRef`, `EntityRef`, `PITarget`, `PIData`, `TemplateInstance`, `NormalSubstitution`,
    `OptionalSubstitution`, and `FragmentHeader`.
  - Scalar value types `0x00..0x21` and array flag `0x80` (`Null`, UTF-16LE `String`, Windows-1252
    `AnsiString`, signed/unsigned integers, IEEE-754 `Real32`/`Real64`, `Bool`, `Binary`,
    RFC-4122 mixed-endian `Guid`, `SizeT`, `FileTime`, `SysTime`, `Sid`, `HexInt32`, `HexInt64`,
    and nested `BinXml`), `DependencyId` omission, array element expansion (`MS-EVEN6 §3.1.4.7.5`),
    and XML 1.0 `Name` & escaping rules.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
