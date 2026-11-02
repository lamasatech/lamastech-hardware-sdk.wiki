| Model | Devices |
|:--|:--|
| **RK3576** | Any device model containing `RK3576` |
| **RK3566** | Zentron_5 |
| **S3568** | VersiV1s3568, VersiV2s3568, MuroDv1s3568, MuroDv2s3568, CanvasV2s3568 |
| **Zentron** | rk3288, LT-Zentron8, LT-Zentron15, LD-AITemp |
| **Zentron21** | Zentron_21 |

The SDK auto-detects the device model at runtime. You do not need to specify the model manually.

---


## RFID and QR serial ports

Straight from `ModelType`: every declared model and the RFID/QR serial port `SerialManager` auto-detects for it. `-` means that model declares no such port — the corresponding read/flow/callback never produces a value; it does **not** throw `NotSupportedMethodException` like unsupported API functions do. Any of these can still be forced manually via `rfidPortOverride`/`qrPortOverride`.

| Model | Device names (`Build.MODEL`) | RFID (`readRfid`/`rfidFlow`/`rfidCallback`) | QR (`readQr`/`qrFlow`/`qrCallback`) |
|:--|:--|:--|:--|
| Old3280 | `3280` | - | - |
| Old3288 | `3288` | - | - |
| OctopusA83 | `Octopus A83 F1` | `/dev/ttyS3` @ 9600 | - |
| Zentron | `rk3288`, `LT-Zentron8`, `LT-Zentron15`, `LD-AITemp`, `rk3288_tdx` | `/dev/ttyS1` @ 9600 | `/dev/ttyACM0` @ 9600 |
| Zentron21 | `Zentron_21` | `/dev/ttyS3` @ 9600 | `/dev/ttyACM0` @ 9600 |
| Visipoint15 | `Visipoint 15` | `/dev/ttyS4` @ 115200 | - |
| Default | Any unrecognized model of a supported board (fallback) | `/dev/ttyS3` @ 9600 | - |
| S3568 | `VersiV1s3568`, `VersiV2s3568`, `MuroDv1s3568`, `MuroDv2s3568`, `CanvasV2s3568`, `MuroM2-43-V3s3568` | - | - |
| RK3566 | `Zentron_5` | `/dev/ttyS3` @ 9600 | `/dev/ttyUSB0` @ 115200 |
| RK3576 | Any model containing `RK3576`, or `LT-ACCRK3576-poe` | `/dev/ttyS3` @ 9600 | `/dev/ttyUSB0` @ 115200 |
