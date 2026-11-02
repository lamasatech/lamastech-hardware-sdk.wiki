```kotlin
fun getScreenShot(filePath: String): Int
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Take a screenshot and save to the specified path.

| Parameter | Description |
|:--|:--|
| filePath | File path to save the image |

---

```kotlin
fun getScreenShotBitmap(): Bitmap?
```

**Supported on:** `RK3576` `RK3566` `S3568` · **Not supported:** `Zentron` `Zentron21`

Take a screenshot and return it as a Bitmap.
