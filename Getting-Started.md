## Repository Structure

- [`app/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/app) — the SDK sample app: device management, display, LEDs, GPIO, network, package/launcher management, and RFID/QR.
- [`camera-sample/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/camera-sample) — a separate sample for camera preview, face detection, mic input, and media playback.
- [`sample-apk/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/sample-apk) — latest built APKs for both samples above (`hardware-sample-<version>.apk`, `camera-sample-<version>.apk`).
- For the SDK library itself (`kioskhardware-release.aar`), check the [latest Release](https://github.com/lamasatech/lamastech-hardware-sdk/releases/latest).

---

## How to Add Lib to Your Project

1. Download the latest AAR from the [Releases page](https://github.com/lamasatech/lamastech-hardware-sdk/releases/latest) — each release attaches `kiosk-hardware-lib-<version>.aar` as a downloadable asset. Place it in your app's `libs/` directory, renamed to `kioskhardware-release.aar` (or update the path below to match the downloaded filename).
2. Inside `build.gradle` add:

```kotlin
implementation(files("libs/kioskhardware-release.aar"))
```

3. Add `libsu` **6.0.0**, which the SDK needs from 0.3.0. If your app already uses 5.x, update it together with the SDK. It is hosted on JitPack, so add `maven { url = uri("https://jitpack.io") }` to your repositories:

```kotlin
implementation("com.github.topjohnwu.libsu:core:6.0.0")
implementation("com.github.topjohnwu.libsu:service:6.0.0")
```

4. Create an `App` class to initialize the SDK:

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        DeviceManager.instance?.init(this)
    }
}
```

Or you can use AndroidX Startup:

```kotlin
class MainStartup : Initializer<Unit> {
    override fun create(context: Context) {
        DeviceManager.instance?.init(context)
    }

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}
```

---

## How to Use

```kotlin
DeviceManager.instance?.device?.// ANY Function
```

We recommend using the Device object with dependency injection:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
class AppModule {
    @[Singleton Provides]
    fun provideDevice(): Device {
        return DeviceManager.instance?.device!!
    }
}
```
