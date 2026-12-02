# Nikon D5300 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (18315 functions)** for the **Nikon D5300** (`D5300_0103.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D5300_0103.bin` (22.75 MB)
- **SHA-256**: `59c893dfb15e79a8fd10507ac2aa84ffde6c6f0fea51d6a12d12e588c3d7ecff`
- **Modules**: `a930_010103.bin`, `b930_103.bin`
- **Ghidra 12.2 Decompilation**: **18315 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D5300_0103.bin
node open-camera-firmware.mjs unpack D5300_0103.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D5300_0103_mod.bin --brand nikon
```
