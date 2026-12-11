# Redmi Watch Face Studio

> **Experimental research — not a production installer. Physical installations are blocked under the current safety policy.**

Native macOS-to-Redmi Watch 5 Lite watch-face transfer and binary research, developed with assistance from OpenAI Codex. This is an independent project, not Xiaomi software or Apple watchOS. The established transfer session requires no third-party mobile application; initial pairing and acquisition of the legitimate device-specific authentication key are prerequisites and are not documented here.

## Tested environment

| Component | Observed implementation |
| --- | --- |
| Device | Redmi Watch 5 Lite |
| Firmware | 5.2.154 |
| Host | macOS |
| Transport | Bluetooth Classic, RFCOMM channel 2 |
| Protocol | Xiaomi SPP V2 |
| Native helper | Objective-C / Apple IOBluetooth |
| Protocol backend | TypeScript |
| Binary validator | Python |
| Artifact | Xiaomi watch-face BIN |

## Backend at a glance

Loading

```mermaid
flowchart TD
 A[Face design and resources] --> B[BIN builder and host validator]
 B --> C[Artifact hash and safety preflight]
 C --> D[TypeScript installation controller]
 D --> E[Xiaomi authentication and SPP V2 framing]
 E --> F[Native macOS IOBluetooth helper]
 F --> G[Paired watch via RFCOMM]
 G --> H[Device registration and activation readback]
```

The client uses the normal watch-face download channel, not firmware-update commands or direct flash writes. Bluetooth authentication exchanges nonces and HMAC-SHA256 proofs using a locally held device-specific key. Authenticated commands use AES-CTR; the separate file channel is marked plain by Xiaomi framing. Negotiated chunks, frame sequence numbers, acknowledgements and checksums handle transport integrity. Device registration and active-face readback are distinct from byte transfer and runtime stability.

## Documentation

*   [Architecture](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/ARCHITECTURE.md)
*   [Bluetooth protocol](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/BLUETOOTH-PROTOCOL.md)
*   [Authentication](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/AUTHENTICATION.md)
*   [BIN format and validation](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/BIN-FORMAT.md)
*   [Installation workflow](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/INSTALLATION-WORKFLOW.md)
*   [Safety policy](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/SAFETY-POLICY.md)
*   [Compatibility and limitations](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/COMPATIBILITY.md)
*   [Critical incident: Lavender Modular](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/docs/incidents/IR-2026-12-10.md)
*   [Security](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/SECURITY.md) and [changelog](/Adab-mbr/Redmi-Watch-Face-Studio-Public/blob/main/CHANGELOG.md)

## Results and release status

Tall Capsule Bold was reported active with Purple Blocks 12h preserved. The original Ultra Orange and Lavender Modular builds caused activation failures; the watch recovered. Lavender Modular is unsafe and must not be installed. Host validation is not firmware compatibility verification. Storage availability, interrupted-transfer cleanup and explicit device completion remain unresolved on the tested firmware.

This repository is initially documentation-only, derived from the saved 10 December 2026 engineering audit and incident report. The original source, build artifacts, hashes, logs and exact command-line invocation have not been independently retrieved or verified in this repository. No executable installer is released. The safety policy is a requirement, not a claim that the old software enforces it.

## Acknowledgments and licensing

The protocol work was informed by Gadgetbridge and other public protocol research. See [https://gadgetbridge.org/](https://gadgetbridge.org/) for the upstream project. Exact upstream source provenance, dependency licenses and asset rights require review before distributing code or binaries. No project license is assigned yet. Xiaomi and Redmi are trademarks of their respective owners. This project is not affiliated with or endorsed by Xiaomi.
