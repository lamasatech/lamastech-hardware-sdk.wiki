> Check `Model.isSupportLed` before calling LED methods.

---

```kotlin
fun toggleBlueLight(value: Int): Int
fun toggleRedLight(value: Int): Int
fun toggleWhiteLight(value: Int): Int
```
Toggle individual LED lights. `1` = on, `0` = off.

---

```kotlin
fun turnOnGreenLight()
fun turnOnRedLight()
fun turnOnWhiteLight()
```
Turn on a specific LED color.

---

```kotlin
fun turnOffLight()
```
Turn off all LED lights.

---

```kotlin
fun turnOffRedGreenLight()
```
Turn off red and green lights only.

---

```kotlin
fun isSupportBlue(): Boolean
fun isSupportRed(): Boolean
```
Check if blue/red LED is supported by the device firmware.
