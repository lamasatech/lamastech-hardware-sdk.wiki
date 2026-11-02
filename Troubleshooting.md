| Issue | Solution |
|:--|:--|
| **"Not supported device" on init** | Verify the device is a supported Lamasa kiosk. Log `android.os.Build.MODEL` to check. |
| **System settings methods fail** | The Lamasa Enterprise Agent app must be installed on the device (pre-installed on Lamasa kiosks). |
| **WiFi methods need permissions** | Request `ACCESS_FINE_LOCATION` at runtime on Android 6.0+. |
| **IMEI/ICCID returns null** | Request `READ_PHONE_STATE` at runtime. |
| **Reboot/timezone fails** | These require root access, available on Lamasa kiosk devices. |
| **AAR not found at build time** | Verify the AAR is in `app/libs/` and the path in `implementation(files(...))` is correct. |
