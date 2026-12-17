```kotlin
fun setDefaultLauncher(context: Context, packageName: String): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set an app as the default home launcher.

---

```kotlin
fun setDefaultLauncher(context: Context, componentName: ComponentName): Int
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
fun setDaemonsActivity(packageName: String?, timeMillisecond: Long, broadcastEnable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Set up a daemon to keep an app alive (auto-restart if killed).

| Parameter | Description |
|:--|:--|
| packageName | Package name to guard. Use `/` to specify class: `com.example.app/.MainActivity` |
| timeMillisecond | Interval to check and restart the app (in milliseconds) |
| broadcastEnable | Whether to send a broadcast when the app exits |

| Returns | Meaning |
|:--|:--|
| `0` | Success, confirmed by the device (`S3568` only) |
| `1` | Request sent, but this model can't confirm it (`RK3566`, `RK3576`) |
| Negative, e.g. `-1` | Failure |

Check for `< 0` to detect a failure. Don't call it on the main thread: it can block for about a second.

---

```kotlin
fun getDaemonsActivity(): String?
```

**Supported on:** `RK3576` `S3568` · **Not supported:** `RK3566` `Zentron` `Zentron21`

Get the currently guarded app package name.

---

```kotlin
fun isDaemonsActivityVerifiable(): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

`true` when this model confirms `setDaemonsActivity` and reads the guarded app back. Use it to choose between the device's own daemon and your own watchdog. Currently `true` only on `S3568`.
