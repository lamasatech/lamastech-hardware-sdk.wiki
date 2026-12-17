```kotlin
fun setBrightness(context: Context, brightness: Int)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set screen brightness.

| Parameter | Description |
|:--|:--|
| brightness | Brightness as a percentage, **0-100** on every model. Higher value = brighter. |

---

```kotlin
fun getBrightness(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Read the main screen's brightness as a percentage, **0-100**. `setBrightness(context, getBrightness(context))` leaves the screen unchanged.

---

```kotlin
fun setLcdBrightness(screenId: Int, brightness: Int): Int
```

**Supported on:** `RK3576` `S3568` · **Not supported:** `RK3566` `Zentron` `Zentron21`

Set brightness per screen (dual-screen support).

| Parameter | Description |
|:--|:--|
| screenId | `0`: Main screen, `1`: Secondary screen |
| brightness | Brightness value (**0-255**). Higher value = brighter. |

---

```kotlin
fun setLcdBackLight(brightness: Int): Int
```

**Supported on:** `RK3576` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3566`

Set primary screen backlight brightness. On `RK3566` this does nothing and returns `0`. Use `setBrightness` instead.

| Parameter | Description |
|:--|:--|
| brightness | Backlight brightness value (**0-255**) |

---

```kotlin
fun setEDPBackLight(brightness: Int): Int
```

**Supported on:** `RK3576` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3566`

Set secondary screen (EDP) backlight brightness. On `RK3566` this does nothing and returns `0`.

| Parameter | Description |
|:--|:--|
| brightness | Backlight brightness value (**0-255**) |

---

```kotlin
fun setRotation(rotationDegree: String?)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set screen rotation.

| Parameter | Description |
|:--|:--|
| rotationDegree | `"0"`, `"90"`, `"180"`, or `"270"` |

---

```kotlin
fun setDisplayRotation(screenId: Int, degree: Int)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set rotation per screen.

| Parameter | Description |
|:--|:--|
| screenId | `0`: Main screen, `1`: Secondary screen |
| degree | `0`, `90`, `180`, or `270` |

---

```kotlin
fun getDisplayRotation(screenId: Int): Int
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Get current rotation angle for a screen.

| Return | Description |
|:--|:--|
| Int | Rotation angle: `0`, `90`, `180`, or `270` |

---

```kotlin
fun setLcdBackLightEnable(screenId: Int, enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Turn screen backlight on or off. On `RK3566` only the main screen (`0`) is supported.

| Parameter | Description |
|:--|:--|
| screenId | `0`: Main screen, `1`: Secondary screen |
| enable | `true`: on, `false`: off |

---

```kotlin
fun getLcdBackLightEnable(screenId: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get screen backlight status. On `RK3566`, `Zentron` and `Zentron21` only the main screen (`0`) is supported.

| Return | Description |
|:--|:--|
| Int | `1`: on, `0`: off |

---

```kotlin
fun setTimeOut(context: Context, timeout: Int, callback: (Result<Boolean>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set screen timeout (auto-sleep).

| Parameter | Description |
|:--|:--|
| timeout | Value in milliseconds (e.g. `60000` = 1 minute). `0` or less = never sleep. Values above 30 minutes are capped at 30 minutes |
| callback | `Success` once the new timeout is confirmed, otherwise `Failure` |

Any timeout other than never also turns off Android's "Stay awake while charging" option, because the screen would otherwise stay on. The callback gets `Failure` if that option stays on.

---

```kotlin
fun getTimeOut(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Read the current screen timeout in milliseconds.

| Return | Description |
|:--|:--|
| Int | Timeout in milliseconds. `Int.MAX_VALUE` = never, `-1` = can't be read |

---

```kotlin
fun setScreenOutputs(lvds: Boolean, hdmi: Boolean, vp1: Boolean, autoRestoreSeconds: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Turn each display output on or off while the device stays awake and interactive, e.g. to hide the screen while a technician works remotely. A restart turns every output back on. Returns `0` on success, negative on failure.

| Parameter | Description |
|:--|:--|
| lvds | Main LVDS/eDP panel: `true` = on, `false` = off |
| hdmi | HDMI output: `true` = on, `false` = off |
| vp1 | Secondary screen: `true` = on, `false` = off |
| autoRestoreSeconds | When any output is turned off, turn all of them back on after this many seconds. `0` = no timer (not recommended in production) |

```kotlin
// Turn every screen off for up to 5 minutes
device.setScreenOutputs(lvds = false, hdmi = false, vp1 = false, autoRestoreSeconds = 300)

// Turn them back on early
device.setScreenOutputs(lvds = true, hdmi = true, vp1 = true, autoRestoreSeconds = 0)
```

---

```kotlin
fun isScreenBlanked(output: ScreenOutput): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Check whether an output is currently turned off by `setScreenOutputs`. A screen that is off because of the normal screen timeout doesn't count.

| Return | Description |
|:--|:--|
| Int | `1`: turned off, `0`: on, negative: error |
