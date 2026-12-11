# Backend architecture

The historical installer separates the Python BIN validation toolchain, TypeScript protocol/controller, and native Objective-C macOS transport. The watch's existing firmware handles parsing, registration, storage and rendering. No custom firmware or direct flash address is used.

## Source map (historical audit)

| Relative source path | Responsibility |
|---|---|
| `source/tools/native-probe/NativeSPP.m` | RFCOMM transport |
| `source/src/core/auth.ts` | Xiaomi session authentication |
| `source/src/core/files.ts` | File parsing |
| `source/src/device.ts` | Device queries, installation and transfer |
| `source/src/protocol/stream-link.ts` | Framing, acknowledgement, retransmission |
| `runtime/uploader.ts` | Approved artifact and replacement wrapper |
| `toolchain/xiaomi_bin_fixer.py` | BIN validation and graphical resource handling |

These are paths reported by the audit, not files currently present in this documentation repository. No live Mac or watch was accessed during publication.
