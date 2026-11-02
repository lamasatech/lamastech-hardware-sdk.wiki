Read and write Android system, secure, and global settings via the Enterprise Agent. All calls are asynchronous with callbacks.

---

```kotlin
// System settings
fun sysSettingPutInt(name: String?, value: Int, callback: (Result<Boolean>) -> Unit)
fun sysSettingGetInt(name: String?, callback: (Result<Int>) -> Unit)
fun sysSettingPutString(name: String?, value: String?, callback: (Result<Boolean>) -> Unit)
fun sysSettingGetString(name: String?, callback: (Result<String>) -> Unit)
// Also available: PutLong, GetLong, PutFloat, GetFloat

// Secure settings
fun secureSettingPutInt(name: String?, value: Int, callback: (Result<Boolean>) -> Unit)
fun secureSettingGetInt(name: String?, callback: (Result<Int>) -> Unit)
// Also available: PutLong, GetLong, PutString, GetString, PutFloat, GetFloat

// Global settings
fun globalSettingPutInt(name: String?, value: Int, callback: (Result<Boolean>) -> Unit)
fun globalSettingGetInt(name: String?, callback: (Result<Int>) -> Unit)
// Also available: PutLong, GetLong, PutString, GetString, PutFloat, GetFloat
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

---

```kotlin
fun grantAccessibilityPermission(componentName: String?, callback: (Result<Boolean>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Grant accessibility permission to a service.

| Parameter | Description |
|:--|:--|
| componentName | e.g. `"com.your.app/.YourAccessibilityService"` |
