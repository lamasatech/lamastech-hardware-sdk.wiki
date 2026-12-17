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

---

```kotlin
suspend fun removeUnusedSharedLibraries(): SharedLibraryCleanupResult
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* Regular cleanup: uninstalls old, unused versions of shared libraries, such as those left behind by Chrome/WebView updates. App caches are **not** touched, and Android refuses to remove versions still in use. Requires root.

The result has `success`, `removed`, `kept`, `freedBytes`, `freePercentAfter`, `durationMs` and `error`.

---

```kotlin
suspend fun getTotalCacheBytes(): Long?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* Total size of all apps' caches in bytes, or `null` if it can't be measured. Use it to decide whether `trimCaches()` is worth it (e.g. only when caches are over 500 MB). Requires root.

---

```kotlin
suspend fun trimCaches(): TrimCachesResult
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* Emergency cleanup only: clears the caches of **all** apps and removes unused Chrome/WebView library copies. App data is never touched. It can take several minutes, and your app decides when to call it (e.g. when free space is below 15%). Requires root.

The result has `success`, `freedBytes`, `freeBytesBefore`, `freeBytesAfter`, `freePercentAfter`, `durationMs` and `error`.
