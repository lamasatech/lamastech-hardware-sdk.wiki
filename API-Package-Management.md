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
fun setAllowUninstall(context: Context, allowed: Boolean)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Allow or block app uninstallation on the device. `false` for kiosk lockdown.

---

```kotlin
fun installPackage(context: Context, packageFile: File)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Install or update an app from an APK file on the device.

---

```kotlin
fun startService(context: Context, packageName: String?, className: String?, args: Bundle?): Boolean
fun startForegroundService(context: Context, packageName: String?, className: String?, args: Bundle?): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Start a service, or a foreground service (Android 8.0+). Returns `true` if the service was started. Services in your own app always work; starting a service in another app needs a system permission.

| Parameter | Description |
|:--|:--|
| packageName | Package name of the service's app |
| className | Class name of the service |
| args | Extras passed to the service |
