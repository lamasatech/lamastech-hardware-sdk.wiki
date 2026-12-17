`SerialManager` reads RFID cards and QR/barcode payloads over the device's serial ports. It exposes three independent access patterns — a one-shot suspend read, a continuous `Flow`, and a callback — for RFID and QR separately, so you can pick whichever fits a given screen.

---

```kotlin
class SerialManager(context: Context? = null)
```
Create one `SerialManager` per screen/session that needs scanning. Passing `context` (typically the ApplicationContext).

Port and baud rate are auto-detected from the port the running device model declares (see [Supported Devices](Supported-Devices#rfid-and-qr-serial-ports) on the Supported Devices page for which models declare which). If a model doesn't declare that capability and no config was given, the corresponding read/flow/callback simply never produces a value — **it does not throw**.

---

```kotlin
data class SerialPortConfig(val path: String, val baudRate: Int)
```
Pass as the `config` parameter on any of the methods below to force a specific port/baud instead of auto-detecting it, e.g. `SerialPortConfig("/dev/ttyS3", 115200)`. Port selection is a per-call parameter, not something fixed once at construction — passing a different `config` to the next call is all that's needed to switch ports; there's no need to recreate `SerialManager` for that.

---

```kotlin
suspend fun readRfid(config: SerialPortConfig? = null, timeoutMs: Long = 10_000): String?
suspend fun readQr(config: SerialPortConfig? = null, timeoutMs: Long = 10_000): String?
```
Suspends for a single scan. Returns `null` if nothing arrives within `timeoutMs`.

```kotlin
lifecycleScope.launch {
    val uid = serialManager.readRfid()
    if (uid != null) {
        // card scanned
    }
}
```

> **📇 RFID UID format (read this before storing UIDs).** The returned value is the card's **full UID as an
> uppercase hex string** (e.g. `044C5331`, `536B652D020001`), most-significant-byte first. Convert it to
> decimal or any other format on your side if you need it, and store it as a **string**, not an integer.
>
> Serial readers report the UID byte-exact, so leading `00` bytes are preserved (`002AB3C4`). Some units
> use a **keyboard/ASCII reader that emits the UID as a decimal number** — that reader discards
> leading-zero bytes before the SDK sees them, so the same card can come back **without** its leading
> zeros (`2AB3C4`) on those units. Real UIDs are only 4 or 7 bytes, so if you need byte-exact matching
> across a mixed fleet, **left-pad the hex to 8 or 14 characters** on your side.

---

```kotlin
fun rfidFlow(config: SerialPortConfig? = null): SharedFlow<String>
fun qrFlow(config: SerialPortConfig? = null): SharedFlow<String>
```
Continuous stream of scans for as long as it's collected.

```kotlin
lifecycleScope.launch {
    serialManager.rfidFlow().collect { uid ->
        // new card scanned
    }
}
```

---

```kotlin
fun setRfidCallback(config: SerialPortConfig? = null, watchScope: CoroutineScope? = null, callback: ScanCallback?)
fun setQrCallback(config: SerialPortConfig? = null, watchScope: CoroutineScope? = null, callback: ScanCallback?)
```
Old-school listener: call `setRfidCallback`/`setQrCallback` to start observing, pass `callback = null` to stop and release it — same one-step shape `setOnClickListener(null)` has. Pass `watchScope` (e.g. `lifecycleScope`) to have the callback clear itself automatically once that scope completes, instead of having to clear it yourself.

```kotlin
serialManager.setRfidCallback(watchScope = lifecycleScope) { uid ->
    // new card scanned
}

// later, to stop observing manually (not needed if watchScope was passed):
serialManager.setRfidCallback(callback = null)
```

---

```kotlin
fun serialFlow(path: String, baudRate: Int): SharedFlow<String>
```
The generic counterpart to `rfidFlow`/`qrFlow` for an arbitrary serial device that isn't this model's declared RFID/QR port — e.g. a third peripheral, addressed directly by its path/baud.

---

## RFID details and number helpers

*From 0.3.0.*

```kotlin
suspend fun readRfidScan(config: SerialPortConfig? = null, timeoutMs: Long = 10_000): RfidScan?
fun rfidScanFlow(config: SerialPortConfig? = null): SharedFlow<RfidScan>
fun setRfidScanCallback(config: SerialPortConfig? = null, watchScope: CoroutineScope? = null, callback: RfidScanCallback?)
```
`readRfid()`, `rfidFlow()` and `setRfidCallback()` still return the card ID as a hex string. Each of these does the same read and returns an `RfidScan` with more detail:

```kotlin
val scan = serialManager.readRfidScan()
scan?.uid        // "41257ED5", the same string readRfid() returns
scan?.rawHex     // every byte the reader sent for this read
scan?.port       // "/dev/ttyS3"
```

**Number helpers.** The same card can be printed or stored as different numbers. `RfidNumber` converts the SDK's hex ID:

| Function | Example |
|:--|:--|
| `toDecimal(hex)` | `41257ED5` → `1092976341` |
| `toDecimal(hex, digits)` | `0A1B2C3D`, 10 → `0169552957` |
| `fromDecimal(decimal)` | `1092976341` → `41257ED5` |
| `reverseBytes(hex)` | `41257ED5` → `D57E2541` |
| `padBytes(hex, bytes)` | `2AB3C4`, 4 → `002AB3C4` |
| `toWiegand26(hex)` | `41257ED5` → facility 37, card 32469 (`037,32469`) |

**Held cards repeat.** Some readers send a held card about once a second, and each repeat is a separate scan. The SDK doesn't filter them; apps that count taps should ignore the same ID seen again within a short window.

---

## Recovery & health (advanced)

For building your own diagnostics screen or isolating a specific failure mode.

```kotlin
suspend fun serialRecovery(path: String): Boolean
suspend fun qrRecovery(config: SerialPortConfig? = null): Boolean
suspend fun rfidRecovery(config: SerialPortConfig? = null): Boolean

suspend fun checkPortHealth(path: String): Boolean
suspend fun checkQrHealth(config: SerialPortConfig? = null): Boolean
suspend fun checkRfidHealth(config: SerialPortConfig? = null): Boolean
```
`serialRecovery` and `checkPortHealth` take the path of any serial port, e.g. `"/dev/ttyS3"`. The QR and RFID versions use the model's declared port, or the `config` you pass. All of them return `false` if the `SerialManager` was created without a `Context`.

`serialRecovery`/`qrRecovery`/`rfidRecovery` escalate through the SDK's recovery ladder (evicting whatever else is holding the port, then progressively resetting the USB topology if the port itself has gone dark) until the port comes back healthy or every tier has been tried. `checkPortHealth`/`checkQrHealth`/`checkRfidHealth` report whether a port is healthy right now, without attempting any recovery. Both need `context` to have been supplied at construction; they return `false` without it.

---

```kotlin
fun stop()
```
Clears both callbacks, closes every reader that's been opened so far, and cancels this instance's internal scope — the only way this instance's work stops. Also available as `close()`, so `SerialManager(...).use { ... }` works.

---

## Quick Example

All three access patterns, side by side:

```kotlin
class ScannerExampleActivity : AppCompatActivity() {

    private val serialManager = SerialManager(context = this)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 1) Direct read — suspends until one scan arrives (or times out)
        lifecycleScope.launch {
            val uid = serialManager.readRfid()
            println("RFID once: $uid")
        }

        // 2) Continuous flow — keeps emitting every scan while collected
        lifecycleScope.launch {
            serialManager.rfidFlow().collect { uid ->
                println("RFID flow: $uid")
            }
        }

        // 3) Callback — clears itself once lifecycleScope completes
        serialManager.setRfidCallback(watchScope = lifecycleScope) { uid ->
            println("RFID callback: $uid")
        }

        // QR/barcode works exactly the same way:
        // serialManager.readQr(), serialManager.qrFlow(), serialManager.setQrCallback(...)
    }

    override fun onDestroy() {
        serialManager.stop() // clears callbacks and closes every open reader
        super.onDestroy()
    }
}
```

A complete working example is also in this repo's demo app: `ScannerActivity` (`:app` module, `com.lamasatech.samples` package), reachable from the "RFID / QR Sample" tile on the app's home screen. It exercises all three read patterns (one-shot, `Flow`, callback) for both RFID and QR, plus manual port/baud config.
