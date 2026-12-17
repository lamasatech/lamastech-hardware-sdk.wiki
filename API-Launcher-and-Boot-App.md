```kotlin
fun setDefaultLauncher(context: Context, packageName: String): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set an app as the default home launcher.

---

```kotlin
fun setDefaultLauncher(componentName: ComponentName): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set a specific activity as the default home launcher.

---

```kotlin
fun getDefaultLauncher(context: Context): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the current default launcher package name.

---

```kotlin
fun setSystemBootApp(packageName: String): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Set an app to auto-start on device boot.

- If the app has no launcher icon, specify the class name: `com.example.app/.MainActivity`

---

```kotlin
fun getSystemBootApp(): String?
```

**Supported on:** `S3568` · **Not supported:** `RK3576` `RK3566` `Zentron` `Zentron21`

Get the current auto-start app package name.

---

```kotlin
fun setDaemonsActivity(packageName: String?, timeMillisecond: Long, broadcastEnable: Boolean)
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Set up a daemon to keep an app alive (auto-restart if killed).

| Parameter | Description |
|:--|:--|
| packageName | Package name to guard. Use `/` to specify class: `com.example.app/.MainActivity` |
| timeMillisecond | Interval to check and restart the app (in milliseconds) |
| broadcastEnable | Whether to send a broadcast when the app exits |

---

```kotlin
fun getDaemonsActivity(): String?
```

**Supported on:** `S3568` · **Not supported:** `RK3576` `RK3566` `Zentron` `Zentron21`

Get the currently guarded app package name.

---

```kotlin
fun isDaemonsActivityVerifiable(): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* `true` when this model confirms `setDaemonsActivity` and reads the guarded app back. Use it to choose between the device's own daemon and your own watchdog. Currently `true` only on `S3568`.
