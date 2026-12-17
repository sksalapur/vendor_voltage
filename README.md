# `vendor/voltage` — VoltageOS 17 Fork (`camellia`)

Forked from [VoltageOS/vendor_voltage](https://github.com/VoltageOS/vendor_voltage) (`17`) for Xiaomi `camellia` builds on VoltageOS 17 (`cp2a`).

## Changes on `voltage-17`

- **`SimpleDeviceConfig` AppOps fix (`overlay/common/packages/apps/SimpleDeviceConfig/res/values/config.xml`):**
  - Removed obsolete `privacy/discrete_history_ops_cslist` override containing deprecated/removed Android 13–15 AppOp IDs (`record_audio_hotword`, `fine_location_source`, etc.) while missing Android 16/17 ops (`read_media_*`, `nearby_wifi_devices`, `ranging`, `access_local_network`), eliminating the boot-time `AppOpHistoricalRegistry config check` diagnostic notification on `cp2a`.

## Credits

- **[VoltageOS](https://github.com/VoltageOS)** — VoltageOS 17 (`17`) vendor build system, overlays, and features.
- **[LineageOS](https://github.com/LineageOS)** — Common AOSP/Lineage vendor infrastructure.
- **[sksalapur](https://github.com/sksalapur)** — `SimpleDeviceConfig` Android 17 (`cp2a`) AppOp historical registry cleanup (`voltage-17`).
