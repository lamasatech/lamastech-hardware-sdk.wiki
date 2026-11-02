```kotlin
fun updateFirmware(filePath: String)
```
Start an OTA firmware update.

| Parameter | Description |
|:--|:--|
| filePath | Path to the firmware update file |

---

```kotlin
fun setTimeZone(zone: String): Boolean
```
Set the device timezone (e.g. `"Asia/Riyadh"`).

---

```kotlin
fun getNtpServer(): String?
fun setNtpServer(url: String)
```
Get or set the NTP server URL (e.g. `"pool.ntp.org"`).

---

```kotlin
fun setVolume(context: Context?, volume: Int): Int
```
Set the device volume.
