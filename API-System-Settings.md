Read and write Android system, secure and global settings. Privileged writes go through the Lamasa Enterprise Agent. Every setting is available in two forms:

- **Callback**: returns immediately and reports the outcome through a callback.
- **Blocking**: waits for the result. Call these from a background thread, never the main thread.

---

## Callback

```kotlin
// System settings
fun sysSettingPutInt(name: String?, value: Int, callback: (Result<Boolean>) -> Unit)
fun sysSettingPutLong(name: String?, value: Long, callback: (Result<Boolean>) -> Unit)
fun sysSettingPutFloat(name: String?, value: Float, callback: (Result<Boolean>) -> Unit)
fun sysSettingPutString(name: String?, value: String?, callback: (Result<Boolean>) -> Unit)
fun sysSettingGetInt(name: String?, callback: (Result<Int>) -> Unit)
fun sysSettingGetLong(name: String?, callback: (Result<Long>) -> Unit)
fun sysSettingGetFloat(name: String?, callback: (Result<Float>) -> Unit)
fun sysSettingGetString(name: String?, callback: (Result<String>) -> Unit)

// Secure settings
fun secureSettingPutInt(name: String?, value: Int, callback: (Result<Boolean>) -> Unit)
fun secureSettingPutLong(name: String?, value: Long, callback: (Result<Boolean>) -> Unit)
fun secureSettingPutFloat(name: String?, value: Float, callback: (Result<Boolean>) -> Unit)
fun secureSettingPutString(name: String?, value: String?, callback: (Result<Boolean>) -> Unit)
fun secureSettingGetInt(name: String?, callback: (Result<Int>) -> Unit)
fun secureSettingGetLong(name: String?, callback: (Result<Long>) -> Unit)
fun secureSettingGetFloat(name: String?, callback: (Result<Float>) -> Unit)
fun secureSettingGetString(name: String?, callback: (Result<String>) -> Unit)

// Global settings
fun globalSettingPutInt(name: String?, value: Int, callback: (Result<Boolean>) -> Unit)
fun globalSettingPutLong(name: String?, value: Long, callback: (Result<Boolean>) -> Unit)
fun globalSettingPutFloat(name: String?, value: Float, callback: (Result<Boolean>) -> Unit)
fun globalSettingPutString(name: String?, value: String?, callback: (Result<Boolean>) -> Unit)
fun globalSettingGetInt(name: String?, callback: (Result<Int>) -> Unit)
fun globalSettingGetLong(name: String?, callback: (Result<Long>) -> Unit)
fun globalSettingGetFloat(name: String?, callback: (Result<Float>) -> Unit)
fun globalSettingGetString(name: String?, callback: (Result<String>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

| Parameter | Description |
|:--|:--|
| name | Setting key, e.g. `"screen_off_timeout"` |
| value | Value to write |
| callback | Receives the value read, or `true` when a write succeeded. A failure carries the exception. |

---

## Blocking

```kotlin
// System settings
fun sysSettingPutInt(context: Context, name: String?, value: Int)
fun sysSettingPutLong(context: Context, name: String?, value: Long)
fun sysSettingPutFloat(context: Context, name: String?, value: Float)
fun sysSettingPutString(context: Context, name: String?, value: String?)
fun sysSettingGetInt(context: Context, name: String?): Int
fun sysSettingGetLong(context: Context, name: String?): Long
fun sysSettingGetFloat(context: Context, name: String?): Float
fun sysSettingGetString(context: Context, name: String?): String?

// Secure settings
fun secureSettingPutInt(context: Context, name: String?, value: Int)
fun secureSettingPutLong(context: Context, name: String?, value: Long)
fun secureSettingPutFloat(context: Context, name: String?, value: Float)
fun secureSettingPutString(context: Context, name: String?, value: String?)
fun secureSettingGetInt(context: Context, name: String?): Int
fun secureSettingGetLong(context: Context, name: String?): Long
fun secureSettingGetFloat(context: Context, name: String?): Float
fun secureSettingGetString(context: Context, name: String?): String?

// Global settings
fun globalSettingPutInt(context: Context, name: String?, value: Int)
fun globalSettingPutLong(context: Context, name: String?, value: Long)
fun globalSettingPutFloat(context: Context, name: String?, value: Float)
fun globalSettingPutString(context: Context, name: String?, value: String?)
fun globalSettingGetInt(context: Context, name: String?): Int
fun globalSettingGetLong(context: Context, name: String?): Long
fun globalSettingGetFloat(context: Context, name: String?): Float
fun globalSettingGetString(context: Context, name: String?): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

If the Enterprise Agent is not installed, the blocking forms fall back to reading and writing the setting directly. That only works for settings your app is allowed to change.

---

## Accessibility

```kotlin
fun grantAccessibilityPermission(componentName: String?, callback: (Result<Boolean>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Grant accessibility permission to a service.

| Parameter | Description |
|:--|:--|
| componentName | e.g. `"com.your.app/.YourAccessibilityService"` |
