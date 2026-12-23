# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

BlockDevPartGPT is a RISC OS relocatable module (C, built with the RISC OS toolchain) that sits on top of the `BlockDevices` module. It scans each registered disc device for a GUID Partition Table and registers every partition it finds as a child `BlockDevice_DeviceType_Partition` device whose reads/writes are forwarded to the parent disc with the LBA shifted by the partition offset.

## Build

RISC OS build system (amu + `CModule` makefile from the RISC OS source tree), not a host toolchain. Source files have no extensions: they live in `c/`, `h/` and `cmhg/` directories (RISC OS convention, e.g. `c/Module` is Module.c). There are no tests or linters.

- `MkRam,fd7` / `MkRom,fd7` / `MkDebug,fd7` / `MkClean,fd7` are Obey files (filetype fd7) that run `amu` for the relevant target (e.g. `amu standalone THROWBACK=-throwback`) from `<Obey$Dir>`.
- The `Makefile` sets `OBJS = Module devices GPT CRC32 GUID` and enables `-DDEBUGLIB` (DebugLib). Add new C files to `OBJS`.
- `VersionNum` is maintained automatically by `srccommit`; do not edit it by hand. The CMHG header `cmhg/BlockDevPartGPTHdr` includes it and `Interface.BlockDevices.h` (from the OS headers, not in this repo).

## Architecture

- `c/Module` – module entry points (`module_initialise`/`finalise`, `module_service`, `driver_handler`) plus the core logic:
  - `device_scan` enumerates existing devices via `BlockDevice_Enumerate`; the service calls `Service_BlockDevices_DeviceAdded`/`DeviceRemoved`/`Dying` handle hotplug. Both paths go through `device_added`, which only considers `DeviceType_Disc` devices, calls `gpt_load` (`c/GPT`), which reads and validates both the primary (LBA 1) and backup tables (header CRC, entry-array CRC) and requires them to match; if the primary is corrupt, or the backup is missing/invalid or differs, it prints a message and adds no partitions. Otherwise it creates one `gpt_device_t` per non-empty entry, registering it with `BlockDevice_Register`.
  - `driver_handler` is the driver entry (CMHG generic veneer `driver_entry`) that BlockDevices calls for the partitions we register. It looks up the `gpt_device_t` by device id, adds `offset` to `xb->lba`, forwards Read/Write/Verify to the parent device, then restores the LBA. `DeviceOp_PartitionInfo` returns the GPT scheme plus type/partition GUIDs. `DeviceOp_Get/SetPartitonFlags` (R2 -> 8-byte flags) read the cached flags or call `gpt_set_flags` (`c/GPT`), which rewrites the entry in both primary and backup tables and recomputes the entry-array and header CRCs.
- `c/devices` – the global singly/doubly linked list `devices` of `gpt_device_t` (defined in `h/GPTDevice`), with `devices_find` (lookup by id) and `devices_deregister`. `devices_register` is largely superseded by `register_device` in `c/Module`.
- `c/GPT` + `h/GPT` – GPT header/entry structs and `get_header` (checks "EFI PART" signature and header CRC32). `c/CRC32`, `c/GUID` are helpers.
- `h/GPTDevice` declares `device_open/close/read/write`, which are unimplemented leftovers from the BlockDevices driver template (copied from the `BlockDeviceTest` module).

## Gotchas

- GPT's last LBA is inclusive, so partition `block_count` is `last_lba - first_lba + 1`.
- A disc whose backup GPT is missing or invalid (e.g. an image grown after partitioning) gets no partitions at all, by design.
- Debug output goes through DebugLib `dprintf` to printf (`PRINTF_OUTPUT`).
