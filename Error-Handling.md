Some functions are not available on every device model. These will throw `NotSupportedMethodException`. Always handle this:

```kotlin
// Option 1: Check feature support
if (Model.isSupportLed) {
    device.turnOnLight(LedColor.GREEN)
}

// Option 2: Catch the exception
try {
    device.setFanOnOff(1)
} catch (e: NotSupportedMethodException) {
    Log.w("KioskSDK", "Not supported on this device")
}
```

---

## Error Codes

Functions that return `Int` use these standard error codes:

| Code | Name | Description |
|:--|:--|:--|
| `0` | RET_API_OK | Success |
| `-1` | RET_API_ERR_NG | Failure / not supported |
| `-2` | RET_API_ERR_PARA | Wrong parameter |
| `-3` | RET_API_ERR_FILE_EXISTS | File does not exist |
| `-4` | RET_API_ERR_PERMISSION_DENIED | Permission denied |
| `-5` | RET_API_ERR_EXCEPTION | Exception thrown |
| `-6` | RET_API_ERR_PROPERTIES_EXISTS | Property does not exist |
| `-7` | RET_API_ERR_METHOD | Method does not exist |
