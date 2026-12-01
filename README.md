# fujifilm-x-pro2-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-PRO2** (`FWUP0008.DAT`, v5.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-PRO2** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0008.DAT` (v5.17, 53.54 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `6f9792e53a776ee116732a6df4425b0f5393ad2f53655f573924afe9c61dc54d` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xa51000` | `0xba90a8` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x41025c.bin` | `0x41025c` | 32-bit | `0x1263000` | `0x1269d58` | 1 | `decompiled/stream_01_0x41025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0008.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0008.DAT
node open-camera-firmware.mjs unpack FWUP0008.DAT unpacked/
```
