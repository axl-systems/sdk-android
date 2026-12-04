# AXL SDK — Release Notes

---

## 26.3.1

**Enhanced device: AXL Flat**

The SDK now auto-detects the AXL Flat hardware (VID `0x061F` / PID `0x3C38`) over USB. `connect()` identifies it automatically; it appears as `"AXL Flat"` in connection logs and `DeviceInfo`. The Flat uses a different config wire format from AXL Flat/Bin — the SDK handles the serialization automatically via `sendDeviceConfig()`. No app changes are required to support this device.

**New: `deviceInfo.getModuleId()` and `DeviceInfo.hasCapability()` — capability-based device detection**

`DeviceInfo` now carries a `moduleId` field (e.g. `"AXLF1"`, `"AXLF2"`, `"AXLB1"`) populated from the device handshake. On older firmware that does not send a module ID, the SDK derives it from the device type.

Use `DeviceInfo.hasCapability(moduleId, CAP_*)` to gate UI features on the actual connected hardware instead of comparing raw device-type strings:

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    sectionWifi.isVisible = DeviceInfo.hasCapability(deviceInfo.moduleId, DeviceInfo.CAP_WIFI)
}
```

New module ID constants: `DeviceInfo.MODULE_ID_AXLF1`, `MODULE_ID_AXLF2`, `MODULE_ID_AXLB1`

New capability flags: `CAP_BARCODE`, `CAP_WIFI`, `CAP_FLAT_LITE_CONFIG`, `CAP_HOP_FREQUENCY`, `CAP_BIN_FREQUENCY`, `CAP_SINGLE_ANTENNA`

**Changed: Hop frequency table reduced to 5 channels (AXL Flat and AXL Bin)**

The hop frequency table for AXL Flat and AXL Bin has been reduced from 20 channels (1–20) to 5 channels (1–5). Each entry is now a set of frequency values rather than a single value. Apps that display a hop frequency picker should update their range and labels accordingly.

**New: `sdk.getNetworkStatus()` → `onNetworkStatusReceived()` — AXLF2 and later**

Returns the device's live network state including internet connectivity, IP address, and WiFi SSID:

```kotlin
sdk.getNetworkStatus()

override fun onNetworkStatusReceived(status: JSONObject) {
    val online   = status.optBoolean("internet", false)
    val ip       = status.optString("ip", "")
    val wifiSsid = status.optJSONObject("wifi")?.optString("ssid", "") ?: ""
}
```

Gate on `DeviceInfo.CAP_WIFI` — only AXLF2 (and later) devices support this command.

**New: `sdk.setDeviceDebugMode(boolean)` → `onDebugModeChanged()`**

Sends a debug-mode toggle command to the connected device. The `onDebugModeChanged(ack)` callback fires once the device confirms the change. While debug mode is active, the SDK emits verbose TX/RX and tag-detection logs via `Logger.d`. Toggle from a debug switch in your settings UI:

```kotlin
sdk.setDeviceDebugMode(true)

override fun onDebugModeChanged(ack: JSONObject) {
    val active = ack.optBoolean("ack_debug_mode", false)
    Log.i("AXL", "debug mode active: $active")
}
```

**New: `SdkConfig.Builder.connectRetries(int)`**

Configures the maximum number of `connection_sync` retry attempts before `onError()` is dispatched. The default (12) covers PAX L1400 USB cold-boot (~30 s). For devices that maintain USB power between reconnects, 5 retries is typically sufficient:

```kotlin
SdkConfig.Builder()
    .connectRetries(5)   // warm-boot device; cold-boot devices should keep the default
    .build()
```

**New: `sdk.getVersion()` / `sdk.getVersionCode()`**

Returns the SDK version as a human-readable string (e.g. `"26.3.1"`) or as an integer code (e.g. `260301`) for programmatic comparisons. Use this to log the SDK version on startup or gate behavior on a minimum SDK version.

**New: Antenna power range constants**

`read_power` uses different units depending on the device family. The following constants make the ranges explicit:

```kotlin
RfidDeviceConfig.MAX_READ_POWER_AXLF1  // 2400  (1/100 dBm scale — e.g. 2400 = 24.00 dBm)
RfidDeviceConfig.MAX_READ_POWER_AXLB1  // 2400  (1/100 dBm scale)
RfidDeviceConfig.MAX_READ_POWER_AXLF2  // 28    (direct dBm — e.g. 28 = 28 dBm)
```

Gate the slider max on `deviceInfo.moduleId` from `onDeviceIdentified()`:

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    val maxPower = when (deviceInfo.moduleId) {
        DeviceInfo.MODULE_ID_AXLF2 -> RfidDeviceConfig.MAX_READ_POWER_AXLF2
        else                       -> RfidDeviceConfig.MAX_READ_POWER_AXLF1
    }
    powerSlider.max = maxPower
}
```

**New device: AXLF3 — EPC-to-UPC conversion configuration**

AXLF3 is a new AXL Flat firmware variant that adds EPC-to-UPC conversion settings. All AXLF2 features (WiFi, barcode, network status) are present in AXLF3. Four config fields are **AXLF3 only**:

```kotlin
RfidDeviceConfig.Builder()
    .outputMode(1)        // 0=EPC (default), 1=UPC-POS, 2=UPC-Manual
    .outputFormat(0)      // 0=UPC-A, 1=GTIN-13, 2=GTIN-14
    .usbMode(1)           // 0=HID keyboard, 1=Serial CDC
    .clearBtnDelay(3000)  // clear-button long-press delay in ms
```

