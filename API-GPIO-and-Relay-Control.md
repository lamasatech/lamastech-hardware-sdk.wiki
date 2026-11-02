```kotlin
fun getIOPortStatus(port: Int): Int
```
Read the status of a GPIO port.

---

```kotlin
fun getGpioDirection(gpioNumber: Int): Int
```
Get the direction of a GPIO pin.

---

```kotlin
fun setGpioDirection(port: Int, direction: Int, value: Int): Int
```
Set GPIO direction and value.

---

```kotlin
fun setRelayIoMode(mode: Int, delay: Int): Int
```
Set relay I/O mode.

| Parameter | Description |
|:--|:--|
| mode | Relay mode |
| delay | Delay in seconds |

---

```kotlin
fun getRelayIoMode(): Int
fun setRelayIoValue(value: Int): Int
fun getRelayIoValue(): Int
```
Get/set relay I/O state.

---

```kotlin
fun applyOpenRelay(mode: ModeOptions, delaySec: Int)
```
Open relay (e.g. unlock a door) for a duration.

| Parameter | Description |
|:--|:--|
| mode | `ModeOptions.MODE0_LOW`, `MODE0_HIGH`, `MODE1`, or `MODE2` |
| delaySec | Duration in seconds |

---

```kotlin
fun applyCloseRelay(mode: ModeOptions)
```
Close relay (e.g. lock a door).
