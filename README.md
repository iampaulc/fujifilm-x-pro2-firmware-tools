# Fujifilm X-PRO2 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-PRO2** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0008.DAT` (v5.17, 53.54 MB)
- **SHA-256**: `6f9792e53a776ee116732a6df4425b0f5393ad2f53655f573924afe9c61dc54d`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xa51000` | `0xba90a8` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x41025c.bin` | `0x41025c` | 32-bit | `0x1263000` | `0x1269d58` | 1 | `decompiled/stream_01_0x41025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0008.DAT
node open-camera-firmware.mjs unpack FWUP0008.DAT unpacked/
```
