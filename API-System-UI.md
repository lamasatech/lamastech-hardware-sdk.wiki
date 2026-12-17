```kotlin
fun setStatusBar(context: Context, enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Show or hide the status bar. `true` = show, `false` = hide.

---

```kotlin
fun setStatusBarDrag(enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable status bar pull-down. `true` = allow drag, `false` = disable. On `Zentron` and `Zentron21` this also blocks swiping in the navigation bar.

---

```kotlin
fun setNavigationBar(enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Show or hide the navigation bar. `true` = show, `false` = hide.

---

```kotlin
fun setGestureBar(enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable gesture navigation. `true` = enable, `false` = disable.

---

```kotlin
fun hideStatusBarAndDisableGestureBar(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Convenience call for kiosk lockdown — hides the status bar, navigation bar, and gesture bar in
one call.

---

```kotlin
fun showStatusBarAndEnableGestureBar(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Reverse of `hideStatusBarAndDisableGestureBar` — shows the status bar, navigation bar, and gesture
bar in one call.
