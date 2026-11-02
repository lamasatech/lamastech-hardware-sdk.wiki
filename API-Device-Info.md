```kotlin
fun getSerialNumber(): String
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Device serial number

---

```kotlin
fun getPropByName(prop: String?): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Read an Android system property and return it as an `Int`. Display properties such as `persist.sys.edpmax` fall back to a default when they are not set; other properties fall back to `0`. Throws if the value cannot be read as an `Int`.
