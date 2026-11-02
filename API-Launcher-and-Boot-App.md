```kotlin
fun setDefaultLauncher(context: Context, packageName: String): Int
```
Set an app as the default home launcher.

---

```kotlin
fun setDefaultLauncher(componentName: ComponentName): Int
```
Set a specific activity as the default home launcher.

---

```kotlin
fun getDefaultLauncher(context: Context): String?
```
Get the current default launcher package name.

---

```kotlin
fun setSystemBootApp(packageName: String): Int
```
Set an app to auto-start on device boot.

- If the app has no launcher icon, specify the class name: `com.example.app/.MainActivity`

---

```kotlin
fun getSystemBootApp(): String?
```
Get the current auto-start app package name.

---

```kotlin
fun setDaemonsActivity(packageName: String?, timeMillisecond: Long, broadcastEnable: Boolean)
```
Set up a daemon to keep an app alive (auto-restart if killed).

| Parameter | Description |
|:--|:--|
| packageName | Package name to guard. Use `/` to specify class: `com.example.app/.MainActivity` |
| timeMillisecond | Interval to check and restart the app (in milliseconds) |
| broadcastEnable | Whether to send a broadcast (`android.app.smdt.PROTECT_CHECK`) when the app exits |

---

```kotlin
fun getDaemonsActivity(): String?
```
Get the currently guarded app package name.
