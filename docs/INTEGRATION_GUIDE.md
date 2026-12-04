# AXL SDK - POS Integration Guide

SDK version: **26.3.1**

---

## Table of Contents

1. [Setup](#1-setup)
2. [Initialization](#2-initialization)
3. [Connecting via USB](#3-connecting-via-usb)
4. [Implementing SdkListener](#4-implementing-sdklistener)
5. [Device Config Loaded on Connect](#5-device-config-loaded-on-connect)
6. [Scanning](#6-scanning)
7. [Checkout](#7-checkout)
8. [Updating Device Config](#8-updating-device-config)
9. [Health & Status](#9-health--status)
10. [Disconnecting](#10-disconnecting)
11. [SDK Modes](#11-sdk-modes)
12. [Error Codes](#12-error-codes)
13. [USB Auto-Launch](#13-usb-auto-launch)
14. [Production Diagnostics](#14-production-diagnostics)
15. [Settings Apply Rules](#15-settings-apply-rules)
16. [AXLF2 Device Features](#16-axlf2-device-features)
17. [AXLF3 Device Features](#17-axlf3-device-features)

---

## 1. Setup

### Add the AAR

Copy `axlsdk.aar` into `app/libs/`.

> The SDK depends on `usb-serial-for-android` hosted on JitPack. Add the repository and declare both dependencies as shown below.

**Kotlin DSL**

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}

// app/build.gradle.kts
dependencies {
    implementation(files("libs/axlsdk.aar"))
    implementation("com.github.mik3y:usb-serial-for-android:3.9.0")
}
```

**Groovy DSL**

```groovy
// build.gradle (project-level)
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}

// app/build.gradle
dependencies {
    implementation files('libs/axlsdk.aar')
    implementation 'com.github.mik3y:usb-serial-for-android:3.9.0'
}
```

### AndroidManifest.xml

```xml
<uses-feature android:name="android.hardware.usb.host" android:required="false" />

<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" />
    </intent-filter>
    <meta-data
        android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
        android:resource="@xml/device_filter" />
</activity>
```

`res/xml/device_filter.xml` (Serial Adapter Filter - default VID/PID):

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <usb-device vendor-id="1155" product-id="22336" />
</resources>
```

> Update `vendor-id` and `product-id` values to match the AXL device variant you are integrating. Refer to the device integration guide for the correct values.

---

## 2. Initialization

Call `initialize()` once before any other SDK method. `Activity.onCreate()` is the typical place.

```kotlin
val sdk = Sdk.getInstance()
sdk.initialize(context)     // uses sensible defaults
sdk.setListener(this)       // register before connect()
```

### Custom SdkConfig

```kotlin
val config = SdkConfig.Builder()
    .baudRate(115200)              // serial baud rate (default: 115200)
    .commandTimeoutMs(5000)        // ms to wait for device ACK (default: 5000)
    .debugLogging(false)           // true = verbose raw-JSON logs
    .checkoutBatchSize(20)         // EPCs per checkout_complete batch (default: 20)
    .build()

sdk.initialize(context, config)
```

| Option | Default | Notes |
|---|---|---|
| `baudRate` | `115200` | Must match AXL device firmware |
| `commandTimeoutMs` | `5000` | ms before `E003 COMMAND_TIMEOUT` |
| `debugLogging` | `false` | Enable in development; disable in production |
| `checkoutBatchSize` | `20` | EPCs per `checkout_complete`; |

> `initialize()` is idempotent - duplicate calls are silently ignored.

---

## 3. Connecting via USB

```kotlin
sdk.connect()
```

The SDK opens the transport, performs a connection handshake with the device, fetches the current device configuration, then fires `onConnected()` on success or `onError()` on failure.

> **POS cold-boot:** Some POS hardware cold-boots the RFID device on USB connect. `connect()` transparently retries to cover the boot window — the user never needs to unplug and replug the cable.

> **ack_connection_sync change (SDK 26.2.9+):** The handshake response no longer includes `config_data`. Device configuration is now fetched automatically via a separate `device_config` / `ack_device_config` exchange immediately after the handshake. `onDeviceConfigLoaded()` still fires after `onConnected()` — the timing is unchanged from the app's perspective.

After `onConnected()` the SDK also fires, in order:
- `onDeviceIdentified(DeviceInfo)` — device name, SKU, type, firmware build
- `onDeviceConfigLoaded(JSONObject)` — device's current hardware configuration (from the auto-fetched `device_config`)

```kotlin
override fun onConnected() {
    // USB full access - read, checkout, and config all available
}

override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    val sku   = deviceInfo.sku           // e.g. "A120IAB"
    val type  = deviceInfo.deviceType    // e.g. "AXL_FLAT" (internal type code)
    val build = deviceInfo.buildVersion  // e.g. "26.2.3"; empty string on older hardware

    // For a human-readable USB label use sdk.getConnectedDeviceName() — this returns
    // the iProduct descriptor string from the USB hardware (e.g. "AXL Flat RFID Reader").
    // Fall back to deviceType when the USB name is unavailable.
    val usbLabel = sdk.getConnectedDeviceName()?.takeIf { it.isNotBlank() } ?: type
}

override fun onDeviceConfigLoaded(config: JSONObject) {
    // Pre-populate settings UI with live device values
    val region = config.optString("region")
    val ssid   = config.optJSONObject("network_settings")
                       ?.optJSONObject("wifi")?.optString("ssid")
}
```

---

## 4. Implementing SdkListener

Register with `sdk.setListener(listener)`. All callbacks are delivered on the **main (UI) thread**.

```kotlin
class MainActivity : AppCompatActivity(), SdkListener {

    // ── Connection ────────────────────────────────────────────────────────────

    override fun onConnected() { /* transport ready - safe to call commands */ }

    override fun onDisconnected() { /* transport dropped or disconnect() called */ }

    override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
        // deviceInfo.deviceName  — human-readable name (falls back to deviceType if absent)
        // deviceInfo.deviceType  — internal type code, e.g. "AXL_FLAT"
        // deviceInfo.sku         — SKU string, e.g. "A120IAB"
        // deviceInfo.buildVersion — firmware build, e.g. "26.2.3"; empty on older hardware
    }

    override fun onDeviceConfigLoaded(config: JSONObject) {
        // Device's current hardware config - use to pre-populate Settings dialog
    }

    // ── RFID ──────────────────────────────────────────────────────────────────

    override fun onTagDetected(epc: String) {
        // Called many times per second during active scanning
    }

    override fun onModuleTemperatureReceived(tempCelsius: Int) {
        // Optional — fires once per tag_detected batch when firmware reports module_temp.
        // Firmware >= 26.2.3 includes this field. Old hardware never invokes this callback.
    }

    override fun onCommandAcknowledged(cmd: String) {
        // cmd = "read_start" | "read_pause" | "read_stop" | "checkout_complete" | etc.
    }

    override fun onReadingPaused() { /* device acknowledged pauseReading() */ }

    override fun onReadingStopped() { /* device acknowledged stopReading() */ }

    override fun onCheckoutConfirmed(transactionNo: String) {
        // All checkout batches ACK'd - transaction complete
    }

    override fun onConfigUpdated() { /* device acknowledged sendDeviceConfig() */ }

    override fun onReaderStatusReceived(isActive: Boolean) { /* response to getReadingStatus() */ }

    override fun onHealthInfoReceived(data: JSONObject) {
        val temp = data.optInt("module_temperature", -1)
    }

    override fun onNetworkStatusReceived(status: JSONObject) {
        // AXLF2 and later — response to sdk.getNetworkStatus()
        val lan    = status.optBoolean("lan", false)
        val wifi   = status.optJSONObject("wifi")
        val ip     = status.optString("ip", "")
        val online = status.optBoolean("internet", false)
    }

    override fun onDeviceLogReceived(level: String, message: String, timestamp: String) {
        // Real-time log from device firmware
    }

    // ── Barcode ──────────────────────────────────────────────────────────────â”€

    override fun onBarcodeTagDetected(data: String) { /* scanned barcode string */ }

    override fun onBarcodeReadingStopped() { }

    // ── Errors ────────────────────────────────────────────────────────────────

    override fun onError(error: String) {
        // Always starts with [Exxx], e.g. "[E003] COMMAND_TIMEOUT: ..."
    }
}
```

All methods except `onConnected`, `onDisconnected`, `onCommandAcknowledged`, `onTagDetected`, and `onError` have default no-op implementations - override only what you need.

---

## 5. Device Config Loaded on Connect

On every successful connection the SDK fires `onDeviceConfigLoaded(JSONObject)` shortly after `onConnected()`. The config is fetched via an automatic `device_config` / `ack_device_config` exchange that follows the `connection_sync` handshake — it is no longer bundled inside `ack_connection_sync` . Use this to pre-populate your Settings dialog so the operator always sees the actual device state.

You can also fetch fresh config at any time with:
```kotlin
sdk.getDeviceConfig()   // → fires onDeviceConfigLoaded(JSONObject)
```

Example config JSON:
```json
{
  "region": "NA",
  "protocol": "GEN2",
  "read_on_frequency": 500,
  "read_off_frequency": 500,
  "antenna": {
    "count": 4,
    "items": [
      {"id": 1, "active": true,  "read_power": 2400, "write_power": 0},
      {"id": 2, "active": false, "read_power": 2400, "write_power": 0},
      {"id": 3, "active": false, "read_power": 2400, "write_power": 0},
      {"id": 4, "active": false, "read_power": 2400, "write_power": 0}
    ]
  },
  "network_settings": {
    "lan": false,
    "wifi": {"ssid": "MyNetwork", "password": "secret", "security": "WPA2", "status": true}
  },
  "hop_time": 200,
  "hop_frequency": [915250]
}
```

Use this to pre-populate your Settings dialog so the operator always sees the actual device state - not cached/default values.

---

## 6. Scanning

```kotlin
sdk.startReading()            // â†’ onCommandAcknowledged("read_start") + onTagDetected() stream
sdk.pauseReading()            // â†’ onCommandAcknowledged("read_pause") + onReadingPaused()
sdk.stopReading(collectedEpcs) // â†’ onCommandAcknowledged("read_stop") + onReadingStopped()
```

`onTagDetected(epc)` fires for every EPC detected. It can fire hundreds of times per second. Deduplicate in your own layer:

```kotlin
override fun onTagDetected(epc: String) {
    if (scannedEpcs.add(epc)) {   // LinkedHashSet for ordered dedup
        // process new tag
    }
}
```

---

## 7. Checkout

Call after the operator confirms the transaction. The SDK automatically batches the EPC list and sends multiple `checkout_complete` commands sequentially if needed.

```kotlin
sdk.checkoutCompleted(transactionNo = "#TX847263", epcs = collectedEpcs)
// â†’ onCommandAcknowledged("checkout_complete") fires per batch
// â†’ onCheckoutConfirmed("#TX847263") fires once after ALL batches complete
```

**Batching** protects the device from memory pressure on large reads. The default batch size is **20 EPCs per command** (configurable via `SdkConfig.Builder().checkoutBatchSize(n)`).

Example - 45 EPCs, batch size 20:
```
Batch 1/3 → onCommandAcknowledged("checkout_complete") ✓
Batch 2/3 → onCommandAcknowledged("checkout_complete") ✓
Batch 3/3 → onCommandAcknowledged("checkout_complete") ✓
â†’ onCheckoutConfirmed("#TX847263")  â† fires once
```

If any batch times out, `onError(E003)` fires and remaining batches are cancelled.

Validation:
- `transactionNo` must be non-null and non-empty â†’ `onError(E007)` otherwise
- `epcs` must be non-empty â†’ `onError(E007)` otherwise

---

## 8. Updating Device Config

Push hardware settings to the device at runtime.

```kotlin
val config = RfidDeviceConfig.Builder()
    .region("ID")                        // RFID region code
    .protocol("GEN2")
    .antenna(1, true,  2400)             // 24.00 dBm (AXLF1/AXLB1: use MAX_READ_POWER_AXLF1)
    .antenna(2, false, 2400)
    .antenna(3, false, 2400)
    .antenna(4, false, 2400)
    .readOnFrequency(500)                // ms; accepted: 0, 500, 1000
    .readOffFrequency(500)
    .hopTime(200)
    .hopFrequencyKhz("915250")
    .networkWifi("MySSID", "WPA2", "password")   // or .networkLan()
    .build()

sdk.sendDeviceConfig(config)
// â†’ fires onConfigUpdated() on success
```

#### Antenna power ranges

`read_power` uses different units depending on the device family:

| Device | Unit | Range | SDK constant |
|--------|------|-------|--------------|
| AXLF1 | 1/100 dBm | 0–2400 | `RfidDeviceConfig.MAX_READ_POWER_AXLF1` |
| AXLB1 | 1/100 dBm | 0–2400 | `RfidDeviceConfig.MAX_READ_POWER_AXLB1` |
| AXLF2 | dBm (direct) | 0–28 | `RfidDeviceConfig.MAX_READ_POWER_AXLF2` |
| AXLF3 | dBm (direct) | 0–28 | `RfidDeviceConfig.MAX_READ_POWER_AXLF3` |

```kotlin
// AXLF2 / AXLF3 — power in direct dBm, range 0–28
val config = RfidDeviceConfig.Builder()
    .region("ID")
    .antenna(1, true, 28)       // 28 dBm (use MAX_READ_POWER_AXLF2 or MAX_READ_POWER_AXLF3)
    .networkWifi("MySSID", "WPA2", "password")
    .build()
```

> Gate the power value on `deviceInfo.moduleId` from `onDeviceIdentified()` — sending an AXLF1-scale value to AXLF2 (or vice-versa) produces incorrect RF output.

### Network options

```kotlin
// LAN
.networkLan()

// WiFi
.networkWifi(
    ssid     = "MyNetwork",
    security = "WPA2",        // "WPA2", "WPA3", "None", or ""
    password = "secret"
)
```

When `network_settings.wifi.status = true` and `lan = false` â†’ device uses WiFi.  
When `lan = true` â†’ device uses LAN; WiFi is disabled.

### Region codes

`NA`, `IN`, `JP3`, `PRC`, `EU3`, `EU4`, `KR2`, `AU`, `NZ`, `IS`, `MY`, `ID`, `PH`, `TW`, `RU`, `SG`, `VN`, `TH`, `HK`, `open`

---

## 9. Health & Status

```kotlin
sdk.getHealthInfo()       // → onHealthInfoReceived(JSONObject)
sdk.getReadingStatus()    // → onReaderStatusReceived(Boolean)
sdk.getDeviceConfig()     // → onDeviceConfigLoaded(JSONObject)  — fetch live device config on demand
sdk.getNetworkStatus()    // → onNetworkStatusReceived(JSONObject) — AXLF2 and later
```

`onHealthInfoReceived` delivers:

| Field | Type | Notes |
|---|---|---|
| `module_temperature` | Int | RFID module temperature in °C — always present |
| `sd_total_mb` | Int | SD card total capacity in MB — new firmware only; absent on old hardware |
| `sd_used_mb` | Int | SD card used space in MB — new firmware only |
| `sd_free_mb` | Int | SD card free space in MB — new firmware only |

SD card fields are optional. Use `data.optInt("sd_total_mb", -1)` — a value of `-1` means the field was not present in the payload.

### Network Status (AXLF2 and later)

```kotlin
sdk.getNetworkStatus()   // → onNetworkStatusReceived(JSONObject)
```

`onNetworkStatusReceived` delivers:

| Field | Type | Notes |
|---|---|---|
| `lan` | Boolean | true when wired LAN is active |
| `wifi.connected` | Boolean | true when WiFi is connected |
| `wifi.ssid` | String | connected network name |
| `ip` | String | device IP address (empty when offline) |
| `internet` | Boolean | true when internet is reachable |

> Only call `getNetworkStatus()` on AXLF2 and later devices. Gate on `DeviceInfo.hasCapability(deviceInfo.moduleId, DeviceInfo.CAP_WIFI)` from `onDeviceIdentified()`.

---

## 10. Disconnecting

### Normal disconnect (user-initiated)

```kotlin
sdk.disconnect()
```

Asynchronous — submits work to an internal executor and returns immediately. `onDisconnected()` fires on the main thread when complete. If the device is unreachable the disconnect still proceeds. Use this for all normal flows (button tap, settings change, etc.).

> **Disconnect while scanning:** if `disconnect()` is called when the reader is active (mode=SCANNING), the SDK automatically stops the reader before disconnecting. No app-side change is needed — the SDK handles it.

### App close / swipe from recents — `disconnectBlocking()`

`Activity.onDestroy()` is not guaranteed to run when the user swipes the app from the recents screen — Android can kill the process first. Use a `Service` with `android:stopWithTask="false"` to receive `onTaskRemoved()` reliably, and call `disconnectBlocking()` inside it:

```kotlin
// SdkCleanupService.kt
class SdkCleanupService : Service() {

    override fun onBind(intent: Intent?): IBinder? = null
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int) = START_NOT_STICKY

    override fun onTaskRemoved(rootIntent: Intent?) {
        // disconnectBlocking() runs disconnect_sync on THIS thread — no executor.
        // onTaskRemoved() does not return until the USB write completes, so the
        // process stays alive long enough for the firmware to receive the command.
        try { Sdk.getInstance().disconnectBlocking() } catch (e: Exception) { }
        stopSelf()
        super.onTaskRemoved(rootIntent)
    }
}
```

Register in `AndroidManifest.xml`:

```xml
<service
    android:name=".SdkCleanupService"
    android:exported="false"
    android:stopWithTask="false" />
```

Arm / disarm the service from your `SdkListener`:

```kotlin
override fun onConnected() {
    startService(Intent(this, SdkCleanupService::class.java))   // arm
}

override fun onDisconnected() {
    stopService(Intent(this, SdkCleanupService::class.java))    // disarm — already disconnected
}
```

> **Why `disconnectBlocking()` and not `disconnect()` + sleep?**
> `disconnect()` is asynchronous — Android kills the process after `onTaskRemoved()` returns before the async work runs. `disconnectBlocking()` runs the full disconnect sequence synchronously on the calling thread and cannot return until the writes complete. Does not fire `SdkListener` callbacks.

> **Why `onStop(isFinishing=true)` and not `onDestroy()`?**
> `onStop()` runs while the USB port is guaranteed open. By the time `onDestroy()` runs, Android may have already released the USB port at the kernel level, making writes silently fail. `isFinishing` is `false` on a Home press so scanning is not interrupted by normal backgrounding — only swipe-from-recents and Back trigger the disconnect.

> **Why the `SdkCleanupService` on top of `onStop()`?**
> On some OEM devices `onStop()` does not receive `isFinishing=true` on task removal. `SdkCleanupService.onTaskRemoved()` provides a second guarantee via a path that is independent of Activity lifecycle.

### releasePort()

Call `sdk.releasePort()` after `disconnectBlocking()` in `onStop()`:

```kotlin
override fun onStop() {
    super.onStop()
    if (isFinishing) {
        sdk.takeIf { it.isConnected }?.disconnectBlocking()
        sdk.releasePort()
    }
}
```

The SDK intentionally keeps the USB port open between same-session reconnects to avoid a settle delay on each reconnect. Without an explicit `releasePort()` call when the app closes, another app opening afterward may get a `COMMAND_TIMEOUT` on connect. ---

## 11. SDK Modes

Query with `sdk.currentMode` at any time.

| Mode | Meaning |
|---|---|
| `IDLE` | Initialized, not connected |
| `CONNECTED` | Transport open, handshake complete - ready for commands |
| `SCANNING` | `startReading()` sent, device streaming EPCs |
| `PAUSED` | `pauseReading()` sent, device connected but not streaming |
| `CHECKOUT_PENDING` | `checkoutCompleted()` sent, waiting for all batch ACKs |
| `DISCONNECTED` | Session cleanly closed |

---

## 12. Error Codes

All errors arrive via `onError(String error)`. The string always starts with `[Exxx]`.

| Code | Name | Cause |
|---|---|---|
| `E001` | `DEVICE_NOT_CONNECTED` | Command called before `connect()` succeeds |
| `E002` | `USB_PERMISSION_DENIED` | User denied the USB permission dialog |
| `E003` | `COMMAND_TIMEOUT` | Device did not ACK within `commandTimeoutMs` |
| `E004` | `INVALID_JSON` | Device sent a message that is not valid JSON |
| `E005` | `UNSUPPORTED_COMMAND` | Device sent an unrecognized `cmd` value |
| `E006` | `SDK_NOT_INITIALIZED` | `initialize()` was never called |
| `E007` | `INVALID_PAYLOAD` | Required field missing (e.g. empty EPC list) |
| `E008` | `DEVICE_ERROR` | Device reported a hardware-level error (e.g. RF module failure) — transient, scanning typically continues |

---

## 13. USB Auto-Launch

With the manifest setup from Â§1, Android automatically launches the POS app when the AXL device is plugged in via USB. The `USB_DEVICE_ATTACHED` intent is delivered to `MainActivity` and a USB permission dialog is shown automatically.

To check current connection state on resume:

```kotlin
override fun onResume() {
    super.onResume()
    if (!sdk.isConnected) {
        sdk.connect()
    }
}
```

---

## 14. Production Diagnostics

The SDK has a built-in logging system with three channels. Understanding which channel is useful when lets you diagnose issues without physical access to the device.

> **Imports** — `Logger` is an ambiguous name (Android Studio will also suggest `java.util.logging.Logger`). Always use the SDK's class explicitly:
> ```kotlin
> import com.axlsystem.axlsdk.util.Logger
> import com.axlsystem.axlsdk.util.LogLevel   // needed for LogLevel.WARN in Pattern 2
> ```

### How SDK logs work

| Channel | What it does | Available in production? |
|---|---|---|
| **Logcat** (`adb logcat`) | All SDK logs tagged `Sdk/<Component>` | No — requires USB + ADB |
| **In-memory ring buffer** | Last 200 log entries, survives while process is alive | Yes |
| **LogListener callback** | Real-time event hook — forward logs anywhere you want | Yes, if wired up |
| **`onDeviceLogReceived`** | Firmware-side events (USB RX, RFID batch, ALERT, ERROR) | Yes, if wired up |

By default, only `INFO`, `WARN`, and `ERROR` entries are captured. `DEBUG` and `VERBOSE` (including raw JSON frames) are suppressed unless debug mode is enabled.

### Pattern 1 — Dump on error (minimal effort)

Wire this up in production and you automatically capture the last 200 SDK events leading up to any failure:

```kotlin
override fun onError(errorMessage: String) {
    val report = Logger.getDiagnosticReport()
    // Write to a file, upload to your support server, or send via email
    writeToSupportFile(report)
}
```

`getDiagnosticReport()` returns a formatted, human-readable string with timestamps, thread names, severity levels, and full exception stack traces. No tooling needed — paste it into a support ticket.

### Pattern 2 — Forward WARN/ERROR to a file (recommended for production)

```kotlin
// In Application.onCreate() or Activity.onCreate(), before sdk.connect()
Logger.setLogListener { entry ->
    if (entry.level.priority >= LogLevel.WARN.priority) {
        appendToSupportLog(entry.toString())   // your own file-write helper
    }
}

// In Activity.onDestroy()
Logger.clearLogListener()
```

This writes only warnings and errors continuously, keeping the file small. When a store calls support, they use a "Send Logs" button or ADB pull to retrieve the file.

### Pattern 3 — Full verbose logging during a support session

If a store is having intermittent issues and you need deep visibility remotely:

```kotlin
Logger.setDebugEnabled(true)   // enables VERBOSE + DEBUG + raw JSON frames
```

Toggle this via a hidden settings flag, a remote config value, or a support-mode screen. Disable it after the session — verbose logging generates significant output.

### Device-side events via `onDeviceLogReceived`

The device firmware pushes its own log events upstream. These are separate from SDK-internal logs and cover things the SDK itself cannot see (USB receive chunks, firmware alerts, RFID batch summaries):

```kotlin
override fun onDeviceLogReceived(level: String, message: String, timestamp: String) {
    // level: "USB_RX", "RFID", "ALERT", "ERROR"
    appendToSupportLog("DEVICE [$level] $message")
}
```

### Summary — what to ship in a production integration

```kotlin
// 1. Dump on any SDK error
override fun onError(errorMessage: String) {
    val report = Logger.getDiagnosticReport()
    writeToSupportFile(report)
}

// 2. Forward warnings to a rolling log file
Logger.setLogListener { entry ->
    if (entry.level.priority >= LogLevel.WARN.priority) {
        appendToSupportLog(entry.toString())
    }
}

// 3. Capture device-side events
override fun onDeviceLogReceived(level: String, message: String, timestamp: String) {
    appendToSupportLog("DEVICE [$level] $message")
}
```

With these three in place, any field failure produces a file you can retrieve without physical access to the device.

---

## 15. Settings Apply Rules

| Setting | How to apply | Transport |
|---|---|---|
| **Baudrate** | `sdk.reconfigure(newConfig)` then `sdk.connect()` - cannot change on live connection | USB only |
| **Region, Protocol, Antennas, Read Power** | `sdk.sendDeviceConfig(config)` - safe while `CONNECTED` or `PAUSED` | USB |
| **WiFi / LAN** | Included in `sendDeviceConfig(config)` via `.networkWifi()` or `.networkLan()` | USB |
| **output_mode / output_format** | Set via `.outputMode(n)` / `.outputFormat(n)` in `RfidDeviceConfig.Builder` — **AXLF3 only** | USB |
| **usb_mode** | Set via `.usbMode(n)` in `RfidDeviceConfig.Builder` — **AXLF3 only** | USB |
| **clear_btn_delay** | Set via `.clearBtnDelay(ms)` in `RfidDeviceConfig.Builder` — **AXLF3 only** | USB |
| **Checkout Batch Size** | Set in `SdkConfig.Builder().checkoutBatchSize(n)` before `initialize()`, or via Settings dialog | SDK only |

> When `SCANNING` is active, defer `sendDeviceConfig()` until `stopReading()` completes.

---

## 16. AXLF2 Device Features

AXLF2 (module_id `"AXLF2"`) is a newer AXL_FLAT firmware variant with an expanded config set and live network reporting. All standard SDK operations work normally.

Detect the device:

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    if (DeviceInfo.hasCapability(deviceInfo.moduleId, DeviceInfo.CAP_WIFI)) {
        // AXLF2 and later — WiFi config and network_status are available
    }
}
```

### Sending AXLF2 config

AXLF2 uses **direct dBm** for antenna power (range 0–28). Do not use the 1/100 dBm scale from AXLF1/AXLB1.

```kotlin
val config = RfidDeviceConfig.Builder()
    .region("ID")
    .antenna(1, true, RfidDeviceConfig.MAX_READ_POWER_AXLF2)   // 28 dBm
    .networkWifi("MySSID", "WPA2", "password")
    .build()

sdk.sendDeviceConfig(config)
// → fires onConfigUpdated() on success
```

The SDK automatically selects the extended config format (`toFlatLiteJson`) and uses `TYPE_SYS` for the config command on AXLF2 devices — no special handling needed in app code.

### Live network status

```kotlin
sdk.getNetworkStatus()
// → fires onNetworkStatusReceived(status)

override fun onNetworkStatusReceived(status: JSONObject) {
    val lan      = status.optBoolean("lan", false)
    val internet = status.optBoolean("internet", false)
    val ip       = status.optString("ip", "")
    val wifi     = status.optJSONObject("wifi")
    val ssid     = wifi?.optString("ssid", "") ?: ""
}
```

Useful for showing a "Device Offline" banner or diagnosing network issues without needing physical access to the reader.

---

## 17. AXLF3 Device Features

AXLF3 (module_id `"AXLF3"`) includes everything AXLF2 supports plus EPC-to-UPC conversion configuration. These four fields are **AXLF3 only** and are absent from AXLF2.

Detect the device:

```kotlin
override fun onDeviceIdentified(deviceInfo: DeviceInfo) {
    val hasEpcUpc = DeviceInfo.hasCapability(deviceInfo.moduleId, DeviceInfo.CAP_EPC_UPC_CONFIG)
    // Show EPC→UPC settings UI only when hasEpcUpc == true
}
```

### output_mode — Tag output format

Controls what value the reader delivers on `tag_detected`.

| Value | Behaviour |
|---|---|
| `0` | Raw EPC string (default) |
| `1` | UPC barcode decoded and delivered automatically (UPC-POS) |
| `2` | UPC decode triggered per-read (UPC-Manual) |

### output_format — UPC encoding

Applies when `output_mode` is 1 or 2.

| Value | Encoding |
|---|---|
| `0` | UPC-A (12 digits) — default |
| `1` | GTIN-13 (13 digits) |
| `2` | GTIN-14 (14 digits) |

### usb_mode — USB interface

| Value | Mode |
|---|---|
| `0` | HID keyboard — tags typed directly into the host (default) |
| `1` | Serial CDC — tags delivered via SDK callbacks |

### clear_btn_delay — Clear-button long-press duration

Long-press delay in milliseconds before the clear button action fires. Default: `3000`.

### Sending AXLF3 config

```kotlin
val config = RfidDeviceConfig.Builder()
    .outputMode(1)         // AXLF3 only — 0=EPC, 1=UPC-POS, 2=UPC-Manual
    .outputFormat(0)       // AXLF3 only — 0=UPC-A, 1=GTIN-13, 2=GTIN-14
    .usbMode(1)            // AXLF3 only — 0=HID, 1=Serial
    .clearBtnDelay(3000)   // AXLF3 only — ms
    .region("ID")
    .antenna(1, true, RfidDeviceConfig.MAX_READ_POWER_AXLF3)   // 28 dBm
    .networkWifi("MySSID", "WPA2", "password")
    .build()

sdk.sendDeviceConfig(config)
// → fires onConfigUpdated() on success
```

The SDK uses `toFlatLiteJson()` and `TYPE_SYS` for AXLF3, identical to AXLF2. No special handling is needed in app code beyond gating the AXLF3-only fields.

