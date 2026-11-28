# UE Brewer firmware

Compiled firmware and OTA manifests for UE Brewer. Firmware source is maintained separately.

Use the brewer dashboard in **Device** mode to check for updates and install a release while the brewer is stopped and disarmed. Devices need an initial USB installation of OTA-capable firmware and its rollback-capable bootloader.

Each release contains:

- `brewer-hardware.bin` and `hardware.json`: the physical brewer controller.
- `brewer-esp32-sim.bin` and `esp32-sim.json`: the ESP32 running the simulated mechanism.
- `SHA256SUMS`: SHA-256 checksums of all four assets.

The updater selects the correct target, validates HTTPS certificates, checks the exact binary size and checksum, and verifies the embedded target and version. It writes the inactive application slot and checks boot health before confirming the new image.

These are application images, not complete USB flash images. An assembled brewer still requires its own motor, sensor and flow commissioning before use.
