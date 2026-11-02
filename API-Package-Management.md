```kotlin
fun silentInstall(context: Context, path: String)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Install an APK silently.

| Parameter | Description |
|:--|:--|
| path | Full path to the APK file |

---

```kotlin
fun silentUninstall(packageId: String)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Uninstall an app silently.

| Parameter | Description |
|:--|:--|
| packageId | Package name of the app to uninstall |

---

```kotlin
fun setAllowUninstall(allowed: Boolean)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Allow or block app uninstallation on the device. `false` for kiosk lockdown.
