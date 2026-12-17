> Check `Model.isSupportLed` before calling LED methods.

> **Removed in 0.3.0:** `toggleBlueLight()` and `isSupportBlue()`. The status light has no blue channel. Use `turnOnLight()` or `setLightChannel()` with `RED`, `GREEN` or `WHITE`.

---

```kotlin
fun toggleRedLight(value: Int): Int
fun toggleWhiteLight(value: Int): Int
```

`toggleRedLight`: **Supported on:** `RK3576` (from 0.3.0) `RK3566` `S3568` `Zentron` `Zentron21`  
`toggleWhiteLight`: **Supported on:** `RK3576` (from 0.3.0) `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3566`

Toggle individual LED lights. `1` = on, `0` = off.

---

```kotlin
fun turnOnGreenLight()
fun turnOnRedLight()
fun turnOnWhiteLight()
```

**Supported on:** `RK3576` (from 0.3.0) `RK3566` `S3568` `Zentron` `Zentron21`

Turn on a specific LED color.

---

```kotlin
fun turnOffLight(): Int
```

**Supported on:** `RK3576` (from 0.3.0) `RK3566` `S3568` `Zentron` `Zentron21`

Turn off all LED lights. From 0.3.0 it returns `0` on success, `-1` on failure.

---

```kotlin
fun turnOffRedGreenLight()
```

**Supported on:** `RK3576` (from 0.3.0) `RK3566` `S3568` `Zentron` `Zentron21`

Turn off red and green lights only.

---

```kotlin
fun isSupportRed(): Boolean
```

**Supported on:** `RK3576` (from 0.3.0) `RK3566` `S3568` `Zentron` `Zentron21`

Check if the red LED is supported by the device firmware.

---

```kotlin
fun getSupportedLightColors(): Set<LedColor>
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* Which colour channels this board has. Every current board has `LedColor.RED`, `LedColor.GREEN` and `LedColor.WHITE`.

---

```kotlin
fun turnOnLight(color: LedColor): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* Show one colour only: all channels off, then this one on. Returns `0` on success, `-1` on failure or when the colour isn't on the board.

---

```kotlin
fun setLightChannel(color: LedColor, on: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

*From 0.3.0.* Switch one channel and leave the others, to mix colours (e.g. `RED` + `GREEN`). Returns `0` on success, `-1` on failure or when the colour isn't on the board.

> Mixing is a rough guide only: it depends on the light's hardware and may differ from model to model. Usually `RED` + `GREEN` looks light yellow, `RED` + `WHITE` pink, `GREEN` + `WHITE` pale green. Check on the target kiosk before relying on a mixed colour.
