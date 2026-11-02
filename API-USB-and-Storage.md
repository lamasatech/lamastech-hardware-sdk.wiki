```kotlin
fun setUsbPower(value: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Control USB port power. `1` = on, `0` = off.

---

```kotlin
fun getSDCardPath(context: Context): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the SD card mount path.

---

```kotlin
fun setFanOnOff(isEnabled: Int)
```

**Supported on:** `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576` `RK3566`

Control the cooling fan. `1` = on, `0` = off.
