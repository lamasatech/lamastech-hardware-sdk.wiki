```kotlin
fun setBrightness(context: Context, brightness: Int)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set screen brightness.

| Parameter | Description |
|:--|:--|
| brightness | Brightness value. Range depends on device: some models accept **0-100**, others accept **0-255**. Higher value = brighter. |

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

Set primary screen backlight brightness.

| Parameter | Description |
|:--|:--|
| brightness | Backlight brightness value (**0-255**) |

---

```kotlin
fun setEDPBackLight(brightness: Int): Int
```

**Supported on:** `RK3576` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3566`

Set secondary screen (EDP) backlight brightness.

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

**Supported on:** `RK3576` `S3568` · **Not supported:** `RK3566` `Zentron` `Zentron21`

Turn screen backlight on or off.

| Parameter | Description |
|:--|:--|
| screenId | `0`: Main screen, `1`: Secondary screen |
| enable | `true`: on, `false`: off |

---

```kotlin
fun getLcdBackLightEnable(screenId: Int): Int
```

**Supported on:** `RK3576` `S3568` · **Not supported:** `RK3566` `Zentron` `Zentron21`

Get screen backlight status.

| Return | Description |
|:--|:--|
| Int | `1`: on, `0`: off |

---

```kotlin
fun setTimeOut(timeout: Int, callback: (Result<Boolean>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set screen timeout (auto-sleep).

| Parameter | Description |
|:--|:--|
| timeout | Value in milliseconds (e.g. `60000` = 1 minute). `0` = never sleep |
| callback | Result callback |
