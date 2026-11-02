Send and read card data over the Wiegand interface, for door-access readers and controllers.

---

```kotlin
fun weiGenGate(idCard: String?, transformat: Int): Int
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Send a card number on the Wiegand output, for example to open a door controller.

| Parameter | Description |
|:--|:--|
| idCard | Card number to send |
| transformat | Wiegand format. On RK3566, `1` = Wiegand 26 and any other value = Wiegand 34. |

---

```kotlin
fun readWiegandData(): String
```

**Supported on:** `RK3566` `S3568` `Zentron` `Zentron21` · **Not supported:** `RK3576`

Wait for the next card on the Wiegand input and return its data. This call blocks until a card is read, so call it from a background thread.
