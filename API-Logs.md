```kotlin
fun pullSystemLogs(filePath: String): Int
```
Capture the device's system logcat (point-in-time) and write it to `filePath`. Returns `0` on success, refer to error code otherwise.

| Parameter | Description |
|:--|:--|
| filePath | File path to save the captured log to |
