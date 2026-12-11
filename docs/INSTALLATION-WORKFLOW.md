# Historical installation workflow

> This documents prior behavior, not a runnable guide or authorization. The current policy blocks unknown storage, unverified records and missing completion evidence.

2. From BIN to active watch face

1. **Validate the local file.** The build validator checks the Xiaomi header, descriptor and resource bounds, thumbnail, and compressed image blocks. The Watch 5 Lite validator enforces a local limit of **815,104 bytes**. The uploader separately checks the approved file's SHA-256, parses its type and ID, and checks the connected model and live face list for a collision and an available slot.
2. **Request installation.** The client sends the face ID and file length to the watch. It checks the response for rejection, including an existing ID. Then it starts a **watch-face upload, type 16**, with the file length and whole-file MD5.
3. **Send the file.** The watch returns a chunk size and resume offset. Tall Capsule Bold used **4,096-byte chunks** and offset **0**. After the channel and part headers, each full chunk carries **4,090 bytes** of the upload stream. Each part has a total-part count and a one-based index. The stream includes the MD5 and a trailing CRC-32. SPP V2 adds a sequence number and CRC-16/ARC per frame and uses ACKs, NACKs, and a sliding window. The Mac helper further splits those frames into writes of at most 128 bytes. A Mac write callback confirms a local RFCOMM write; an SPP ACK confirms a frame at the protocol level.
4. **Activate and read back.** After sending the stream, the code waits 1.5 seconds, sends the set-face command, and queries the face list. The wrapper queries again and requires the expected ID to be active and Purple Blocks still present.

**What this proves:** the client supplies integrity checks, and the watch reported the face installed and active. The uploader does **not** wait for a dedicated, decoded watch-face verification result or read the file back and compare its hash. The log's `Sending 100%` by itself is not proof of installation. Whether the watch stages the BIN in temporary storage, when it checks the whole file, and when it commits to flash are all unknown from this client code.

## Storage, deletion and interruption

3. Storage, deletion, and interrupted transfers

| Question | What the code and logs establish |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Why is free space unknown? | In the saved Bold run, system subtype `62` returned a top-level status of `1` and no `storageInfo` payload containing used and total bytes. The exact meaning of that status on this firmware is unverified. |
| What if the file is too large for the remaining space? | When figures are available, the shared installer refuses an upload that would leave less than **20%** free. When figures are missing, it logs a warning and proceeds if the wrapper permits it. The watch can refuse the install or upload negotiation, but the logs do not establish that it reliably rejects insufficient space before receiving data. An available face slot does not measure free bytes. |
| Can an incomplete transfer leave data behind? | The client understands a watch-supplied resume offset, but has no explicit upload-abort, partial-file deletion, or storage reconciliation step. The successful runs had resume offset zero. There is no evidence showing whether this firmware reclaims interrupted uploads automatically or could retain them indefinitely. |
| How are faces removed or replaced? | The deletion command targets a face ID. The client refuses to delete an active or nondeletable face. The older replacement wrapper could activate another face, verify that switch, delete the inactive candidate, then verify its absence. The latest Bold wrapper used a new ID and performed no deletion. |

If Bluetooth drops or the watch restarts, the current attempt fails or times out and the wrapper closes the session. There is **no automatic reinstall or rollback**. The SPP layer can resend individual unacknowledged frames while connected; that is separate from retrying an installation. Keeping Purple Blocks installed provides a manual fallback if the watch remains responsive. Closing the transfer's RFCOMM channel can leave the underlying Bluetooth connection up if it was already connected before the helper started.
