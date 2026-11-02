The table below shows which functions are available on each device model. **Yes** = supported, **-** = not supported (will throw `NotSupportedMethodException`).

## Power

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `reboot` | Yes | Yes | Yes | Yes |
| `turnOff` | Yes | Yes | Yes | Yes |
| `scheduleReboot` | Yes | Yes | Yes | Yes |
| `setTurnOffOnAlarm` | Yes | Yes | Yes | Yes |
| `setAutoPowerOnOff` | Yes | Yes | Yes | Yes |
| `getAutoPowerSchedule` | - | Yes | - | Yes |

## Display & Brightness

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `setBrightness` | Yes | Yes | Yes | Yes |
| `setLcdBrightness` | Yes | - | Yes | - |
| `setRotation` | Yes | Yes | Yes | Yes |
| `setDisplayRotation` | Yes | Yes | Yes | Yes |
| `getDisplayRotation` | - | Yes | Yes | Yes |
| `setLcdBackLight` | Yes | - | Yes | Yes |
| `setEDPBackLight` | Yes | - | Yes | Yes |
| `setLcdBackLightEnable` | Yes | - | Yes | - |
| `getLcdBackLightEnable` | Yes | - | Yes | - |
| `setTimeOut` | Yes | Yes | Yes | Yes |

## LED

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `toggleBlueLight` | - | Yes | Yes | Yes |
| `toggleRedLight` | - | Yes | Yes | Yes |
| `toggleWhiteLight` | - | - | Yes | Yes |
| `turnOnGreenLight` | - | Yes | Yes | Yes |
| `turnOnRedLight` | - | Yes | Yes | Yes |
| `turnOnWhiteLight` | - | Yes | Yes | Yes |
| `turnOffLight` | - | Yes | Yes | Yes |

## System UI

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `setStatusBar` | Yes | Yes | Yes | Yes |
| `setStatusBarDrag` | Yes | Yes | Yes | - |
| `setNavigationBar` | Yes | Yes | Yes | Yes |
| `setGestureBar` | Yes | Yes | Yes | Yes |
| `hideStatusBarAndDisableGestureBar` | Yes | Yes | Yes | Yes |
| `showStatusBarAndEnableGestureBar` | Yes | Yes | Yes | Yes |

## GPIO & Relay

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `getIOPortStatus` | Yes | Yes | Yes | Yes |
| `getGpioDirection` | Yes | - | Yes | Yes |
| `setGpioDirection` | Yes | - | Yes | Yes |
| `setRelayIoMode` | - | Yes | Yes | Yes |
| `getRelayIoMode` | - | Yes | Yes | Yes |
| `setRelayIoValue` | - | Yes | Yes | Yes |
| `getRelayIoValue` | - | Yes | Yes | Yes |
| `applyOpenRelay` | - | Yes | Yes | Yes |
| `applyCloseRelay` | - | Yes | Yes | Yes |

## Package Management

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `silentInstall` | Yes | Yes | Yes | Yes |
| `silentUninstall` | Yes | Yes | Yes | Yes |
| `setAllowUninstall` | Yes | Yes | Yes | Yes |

## Launcher & Boot App

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `setDefaultLauncher` | Yes | Yes | Yes | Yes |
| `getDefaultLauncher` | Yes | Yes | Yes | Yes |
| `setSystemBootApp` | Yes | Yes | Yes | - |
| `getSystemBootApp` | - | - | Yes | - |
| `setDaemonsActivity` | Yes | Yes | Yes | - |
| `getDaemonsActivity` | - | - | Yes | - |

## Network

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `netGetCurrentNetType` | Yes | Yes | Yes | Yes |
| `netGetMacAddress` | Yes | Yes | Yes | Yes |
| `netSetNetWork` | Yes | Yes | Yes | Yes |
| `netGetNetWork` | Yes | Yes | Yes | Yes |
| `netSetNetWorkModel` | Yes | - | Yes | Yes |
| `netGetNetWorkModel` | Yes | Yes | Yes | Yes |
| `netGetWifiRssi` | Yes | Yes | Yes | Yes |
| `netSetWifiAp` | Yes | Yes | Yes | Yes |
| `netGetWifiAp` | Yes | Yes | Yes | Yes |
| `netSetWifiConnect` | Yes | Yes | Yes | Yes |
| `netGetNetWorkInf` | Yes | Yes | Yes | Yes |
| `netGetImeiNumber` | - | Yes | Yes | - |
| `netGetIccidNumber` | Yes | Yes | Yes | Yes |
| `netGetImsiNumber` | Yes | Yes | Yes | Yes |
| `setMobileDataEnabled` | Yes | Yes | Yes | Yes |
| `netSetNetworkProtect` | - | - | Yes | - |
| `netGetNetworkProtectEnable` | - | - | Yes | - |
| `netGetNetworkProtectConfig` | - | - | Yes | - |
| `netSetNetworkPriority` | - | - | Yes | - |
| `netGetNetworkPriority` | - | - | Yes | - |
| `netSetNetworkMultiEnable` | Yes | Yes | Yes | Yes |
| `netGetNetworkMultiEnable` | Yes | Yes | Yes | Yes |

