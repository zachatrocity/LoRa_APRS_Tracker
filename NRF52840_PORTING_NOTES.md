# nRF52840 / Heltec Mesh Node T114 porting spike

## What I tested

- Forked upstream repo to: `zachatrocity/LoRa_APRS_Tracker`
- Added a temporary PlatformIO test environment: `nrf52840_dk_test`
  - `platform = nordicnrf52`
  - `board = nrf52840_dk`
  - `framework = arduino`
- Ran:
  - `pio run -e nrf52840_dk_test`

## Result

The project does **not** build for nRF52840 in its current state.

## Primary blockers found

1. **ESP32-only headers and APIs used directly**
   - `BluetoothSerial.h`
   - `esp_bt.h`
   - `WiFi.h` / `WiFiUdp.h`
   - `FS.h` / `SPIFFS.h`
   - deep sleep and other `esp_*` calls

2. **ESP32-specific dependencies in `common_settings.ini`**
   - `ESP32Async/AsyncTCP`
   - `ESP32Async/ESPAsyncWebServer`
   - `peterus/esp-logger`

3. **BLE stack mismatch**
   - `NimBLE-Arduino` fails for this target with missing `ext_nimble_config.h` in current setup.

4. **Toolchain macro conflicts**
   - `min` / `max` macro conflicts on ARM toolchain (`nordicnrf52` platform).

5. **Board support mismatch**
   - Heltec Mesh Node T114 uses `nRF52840 + SX1262`, but this repo’s variants are all ESP32 family focused.

## Heltec T114 research notes

Heltec docs indicate the T114 uses Heltec's custom nRF52 framework (Arduino board package), not the ESP32 setup used by this project:

- Product page: https://heltec.org/project/mesh-node-t114/
- Docs: https://docs.heltec.org/en/node/nrf/mesh_node_t114/
- Quick start references Heltec nRF52 board package:
  - `https://github.com/HelTecAutomation/Heltec_nRF52/releases/download/1.7.0/package_heltec_nrf_index.json`

## Practical path to support T114

A realistic port likely requires:

1. New board variant for T114 pin mapping (SX1262, GPS UART, display pins, buttons, battery).
2. Platform abstraction layer split:
   - `platform_esp32.*`
   - `platform_nrf52.*`
3. Replacement/removal of ESP32-only modules on nRF52:
   - BT Classic (`BluetoothSerial`) likely dropped; BLE-only path.
   - web server path likely disabled or rewritten for nRF52.
   - filesystem layer switched from SPIFFS to supported nRF52 FS/storage.
4. Conditional dependency sets in PlatformIO (`lib_deps` per target).

## Recommendation

Treat this as a **porting project**, not a simple board add. Start with a minimal "tracker-only" profile (GPS + LoRa beaconing + display), then reintroduce advanced features incrementally.
