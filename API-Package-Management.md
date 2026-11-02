```kotlin
fun silentInstall(context: Context, path: String)
```
Install an APK silently.

| Parameter | Description |
|:--|:--|
| path | Full path to the APK file |

---

```kotlin
fun silentUninstall(packageId: String)
```
Uninstall an app silently.

| Parameter | Description |
|:--|:--|
| packageId | Package name of the app to uninstall |

---

```kotlin
fun setAllowUninstall(allowed: Boolean)
```
Allow or block app uninstallation on the device. `false` for kiosk lockdown.
