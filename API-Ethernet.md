```kotlin
fun setEthernetState(enable: Boolean)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable the ethernet interface.

---

```kotlin
fun getEthernetState(): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get ethernet state. Returns `true` = enabled.

---

```kotlin
fun getEthIPAddress(context: Context): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the current ethernet IP address.

---

```kotlin
fun getEthMacAddress(context: Context): String?
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Get the ethernet MAC address.

---

```kotlin
fun setEthIPAddress(mIpaddr: String?, mMask: String?, mGw: String?, mDns: String?)
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Set static ethernet IP configuration.

| Parameter | Description |
|:--|:--|
| mIpaddr | IP address |
| mMask | Subnet mask |
| mGw | Gateway |
| mDns | DNS server |

---

```kotlin
fun setTimeFromNetwork(autoTimeStatus: Boolean, context: Context?): Boolean
```

**Supported on:** `RK3576` `RK3566` `S3568` `Zentron` `Zentron21`

Enable or disable automatic time sync from network.