Network Guard (`netSetNetworkProtect`, `netGetNetworkProtectEnable`, `netGetNetworkProtectConfig`) is also supported on **Zentron21** (`Zentron_21`) from 0.1.3. Other Zentron models (`rk3288`, `LT-Zentron8`, `LT-Zentron15`, `LD-AITemp`) do not support it.

## Ethernet

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `setEthernetState` | Yes | Yes | Yes | Yes |
| `getEthernetState` | Yes | Yes | Yes | Yes |
| `getEthIPAddress` | Yes | Yes | Yes | Yes |
| `getEthMacAddress` | Yes | Yes | Yes | Yes |
| `setEthIPAddress` | Yes | Yes | Yes | Yes |
| `setTimeFromNetwork` | - | - | Yes | Yes |

## USB, Storage & Misc

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `setUsbPower` | Yes | Yes | Yes | Yes |
| `getSDCardPath` | Yes | Yes | Yes | Yes |
| `setFanOnOff` | - | - | Yes | Yes |

## Screenshot

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `getScreenShot` | Yes | Yes | Yes | - |
| `getScreenShotBitmap` | Yes | Yes | Yes | - |

## Logs

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `pullSystemLogs` | Yes | Yes | Yes | Yes |

## Firmware & System

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `updateFirmware` | Yes | Yes | Yes | - |
| `setTimeZone` | Yes | Yes | Yes | Yes |
| `getNtpServer` | Yes | Yes | Yes | Yes |
| `setNtpServer` | Yes | Yes | Yes | Yes |
| `setVolume` | Yes | Yes | Yes | Yes |

## System Settings

| Method | RK3576 | RK3566 | S3568 | Zentron |
|:--|:--:|:--:|:--:|:--:|
| `sysSettingPut/Get` | Yes | Yes | Yes | Yes |
| `secureSettingPut/Get` | Yes | Yes | Yes | Yes |
| `globalSettingPut/Get` | Yes | Yes | Yes | Yes |
| `grantAccessibilityPermission` | Yes | Yes | Yes | Yes |

## Supported Devices

Straight from `ModelType`: every declared model and the RFID/QR serial port `SerialManager` auto-detects for it. `-` means that model declares no such port — the corresponding read/flow/callback never produces a value; it does **not** throw `NotSupportedMethodException` like the tables above. Any of these can still be forced manually via `rfidPortOverride`/`qrPortOverride`.

| Model | Device names (`Build.MODEL`) | RFID (`readRfid`/`rfidFlow`/`rfidCallback`) | QR (`readQr`/`qrFlow`/`qrCallback`) |
|:--|:--|:--|:--|
| Old3280 | `3280` | - | - |
| Old3288 | `3288` | - | - |
| OctopusA83 | `Octopus A83 F1` | `/dev/ttyS3` @ 9600 | - |
| Zentron | `rk3288`, `LT-Zentron8`, `LT-Zentron15`, `LD-AITemp`, `rk3288_tdx` | `/dev/ttyS1` @ 9600 | `/dev/ttyACM0` @ 9600 |
| Zentron21 | `Zentron_21` | `/dev/ttyS3` @ 9600 | `/dev/ttyACM0` @ 9600 |
| Visipoint15 | `Visipoint 15` | `/dev/ttyS4` @ 115200 | - |
| DefaultSMDT | `SMDT` (fallback for unrecognized SMDT devices) | `/dev/ttyS3` @ 9600 | - |
| S3568 | `VersiV1s3568`, `VersiV2s3568`, `MuroDv1s3568`, `MuroDv2s3568`, `CanvasV2s3568`, `MuroM2-43-V3s3568` | - | - |
| RK3566 | `Zentron_5` | `/dev/ttyS3` @ 9600 | `/dev/ttyUSB0` @ 115200 |
| RK3576 | Any model containing `RK3576`, or `LT-ACCRK3576-poe` | `/dev/ttyS3` @ 9600 | `/dev/ttyUSB0` @ 115200 |
