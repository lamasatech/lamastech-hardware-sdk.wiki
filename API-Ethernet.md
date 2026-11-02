```kotlin
fun setEthernetState(enable: Boolean)
```
Enable or disable the ethernet interface.

---

```kotlin
fun getEthernetState(): Boolean
```
Get ethernet state. Returns `true` = enabled.

---

```kotlin
fun getEthIPAddress(): String?
```
Get the current ethernet IP address.

---

```kotlin
fun getEthMacAddress(): String?
```
Get the ethernet MAC address.

---

```kotlin
fun setEthIPAddress(mIpaddr: String?, mMask: String?, mGw: String?, mDns: String?)
```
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
Enable or disable automatic time sync from network.
