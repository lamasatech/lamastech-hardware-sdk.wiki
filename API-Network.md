```kotlin
fun netGetCurrentNetType(context: Context): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the current network connection type.

| Return | Description |
|:--|:--|
| `"WIFI"` | Connected via WiFi |
| `"ETH"` | Connected via Ethernet |
| `"MOBILE"` | Connected via mobile network |
| `"UNKNOWN"` | Unknown or not connected |

---

```kotlin
fun netGetMacAddress(context: Context, type: String?): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the MAC address of a network interface.

| Parameter | Description |
|:--|:--|
| type | `"eth0"`: Ethernet, `"eth1"`: Ethernet 1, `"wlan0"`: WiFi |

---

```kotlin
fun netSetNetWork(context: Context, type: String?, enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable a network interface.

| Parameter | Description |
|:--|:--|
| type | `"eth0"`, `"eth1"`, `"wlan0"`, or `"mobile"` |
| enable | `true`: enable, `false`: disable |

---

```kotlin
fun netGetNetWork(context: Context, type: String?): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get network switch status. Returns `1` = open, `0` = closed.

---

```kotlin
fun netSetNetWorkModel(type: String?, model: Int, ip: String?, gaw: String?, mask: String?, dns1: String?, dns2: String?): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set network connection mode (static or dynamic).

| Parameter | Description |
|:--|:--|
| type | `"eth0"`, `"eth1"`, `"wlan0"`, or `"mobile"` |
| model | `0`: dynamic (DHCP), `1`: static |
| ip, gaw, mask, dns1, dns2 | Static mode parameters |

> For WiFi, this modifies the currently connected network. WiFi must be connected first.

---

```kotlin
fun netGetNetWorkModel(context: Context, type: String?): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get network connection mode. Returns `0` = dynamic, `1` = static.

---

```kotlin
fun netGetWifiRssi(context: Context, level: Int): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get WiFi signal strength level.

| Parameter | Description |
|:--|:--|
| level | Number of levels to divide signal into (e.g. `5` for 5 levels) |

---

```kotlin
fun netSetWifiAp(context: Context, enable: Boolean): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable WiFi hotspot.

> WiFi hotspot and WiFi are mutually exclusive. Enabling hotspot will automatically turn off WiFi.

---

```kotlin
fun netGetWifiAp(context: Context): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get WiFi hotspot status. Returns `1` = open, `0` = closed.

---

```kotlin
fun netSetWifiConnect(context: Context, account: String?, pwd: String?, type: Int, mode: Int, info: NetworkInfo?): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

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
fun netGetNetWorkInf(context: Context, type: String?): NetworkInfo?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get current network information (IP, gateway, mask, DNS).

---

```kotlin
fun netGetImeiNumber(context: Context): String?
fun netGetIccidNumber(context: Context): String?
fun netGetImsiNumber(context: Context): String?
```

`netGetImeiNumber`: **Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`  
`netGetIccidNumber`: **Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`  
`netGetImsiNumber`: **Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get mobile network identifiers (IMEI, ICCID, IMSI). Returns `null` when the value can't be read.

---

```kotlin
fun setMobileDataEnabled(context: Context?, enabled: Boolean): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable mobile data.

---

```kotlin
fun netSetNetworkProtect(enable: Boolean, type: Int, time: Long, ipInternet: String?, ipIntranet: String?, logPath: String?, reboot: Boolean): Int
```

**Supported on:** `RK3576` `S3568` `Zentron21` · **Not supported:** `RK3566` `Zentron`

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

On **RK3576**, `ipIntranet`, `logPath` and `reboot` are ignored.

---

```kotlin
fun netGetNetworkProtectEnable(): Int
```

**Supported on:** `RK3576` `S3568` `Zentron21` · **Not supported:** `RK3566` `Zentron`

Get network guard status. Returns `1` = enabled, `0` = disabled.

---

```kotlin
fun netGetNetworkProtectConfig(): List<String?>?
```

**Supported on:** `RK3576` `S3568` `Zentron21` · **Not supported:** `RK3566` `Zentron`

Get network guard config. The returned list depends on the model:

- **S3568:** `[type, interval, external IP, internal IP, log path, reboot flag]`
- **Zentron21:** `[enabled, type, interval (minutes), external IP, internal IP, log path, reboot flag, last status code, check count, repaired count, failed count, status text]`
- **RK3576:** the same 12 positions as Zentron21. Only `enabled`, `type`, `interval (minutes)` and `external IP` hold values; the reboot flag is always `0` and the rest are `null`.

---

```kotlin
fun readNetworkProtectPolicy(): NetworkProtectPolicy
```

**Supported on:** `RK3576` `S3568` `Zentron21` · **Not supported:** `RK3566` `Zentron`

Read the network guard settings back in the same form on every model. A `null` field could not be verified.

The result has `enabled`, `type`, `time`, `ipInternet`, `ipIntranet`, `logPath` and `reboot`.

---

```kotlin
fun netSetNetworkPriority(types: Array<String?>?): Int
```

**Supported on:** `S3568` · **Not supported:** `RK3576` `RK3566` `Zentron` `Zentron21`

Set network priority (takes effect after reboot).

| Parameter | Description |
|:--|:--|
| types | Priority from high to low, e.g. `arrayOf("eth0", "wlan0", "mobile")` |

---

```kotlin
fun netGetNetworkPriority(): Array<String?>?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get current network priority order. Only `S3568` reads the configured order. The other models always return Android's default order: `eth0`, `wlan0`, `mobile`.

---

```kotlin
fun netSetNetworkMultiEnable(context: Context, enable: Boolean, callback: (Result<Int>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable multi-network coexistence (takes effect after reboot).

> Use with network priority. Put the external network type first.

---

```kotlin
fun netGetNetworkMultiEnable(context: Context, callback: (Result<Int>) -> Unit)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get multi-network coexistence status.

---

```kotlin
fun getNetworkStatus(context: Context): NetworkStatus
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get a full snapshot of the device's network state: interfaces, active connection, signal strength, proxy, and Wi-Fi, mobile and link details. Each field is read separately, so one unavailable value does not empty the whole result.

---

```kotlin
fun getWifiInterface(context: Context?): WifiInfoData?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get a snapshot of the current Wi-Fi connection: state, connected SSID, MAC and IP address, and connection ID. Returns `null` when the device does not expose this information.
