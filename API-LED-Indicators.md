> Check `Model.isSupportLed` before calling LED methods.

---

```kotlin
fun toggleBlueLight(value: Int): Int
fun toggleRedLight(value: Int): Int
fun toggleWhiteLight(value: Int): Int
```

`toggleBlueLight`: **Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`  
`toggleRedLight`: **Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`  
`toggleWhiteLight`: **Supported on:** `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576` `RK3566`

Toggle individual LED lights. `1` = on, `0` = off.

---

```kotlin
fun turnOnGreenLight()
fun turnOnRedLight()
fun turnOnWhiteLight()
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Turn on a specific LED color.

---

```kotlin
fun turnOffLight()
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Turn off all LED lights.

---

```kotlin
fun turnOffRedGreenLight()
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Turn off red and green lights only.

---

```kotlin
fun isSupportBlue(): Boolean
fun isSupportRed(): Boolean
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Check if blue/red LED is supported by the device firmware.
