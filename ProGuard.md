If your app enables code minification, add to `proguard-rules.pro`:

```proguard
-keep class com.lamasatech.kioskhardware.** { *; }
-keep class com.topjohnwu.superuser.** { *; }
-dontwarn kotlinx.parcelize.Parcelize
```
