```kotlin
fun netGetCurrentNetType(): String?
```
Get the current network connection type.

| Return | Description |
|:--|:--|
| `"WIFI"` | Connected via WiFi |
| `"ETH"` | Connected via Ethernet |
| `"MOBILE"` | Connected via mobile network |
| `"UNKNOWN"` | Unknown or not connected |

---

```kotlin
fun netGetMacAddress(type: String?): String?
```
Get the MAC address of a network interface.

| Parameter | Description |
|:--|:--|
| type | `"eth0"`: Ethernet, `"eth1"`: Ethernet 1, `"wlan0"`: WiFi |

---

```kotlin
fun netSetNetWork(type: String?, enable: Boolean): Int
```
Enable or disable a network interface.

| Parameter | Description |
|:--|:--|
| type | `"eth0"`, `"eth1"`, `"wlan0"`, or `"mobile"` |
| enable | `true`: enable, `false`: disable |

---

```kotlin
fun netGetNetWork(type: String?): Int
```
Get network switch status. Returns `1` = open, `0` = closed.

---

```kotlin
fun netSetNetWorkModel(type: String?, model: Int, ip: String?, gaw: String?, mask: String?, dns1: String?, dns2: String?): Int
```
Set network connection mode (static or dynamic).

| Parameter | Description |
|:--|:--|
| type | `"eth0"`, `"eth1"`, `"wlan0"`, or `"mobile"` |
| model | `0`: dynamic (DHCP), `1`: static |
| ip, gaw, mask, dns1, dns2 | Static mode parameters |

> For WiFi, this modifies the currently connected network. WiFi must be connected first.

---

```kotlin
fun netGetNetWorkModel(type: String?): Int
```
Get network connection mode. Returns `0` = dynamic, `1` = static.

---

```kotlin
fun netGetWifiRssi(level: Int): Int
```
Get WiFi signal strength level.

| Parameter | Description |
|:--|:--|
| level | Number of levels to divide signal into (e.g. `5` for 5 levels) |

---

```kotlin
fun netSetWifiAp(enable: Boolean): Int
```
Enable or disable WiFi hotspot.

> WiFi hotspot and WiFi are mutually exclusive. Enabling hotspot will automatically turn off WiFi.

---

```kotlin
fun netGetWifiAp(): Int
```
Get WiFi hotspot status. Returns `1` = open, `0` = closed.

---

```kotlin
fun netSetWifiConnect(account: String?, pwd: String?, type: Int, mode: Int, info: NetworkInfo?): Int
```
Connect to a WiFi network.

| Parameter | Description |
|:--|:--|
| account | WiFi SSID |
| pwd | Password |
| type | Encryption: `0` = Open, `1` = WEP, `2` = WPA/WPA2 |
| mode | `0`: dynamic (DHCP), `1`: static |
| info | Static IP configuration (required when mode = 1) |

---

```kotlin
fun netGetNetWorkInf(type: String?): NetworkInfo?
```
Get current network information (IP, gateway, mask, DNS).

---

```kotlin
fun netGetImeiNumber(): String?
fun netGetIccidNumber(): String?
fun netGetImsiNumber(): String?
```
Get mobile network identifiers (IMEI, ICCID, IMSI).

---

```kotlin
fun setMobileDataEnabled(context: Context?, enabled: Boolean): Boolean
```
Enable or disable mobile data.

---

```kotlin
fun netSetNetworkProtect(enable: Boolean, type: Int, time: Long, ipInternet: String?, ipIntranet: String?, logPath: String?, reboot: Boolean): Int
```
Set up network guard/watchdog to automatically detect and repair network issues.

| Parameter | Description |
|:--|:--|
| enable | `true`: enable, `false`: disable |
| type | `0`: Automatic, `1`: Ethernet, `2`: WiFi, `3`: Mobile |
| time | Re-diagnosis interval (min 3 minutes) |
| ipInternet | External IP to ping |
| ipIntranet | Internal IP to ping |
| logPath | Log file path |
| reboot | `true`: restart device on repair failure, `false`: enter sleep mode |

---

```kotlin
fun netGetNetworkProtectEnable(): Int
```
Get network guard status. Returns `1` = enabled, `0` = disabled.

---

```kotlin
fun netGetNetworkProtectConfig(): List<String?>?
```
Get network guard config. The returned list depends on the model:

- **S3568:** `[type, interval, external IP, internal IP, log path, reboot flag]`
- **Zentron21:** `[enabled, type, interval (minutes), external IP, internal IP, log path, reboot flag, last status code, check count, repaired count, failed count, status text]`

---

```kotlin
fun netSetNetworkPriority(types: Array<String?>?): Int
```
Set network priority (takes effect after reboot).

| Parameter | Description |
|:--|:--|
| types | Priority from high to low, e.g. `arrayOf("eth0", "wlan0", "mobile")` |

---

```kotlin
fun netGetNetworkPriority(): Array<String?>?
```
Get current network priority order.

---

```kotlin
fun netSetNetworkMultiEnable(enable: Boolean, callback: (Result<Int>) -> Unit)
```
Enable or disable multi-network coexistence (takes effect after reboot).

> Use with network priority. Put the external network type first.

---

```kotlin
fun netGetNetworkMultiEnable(callback: (Result<Int>) -> Unit)
```
Get multi-network coexistence status.
