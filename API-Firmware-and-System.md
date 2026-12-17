```kotlin
fun updateFirmware(filePath: String)
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Start an OTA firmware update.

| Parameter | Description |
|:--|:--|
| filePath | Path to the firmware update file |

---

```kotlin
fun setTimeZone(context: Context, zone: String): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set the device timezone (e.g. `"Asia/Riyadh"`).

---

```kotlin
fun getNtpServer(): String?
fun setNtpServer(url: String)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get or set the NTP server URL (e.g. `"pool.ntp.org"`).

---

```kotlin
fun setVolume(context: Context?, volume: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set the device volume, **0-100** on every model. Returns `0` on success, `-1` on failure.
