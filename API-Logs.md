```kotlin
fun pullSystemLogs(filePath: String): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Capture the device's system logcat (point-in-time) and write it to `filePath`. Returns `0` on success, refer to error code otherwise.

| Parameter | Description |
|:--|:--|
| filePath | File path to save the captured log to |
