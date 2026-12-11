# Compatibility and known limitations

4. Safety and compatibility

- **Firmware overwrite.** The approved wrapper pins the file hash and watch-face ID, then invokes the watch-face command and upload type. It does not send a firmware update command or choose a flash address. The watch firmware decides where to write the data. That limits what the client can do directly, but it does not rule out a bug in the watch's parser or storage handling.
- **Bricking and the earlier restart.** A permanent brick has not been observed on this watch, and the available evidence cannot rule it out. What *was* observed was a freeze and disconnect after activation of the original Ultra Orange. I rechecked the retained 116,480-byte compiler output: it fails the current validator's preview format check. The corrected BIN passes and was later confirmed active. That establishes a real incompatibility in the earlier file, but only a watch-side crash trace could prove which resource triggered the restart. The earlier face was removed and the watch recovered.
- **Custom faces and Mi Fitness.** The watch lists Bold and Purple Blocks with their IDs, names, active flags, and `canDelete: true`, the same local fields used for other removable faces. That verifies coexistence in the watch's face list, not official catalog registration. Unique IDs prevent identity collisions, but available slots, storage, and each BIN's runtime compatibility still matter.
- **Black preview.** The local validator decodes Bold's embedded **244 × 298** thumbnail. The transfer does not create a Mi Fitness catalog entry or seed its preview cache. A missing app-side preview record is plausible, but I found no Mi Fitness rendering trace that establishes the exact reason it shows black.

## Audit assessment

5. Final safety assessment

The installer has useful safeguards against **wrong files, ID collisions, malformed resources detectable offline, and broken transfers**. Its weak points are **unknown free space, unverified cleanup after interruption, activation without an explicit decoded install result, and firmware behavior when rendering a new face**. Radio loss, a wrong authentication key, device timeouts, and unexpected firmware responses can also stop the process. A face-list readback verifies registration and activation; it cannot verify screen wake, live data, touch shortcuts, or continued stability.

I would **not** describe the installer as adequately protected against storage exhaustion or partial uploads on firmware 5.2.154. Those would require usable capacity reporting, a verified way to confirm or clean up interrupted uploads, and a watch-side result before activation. Offline checks reduce compatibility risk, but the earlier Ultra Orange restart shows why they cannot eliminate it.

Only Redmi Watch 5 Lite firmware 5.2.154 is covered by the recorded observations. No model-wide, firmware-wide or future compatibility claim is made. Artifact hashes and source provenance must be supplied before any reproducible compatibility statement.
