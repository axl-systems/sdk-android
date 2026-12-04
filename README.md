# AXL RFID SDK for Android

**Version 26.3.1** · Android 7.0+ (API 24) · Java 11+

The AXL SDK connects Android POS applications to AXL RFID readers over USB or Bluetooth LE. It handles transport framing, connection handshakes, command timeouts, retries, and event delivery — the app only deals with high-level calls and listener callbacks.

---

## Quick Start

```kotlin
// 1. Obtain the singleton
val sdk = Sdk.getInstance()

// 2. Initialize once (Activity.onCreate)
sdk.initialize(context)
sdk.setListener(this)   // register SdkListener before connect()

// 3. Connect (fires onConnected on success)
sdk.connect()

// 4. Scan
sdk.startReading()      // → onTagDetected(epc) for every RFID tag
sdk.pauseReading()
sdk.stopReading(epcs)

// 5. Checkout
sdk.checkoutCompleted("#TX001", epcs)   // → onCheckoutConfirmed(txNo)

// 6. Disconnect
sdk.disconnect()
```

---

## Supported Devices

| Module ID | Device | Read power range | RFID | Barcode | WiFi | EPC→UPC config | network_status |
|-----------|--------|-----------------|------|---------|------|----------------|----------------|
| `AXLF1`   | AXL FLAT (AE10A001) | 0–2400 (1/100 dBm) | ✓ | ✓ | — | — | — |
| `AXLF2`   | AXL FLAT (AE10A001, flat-lite firmware) | 0–28 dBm | ✓ | ✓ | ✓ | — | ✓ |
| `AXLF3`   | AXL FLAT (AE10A001, flat-lite firmware + EPC→UPC) | 0–28 dBm | ✓ | ✓ | ✓ | ✓ | ✓ |
| `AXLB1`   | AXL BIN (AE09A007) | 0–2400 (1/100 dBm) | ✓ | — | — | — | — |

The module ID is reported in `onDeviceIdentified(DeviceInfo)` after every successful connect.

> **Antenna power units differ by device family.** AXLF1 and AXLB1 accept power in 1/100 dBm (e.g. `2400` = 24.00 dBm). AXLF2 and AXLF3 accept direct dBm (e.g. `28` = 28 dBm). Sending an AXLF1-scale value to an AXLF2/AXLF3 device (or vice-versa) will result in incorrect RF power output.

---

## Transport

| Transport | Use case |
|-----------|----------|
| USB (default) | POS terminal — full read/checkout/config access |
| Bluetooth LE | Secondary tablet — config updates only when USB host is active |

---

## Setup

Copy `axlsdk.aar` into `app/libs/` and declare the dependency:

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(files("libs/axlsdk.aar"))
    implementation("com.github.mik3y:usb-serial-for-android:3.9.0")
}
```

Add to `settings.gradle.kts`:

```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
}
```

---

## Documentation

| File | Contents |
|------|----------|
| [`RFIDSDK_INTEGRATION.md`](RFIDSDK_INTEGRATION.md) | Full integration guide — setup, all API methods, error codes, diagnostics |
| [`AXL_SDK_FEATURES.md`](AXL_SDK_FEATURES.md) | Feature matrix by device module |
| [`CHANGELOG.md`](CHANGELOG.md) | Full internal changelog |
| [`CHANGELOG.PUBLIC.md`](CHANGELOG.PUBLIC.md) | Partner-facing release notes |
| [`TESTING_GUIDE.md`](TESTING_GUIDE.md) | Manual test cases |

---

## Key APIs

| Method | Description |
|--------|-------------|
| `connect()` | Open transport + run connection_sync handshake |
| `startReading()` | Begin RFID scanning |
| `pauseReading()` | Pause scanning (device stays connected) |
| `stopReading(epcs)` | Stop scanning |
| `checkoutCompleted(txNo, epcs)` | Send checkout transaction (auto-batched) |
| `sendDeviceConfig(config)` | Push hardware settings |
| `getDeviceConfig()` | Fetch live device config |
| `getNetworkStatus()` | Fetch network/internet state (AXLF2 and later) |
| `getHealthInfo()` | Fetch CPU/temp/SD diagnostics |
| `getReadingStatus()` | Poll reader active/inactive |
| `disconnect()` | Graceful async disconnect |
| `disconnectBlocking()` | Synchronous disconnect (use in onTaskRemoved) |
| `releasePort()` | Release USB port on app close |
| `connectBle(mac)` | Switch to BLE and connect |
| `setTargetUsbDevice(device)` | Pin to specific USB port on multi-port hosts |
