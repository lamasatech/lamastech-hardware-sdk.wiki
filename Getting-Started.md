## Repository Structure

- [`app/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/app) — the SDK sample app: device management, display, LEDs, GPIO, network, package/launcher management, and RFID/QR.
- [`camera-sample/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/camera-sample) — a separate sample for camera preview, face detection, mic input, and media playback.
- [`sample-apk/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/sample-apk) — latest built APKs for both samples above (`hardware-sample-<version>.apk`, `camera-sample-<version>.apk`).
- For the SDK library itself (`kioskhardware-lib-<version>.aar`), check the [latest Release](https://github.com/lamasatech/lamastech-hardware-sdk/releases/latest).

---

## How to Add Lib to Your Project

1. Download the latest AAR from the [Releases page](https://github.com/lamasatech/lamastech-hardware-sdk/releases/latest) — each release attaches `kioskhardware-lib-<version>.aar` as a downloadable asset. Place it in your app's `libs/` directory. To build the [`app/`](https://github.com/lamasatech/lamastech-hardware-sdk/tree/master/app) sample, save it as `app/libs/kioskhardware-release.aar`.
2. In `settings.gradle.kts`, add the JitPack repository:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

3. In your app's `build.gradle.kts`, add the SDK and the libraries it uses:

```kotlin
dependencies {
    implementation(files("libs/kioskhardware-lib-<version>.aar"))
    implementation("com.github.topjohnwu.libsu:core:6.0.0")
    implementation("com.github.topjohnwu.libsu:service:6.0.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.1")
    implementation("com.google.code.gson:gson:2.11.0")
    implementation("androidx.work:work-runtime-ktx:2.9.0")
    implementation("androidx.constraintlayout:constraintlayout:2.2.0")
}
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
