```kotlin
fun getIOPortStatus(port: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Read the status of a GPIO port.

---

```kotlin
fun getGpioDirection(gpioNumber: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the direction of a GPIO pin.

---

```kotlin
fun setGpioDirection(port: Int, direction: Int, value: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set GPIO direction and value.

---

```kotlin
fun setRelayIoMode(mode: Int, delay: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set relay I/O mode.

| Parameter | Description |
|:--|:--|
| mode | Relay mode |
| delay | Delay in seconds |

---

```kotlin
fun getRelayIoMode(): Int
fun setRelayIoValue(value: Int): Int
fun getRelayIoValue(): Int
```

`getRelayIoMode`: **Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`  
`setRelayIoValue`, `getRelayIoValue`: **Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get/set relay I/O state.

---

```kotlin
fun applyOpenRelay(mode: ModeOptions, delaySec: Int)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Open relay (e.g. unlock a door) for a duration.

| Parameter | Description |
|:--|:--|
| mode | `ModeOptions.MODE0_LOW`, `MODE0_HIGH`, `MODE1`, or `MODE2` |
| delaySec | Duration in seconds |

---

```kotlin
fun applyCloseRelay(mode: ModeOptions)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Close relay (e.g. lock a door).