Gate on the new capability flag:

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    val hasEpcUpc = DeviceInfo.hasCapability(deviceInfo.moduleId, DeviceInfo.CAP_EPC_UPC_CONFIG)
    sectionOutputMode.isVisible = hasEpcUpc
}
```

New SDK additions for AXLF3: `DeviceInfo.MODULE_ID_AXLF3`, `DeviceInfo.CAP_EPC_UPC_CONFIG`, `RfidDeviceConfig.MAX_READ_POWER_AXLF3` (= 28, same dBm scale as AXLF2).

**Fixed: `getHealthInfo()` cascading E003 errors during active RFID scanning**

Calling `getHealthInfo()` while RFID scanning was active intermittently produced three consecutive `E003 COMMAND_TIMEOUT` errors. The firmware accesses the SD card to gather diagnostics, which can take up to ~30 s during active scanning. This has been fixed — `getHealthInfo()` now handles the extended response time correctly and will not produce spurious errors during normal scanning operation.

**Fixed: RF hardware errors from the RFID module were silently dropped**

Firmware-level RF errors (e.g. `TMR_read err: 0x01000005`) were previously swallowed and incorrectly surfaced as `[E004] INVALID_JSON`. These errors are now delivered to `onError()` as `[E008] DEVICE_ERROR: <message>` so the app can respond appropriately and distinguish device hardware errors from SDK errors programmatically:

```kotlin
override fun onError(message: String) {
    when {
        message.startsWith("[E008]") -> {
            // RF hardware error from device — transient, scanning may continue.
            // Log it; consider showing a soft warning if it repeats.
        }
        message.startsWith("[E003]") -> { /* timeout — check cable */ }
    }
}
```

No app-side changes are required to receive this fix — `onError()` already exists. Apps that want to handle `[E008]` specifically can add the branch above.

**Removed: `Sdk.setDebugLogging(boolean)`**

This method has been removed. Use `SdkConfig.debugLogging(true)` at initialization time for pre-connect verbose logging, or `sdk.setDeviceDebugMode(true)` after connecting for runtime device-side debug activation.

---

## 26.2.9

**AXL ECU USB device support**

The SDK now auto-detects the AXLSYSTEMS AXLECU hardware (VID `0x061F` / PID `0x3D38`) over USB. No app changes required — `connect()` identifies it the same way as an AXL Flat, and the device appears as `"AXLSYSTEMS AXLECU"` in connection logs and `DeviceInfo`.

**Device config is now fetched separately from the connection handshake.**

`onDeviceConfigLoaded()` still fires after every successful `onConnected()` — the timing from the app's perspective is unchanged. Internally the SDK now issues a separate `device_config` command to fetch the config rather than bundling it in `ack_connection_sync`.

---

## 26.2.8

**New APIs: `releasePort()` and `getDeviceConfig()`**

`sdk.releasePort()` closes the USB port unconditionally — call it from `Activity.onStop()` when `isFinishing()=true` after `disconnectBlocking()`. This prevents the port's lingering `UsbDeviceConnection` from racing with a fresh launch of the same app (or any other app sharing the device), which previously caused `ack_connection_sync` to time out silently.

`sdk.getDeviceConfig()` fetches the device's current hardware configuration on demand, firing `onDeviceConfigLoaded(config)`. Use it from the Settings gear icon to populate the dialog with live device values without requiring a reconnect.

---

## 26.2.7

**New APIs: `disconnectBlocking()` and `DeviceInfo.getBuildVersion()`**

`sdk.disconnectBlocking()` runs the disconnect handshake synchronously on the calling thread — required from `onStop(isFinishing=true)` and `onTaskRemoved()` where the Android process may be killed before an async disconnect completes.

`deviceInfo.getBuildVersion()` returns the firmware version string (e.g. `"26.2.3"`) from `ack_connection_sync`. Returns an empty string on hardware that pre-dates this field. Use it to log the device firmware version or gate firmware-dependent behavior:

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    Log.i("AXL", "firmware: ${deviceInfo.getBuildVersion()}")
}
```

---

## 26.2.6

**New: `sdk.setTargetUsbDevice(device)`** — pins the SDK to a specific USB port for the next `connect()`. Call from the `ACTION_USB_DEVICE_ATTACHED` intent with the `UsbDevice` the OS delivers. On hosts with multiple USB ports this ensures the correct port is used instead of the first serial device found.

---

## 26.2.4

**Min SDK lowered to API 21 (Android 5.0)**

The SDK now supports a wider range of Android POS and retail devices. Previously API 26 (Android 8.0) was required.

---

## 26.2.3

**Module temperature reporting**

RFID module temperature is now delivered via `onModuleTemperatureReceived(tempCelsius)` once per tag batch. Only fires on firmware 26.2.3 or later; older hardware never calls this callback.

---

## 26.2.0

**Module ID and device capabilities**

`onDeviceIdentified()` now includes `deviceInfo.moduleId` (e.g. `"AXLF2"`). Use `DeviceInfo.hasCapability(moduleId, DeviceInfo.CAP_*)` to gate UI elements (WiFi section, output_mode picker) based on the actual connected device.

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    sectionWifi.isVisible = DeviceInfo.hasCapability(deviceInfo.moduleId, DeviceInfo.CAP_WIFI)
}
```

---

## 26.1.x

- **Barcode support** — `startBarcodeReading()`, `onBarcodeTagDetected()`
- **Typed device config** — `RfidDeviceConfig.Builder` replaces raw JSON payload construction
- **Cold-boot reliability** — automatic retry covers PAX L1400 USB cold-boot (~30 s); configurable via `SdkConfig.Builder().connectRetries(n)`
- **Safe app close** — `disconnectBlocking()` for `onTaskRemoved()` / `releasePort()` for clean USB hand-off to other apps
- **Multi-port hosts** — `setTargetUsbDevice(device)` pins the SDK to the correct USB port when multiple serial devices are connected
