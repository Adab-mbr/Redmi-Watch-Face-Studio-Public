# Bluetooth transport and SPP V2

1. Bluetooth and authentication

- **Transport.** The Mac uses **Bluetooth Classic over RFCOMM channel 2** through Apple's `IOBluetooth` framework. The watch and installer negotiate Xiaomi's **SPP V2** framing over that connection. The helper has an optional SDP lookup for the standard Serial Port service UUID `0x1101`, but the logged installations opened channel 2 directly. This path uses no BLE GATT services, characteristics, or UUIDs.
- **Authentication.** The helper opens the existing paired connection. The Xiaomi session uses the saved watch-specific key locally, exchanges fresh nonces, checks the watch's HMAC-SHA256 proof, and sends a proof back with the iOS companion type. The successful logs show the nonce-only variant. Once authenticated, the SPP V2 command channel uses AES-CTR. The upload data goes through a separate channel that the Xiaomi framing marks as plain.
- **Relationship to Mi Fitness.** This is an independent implementation of the Xiaomi wearable protocol, based on Gadgetbridge and other public protocol work. It implements the commands the watch accepts. It does not run Mi Fitness or reproduce its account, catalog, or sync workflow. I did not compare it byte for byte against a Mi Fitness transfer captured on this exact firmware.

## Transfer framing

2. From BIN to active watch face

1. **Validate the local file.** The build validator checks the Xiaomi header, descriptor and resource bounds, thumbnail, and compressed image blocks. The Watch 5 Lite validator enforces a local limit of **815,104 bytes**. The uploader separately checks the approved file's SHA-256, parses its type and ID, and checks the connected model and live face list for a collision and an available slot.
2. **Request installation.** The client sends the face ID and file length to the watch. It checks the response for rejection, including an existing ID. Then it starts a **watch-face upload, type 16**, with the file length and whole-file MD5.
3. **Send the file.** The watch returns a chunk size and resume offset. Tall Capsule Bold used **4,096-byte chunks** and offset **0**. After the channel and part headers, each full chunk carries **4,090 bytes** of the upload stream. Each part has a total-part count and a one-based index. The stream includes the MD5 and a trailing CRC-32. SPP V2 adds a sequence number and CRC-16/ARC per frame and uses ACKs, NACKs, and a sliding window. The Mac helper further splits those frames into writes of at most 128 bytes. A Mac write callback confirms a local RFCOMM write; an SPP ACK confirms a frame at the protocol level.
4. **Activate and read back.** After sending the stream, the code waits 1.5 seconds, sends the set-face command, and queries the face list. The wrapper queries again and requires the expected ID to be active and Purple Blocks still present.

**What this proves:** the client supplies integrity checks, and the watch reported the face installed and active. The uploader does **not** wait for a dedicated, decoded watch-face verification result or read the file back and compare its hash. The log's `Sending 100%` by itself is not proof of installation. Whether the watch stages the BIN in temporary storage, when it checks the whole file, and when it commits to flash are all unknown from this client code.

The parameters above are observed historical values, not universal limits or an authorization to transfer.
