```kotlin
fun reboot(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Restart the device immediately.

| Return | Description |
|:--|:--|
| `0` | A reboot mechanism was accepted. This does not guarantee the device will actually restart — no call can promise that, since a successful reboot kills the process before it can report anything. Use `getLastRebootAttempt`/`getLastRebootWasClean` after the fact to check. |
| `-1` | No mechanism could be issued at all (e.g. no root available, no vendor service present). |

> **Note:** return values are now uniform across all models. If your code checks for `== 1` on some models, update it to check for `== 0`.

---

```kotlin
fun getLastRebootAttempt(context: Context): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Report the most recent reboot attempt — which mechanism was used and its outcome. `null` if none has ever been made.

---

```kotlin
fun getLastRebootWasClean(context: Context): Boolean?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Report whether the reboot that preceded this boot ran cleanly. `true`/`false` once a reboot has been observed, `null` if none has been yet.

---

```kotlin
fun turnOff(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Shut down the device.

---

```kotlin
fun scheduleReboot(context: Context, delay: Long, slot: String = "default")
fun scheduleReboot(context: Context, delay: Long, unit: TimeUnit, slot: String = "default")
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Schedule a reboot after a delay.

| Parameter | Description |
|:--|:--|
| delay | Delay in **milliseconds** (or use the `TimeUnit` overload to be explicit) |
| unit | Unit for `delay`, if using the explicit overload |
| slot | Identifies this schedule, so more than one reboot can be scheduled independently — e.g. `slot = "1am"` and `slot = "3am"` don't replace each other. Defaults to `"default"` |

---

```kotlin
fun cancelScheduledReboot(context: Context, slot: String = "default")
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Cancel a previously scheduled reboot for `slot`.

---

```kotlin
fun getScheduledRebootRecord(context: Context, slot: String = "default"): ScheduledRebootRecord?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Look up the status of a scheduled reboot for `slot` — when it was scheduled, when it fired, and its outcome. `null` if nothing has ever been scheduled for that slot.

```kotlin
data class ScheduledRebootRecord(
    val slot: String,
    val scheduledAtMillis: Long,
    val firedAtMillis: Long?,
    val outcome: String?
)
```

---

```kotlin
fun setTurnOffOnAlarm(offTime: String, onTime: String)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Arm a **one-shot** power off/on pair: fires once at the next occurrence of `offTime`/`onTime` and does not recur. For a recurring weekly schedule, use `setAutoPowerOnOff` below instead.

| Parameter | Description |
|:--|:--|
| offTime | Turn off time in 24h format, e.g. `"22:00"` |
| onTime | Turn on time in 24h format, e.g. `"08:00"` |

> **⚠️ Scheduling margins.** For a schedule to arm reliably: set the **off-time at least 5 minutes
> ahead of now**, and the **on-time at least 5 minutes after the off-time**. Very tight windows arm
> inconsistently on some hardware — the device may not power off at all, or only later. These
> margins apply to `setAutoPowerOnOff` below too.

---

```kotlin
fun setAutoPowerOnOff(
    enable: Boolean,
    week: IntArray?,
    onHour: Int, onMinute: Int,
    offHour: Int, offMinute: Int
)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set scheduled power on/off with weekly recurrence.

| Parameter | Description |
|:--|:--|
| enable | `true` to enable, `false` to disable |
| week | 7 elements (Sun-Sat), `1` = enabled, `0` = disabled. Example: `intArrayOf(1,1,1,1,1,0,0)` for Mon-Fri |
| onHour / onMinute | Power on time (24h format) |
| offHour / offMinute | Power off time (24h format) |

> **Note:** the same 5-minute scheduling margins from `setTurnOffOnAlarm` above apply here too.
> `setAutoPowerOnOff` also returns `Unit`, so it cannot tell you whether a schedule actually armed.
> Real-hardware behavior varies by unit/firmware — some boards accept the call but never actually
> power-cycle. Always confirm with `getAutoPowerSchedule()` below (and, before relying on this in a
> production kiosk deployment, a physical power-cycle test on your specific unit).

---

```kotlin
fun getAutoPowerSchedule(): AutoPowerSchedule
```

**Supported on:** `RK3566` `Zentron` `Zentron21` · **Not supported:** `RK3576` `S3568`

Read back the power off/on pair the device currently has armed, as the device itself reports it — the counterpart to `setAutoPowerOnOff`. Use it to confirm a schedule actually took effect, to show an operator what is armed, or to detect that a schedule has lapsed. Throws `NotSupportedMethodException` on models where the armed schedule can't be read back.

```kotlin
data class AutoPowerSchedule(
    val enabled: Boolean,
    val nextPowerOff: String?,
    val nextPowerOn: String?,
)
```

| Field | Description |
|:--|:--|
| enabled | Whether the schedule below is armed. The times persist after a cancel, so this is the authoritative field — check it first. |
| nextPowerOff | Power-off time, or `null` if never set. **Format varies by model** — see note below. |
| nextPowerOn | Power-on time, or `null` if never set. **Format varies by model** — see note below. |

> **Note on format:** `nextPowerOff`/`nextPowerOn` are opaque, device-reported display strings, not
> a single fixed format across models. For example, on `RK3566` they're a resolved absolute
> timestamp (`"yyyy-MM-dd HH:mm"`); on `Zentron` they're the raw armed time plus its weekday
> repeat mask (`"HH:mm days=[0,1,2,3,4,5,6]"`, Sun=0). Treat them as text to display to an
> operator, not as a format to parse — if you need to parse it, check the actual value returned on
> your target model first.

---

```kotlin
fun startWatching(context: Context)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Start listening for shutdown events so `getLastRebootWasClean` can tell a clean reboot from an unclean one. Call it once, as early as possible (for example in `Application.onCreate`), so reboots the SDK did not start are also reported correctly.
