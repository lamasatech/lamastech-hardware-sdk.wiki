```kotlin
fun setStatusBar(context: Context, enable: Boolean): Int
```
Show or hide the status bar. `true` = show, `false` = hide.

---

```kotlin
fun setStatusBarDrag(enable: Boolean): Int
```
Enable or disable status bar pull-down. `true` = allow drag, `false` = disable.

---

```kotlin
fun setNavigationBar(enable: Boolean): Int
```
Show or hide the navigation bar. `true` = show, `false` = hide.

---

```kotlin
fun setGestureBar(enable: Boolean): Int
```
Enable or disable gesture navigation. `true` = enable, `false` = disable.

---

```kotlin
fun hideStatusBarAndDisableGestureBar(context: Context): Int
```
Convenience call for kiosk lockdown — hides the status bar, navigation bar, and gesture bar in
one call.

---

```kotlin
fun showStatusBarAndEnableGestureBar(context: Context): Int
```
Reverse of `hideStatusBarAndDisableGestureBar` — shows the status bar, navigation bar, and gesture
bar in one call.
