# CountdownView API Documentation

This document describes **all public APIs** exposed by the `cn.iwgang.countdownview` library:

- **Component**: `cn.iwgang.countdownview.CountdownView`
- **Runtime configuration**: `cn.iwgang.countdownview.DynamicConfig`
- **Timer utility**: `cn.iwgang.countdownview.CustomCountDownTimer`

Internal drawing helpers (`BaseCountdown`, `BackgroundCountdown`, `Utils`) are package-private and are **not** part of the public API.

---

## Installation

This project is published as a Gradle dependency (coordinates used in the upstream README):

```gradle
dependencies {
  implementation "com.github.iwgang:countdownview:2.1.6"
}
```

---

## Component: `CountdownView`

`CountdownView` is a `View` that draws a countdown timer using `Canvas`.

### Create in XML

Minimal:

```xml
<cn.iwgang.countdownview.CountdownView
    android:id="@+id/countdown"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />
```

Example (show day/hour/minute/second + custom suffixes):

```xml
<cn.iwgang.countdownview.CountdownView
    android:id="@+id/countdown"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:isHideTimeBackground="true"
    app:isShowDay="true"
    app:isShowHour="true"
    app:isShowMinute="true"
    app:isShowSecond="true"
    app:isShowMillisecond="false"
    app:timeTextSize="22sp"
    app:timeTextColor="#000000"
    app:isTimeTextBold="true"
    app:suffixGravity="bottom"
    app:suffixTextSize="12sp"
    app:suffixTextColor="#000000"
    app:suffixDay="d "
    app:suffixHour="h "
    app:suffixMinute="m "
    app:suffixSecond="s" />
```

Example (background “tiles” style):

```xml
<cn.iwgang.countdownview.CountdownView
    android:id="@+id/countdown"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:isHideTimeBackground="false"
    app:timeBgColor="#444444"
    app:timeBgRadius="6dp"
    app:isShowTimeBgDivisionLine="true"
    app:isShowTimeBgBorder="true"
    app:timeBgBorderColor="#22000000"
    app:timeBgBorderSize="1dp"
    app:timeTextColor="#FFFFFF"
    app:suffixTextColor="#666666" />
```

### Start/stop/pause/restart

#### `start(long millisecond)`

Starts the built-in countdown.

- **Input**: total duration in milliseconds. Values `<= 0` are ignored.
- **Tick resolution**:
  - If `isShowMillisecond == true`, internal tick interval is **10ms**.
  - Otherwise, internal tick interval is **1000ms**.
- When the countdown finishes, the view is set to `00` for all visible fields and `OnCountdownEndListener` is invoked (if set).

Kotlin:

```kotlin
val cv = findViewById<cn.iwgang.countdownview.CountdownView>(R.id.countdown)
cv.start(5 * 60_000L) // 5 minutes
```

Java:

```java
CountdownView cv = findViewById(R.id.countdown);
cv.start(5 * 60_000L);
```

### Common usage patterns

#### Avoid timer leaks in lists (RecyclerView/ListView)

If you start the internal timer (`start(...)`) for each row, recycled views can keep counting unless you stop them when a row is recycled.

Recommended pattern for lists:

- In `onBindViewHolder(...)`, prefer `updateShow(remainMs)` using a single shared timer/clock.
- In `onViewRecycled(...)`, call `stop()` as a safety net.

```kotlin
override fun onBindViewHolder(holder: VH, position: Int) {
  holder.countdown.updateShow(items[position].remainMs)
}

override fun onViewRecycled(holder: VH) {
  holder.countdown.stop()
}
```

#### Activity/Fragment lifecycle

- `CountdownView` calls `stop()` in `onDetachedFromWindow()`, so it will stop automatically when removed from the view hierarchy.
- If you hide/show the same view frequently (without detaching), use `pause()` / `restart()` yourself as needed.

#### `stop()`

Stops the internal countdown timer (if running).

Notes:
- `CountdownView` calls `stop()` automatically in `onDetachedFromWindow()`.

#### `pause()`

Pauses the internal countdown timer (if running). Use `restart()` to resume.

#### `restart()`

Resumes a paused internal countdown timer.

### Manual UI updates (bring-your-own-timer)

#### `updateShow(long ms)`

Updates the UI to show a provided “remaining time” value (milliseconds). This is useful if you:

- Run timing on a server and push remaining time to the client
- Keep your own timer that accounts for drift
- Bind countdowns inside lists and want tighter control

Example: update from a coroutine/handler (pseudo-code; schedule however you like):

```kotlin
cv.updateShow(remainMs)
```

Important behavior:
- `getRemainTime()` is updated to the `ms` you pass.
- Auto show/hide rules (day/hour) may trigger a layout recalculation (see “Auto show/hide” below).
- If you configured an interval callback via `setOnCountdownIntervalListener(...)`, it may fire from `updateShow(...)`.

#### `allShowZero()`

Immediately sets all fields to zero and redraws.

### State getters

- `int getDay()`: current displayed day value
- `int getHour()`: current displayed hour value
- `int getMinute()`: current displayed minute value
- `int getSecond()`: current displayed second value
- `long getRemainTime()`: last known remaining time in **milliseconds**

These reflect the most recent internal tick (`start(...)`) or manual update (`updateShow(...)`).

### Callbacks

#### Countdown end callback

```java
public interface OnCountdownEndListener {
    void onEnd(CountdownView cv);
}
```

Register:

```kotlin
cv.setOnCountdownEndListener { endedView ->
  // countdown ended; endedView == cv
}
```

#### Interval callback

```java
public interface OnCountdownIntervalListener {
    void onInterval(CountdownView cv, long remainTime);
}
```

Register:

```kotlin
cv.setOnCountdownIntervalListener(5_000L) { _, remain ->
  // called when remaining time crosses 5s boundaries
}
```

Notes:
- The callback fires based on remaining time decreasing past the specified `interval`.
- It triggers from both the internal timer (`start`) and manual updates (`updateShow`).

### Runtime customization

#### `dynamicShow(DynamicConfig dynamicConfig)`

Applies runtime configuration to the view.

- Any field set in `DynamicConfig` will be applied.
- Any field left unset (`null`) will be ignored.
- Some changes require a relayout; others only invalidate/redraw.
- Certain changes (show/hide second or millisecond) may restart the internal timer to adjust tick interval.

Example:

```kotlin
val config = DynamicConfig.Builder()
  .setTimeTextSize(20f)
  .setTimeTextColor(0xFF111111.toInt())
  .setSuffix(" : ")
  .setSuffixGravity(DynamicConfig.SuffixGravity.BOTTOM)
  .setShowDay(true)
  .setShowHour(true)
  .setShowMillisecond(false)
  .build()

cv.dynamicShow(config)
```

### Auto show/hide (day/hour)

If you **do not** explicitly set `app:isShowDay` and/or `app:isShowHour` in XML, `CountdownView` can automatically show/hide day and hour based on remaining time:

- Day becomes visible when `day > 0` and hidden again when `day == 0`
- Hour becomes visible when `(day > 0 || hour > 0)` and hidden again when both are `0`

If you set `app:isShowDay` or `app:isShowHour` explicitly, auto toggling for that unit is disabled.

### Days-to-hours conversion

`app:isConvertDaysToHours="true"` changes how remaining time is split:

- If **enabled**, `day` is not computed separately; total hours can exceed 24.
- If **disabled**, time is split into `day` and `hour (0..23)`.

Important limitation in this implementation:
- The XML attribute is only read when `app:isHideTimeBackground="true"` (non-background mode). If you need to convert days to hours at runtime, use `dynamicShow(...)` with `setConvertDaysToHours(true)`.

### Deprecated API

#### `customTimeShow(...)` (Deprecated)

```java
@Deprecated
public void customTimeShow(
  boolean isShowDay,
  boolean isShowHour,
  boolean isShowMinute,
  boolean isShowSecond,
  boolean isShowMillisecond
)
```

Use `dynamicShow(DynamicConfig)` instead.

---

## Runtime configuration: `DynamicConfig`

`DynamicConfig` is an immutable configuration object built via `DynamicConfig.Builder`.

### Builder fields (what you can configure)

All setters return the `Builder` to allow chaining.

#### Time text

- `setTimeTextSize(float sizeSp)`: time text size (**sp**)
- `setTimeTextColor(int color)`
- `setTimeTextBold(boolean isBold)`

#### Suffix text

- `setSuffixTextSize(float sizeSp)`: suffix size (**sp**)
- `setSuffixTextColor(int color)`
- `setSuffixTextBold(boolean isBold)`
- `setSuffix(String suffixAll)`: sets the same suffix for all units
- `setSuffixDay(String)`, `setSuffixHour(String)`, `setSuffixMinute(String)`, `setSuffixSecond(String)`, `setSuffixMillisecond(String)`
- `setSuffixGravity(int gravity)`: use `DynamicConfig.SuffixGravity.TOP|CENTER|BOTTOM`

#### Suffix margins (dp)

- `setSuffixLRMargin(float marginDp)`: sets both left/right margin for all suffixes
- `setSuffixDayLeftMargin(float)`, `setSuffixDayRightMargin(float)`
- `setSuffixHourLeftMargin(float)`, `setSuffixHourRightMargin(float)`
- `setSuffixMinuteLeftMargin(float)`, `setSuffixMinuteRightMargin(float)`
- `setSuffixSecondLeftMargin(float)`, `setSuffixSecondRightMargin(float)`
- `setSuffixMillisecondLeftMargin(float)`

#### Visibility of units

- `setShowDay(Boolean)`
- `setShowHour(Boolean)`
- `setShowMinute(Boolean)`
- `setShowSecond(Boolean)`
- `setShowMillisecond(Boolean)`

Notes:
- These are `Boolean` (nullable) on purpose: leaving a value `null` means “do not change”.
- If you hide seconds, milliseconds will be forced off.

#### Convert days to hours

- `setConvertDaysToHours(Boolean isConvert)`

#### Background configuration (only when `isHideTimeBackground="false"`)

Use `DynamicConfig.BackgroundInfo`:

```kotlin
val bg = DynamicConfig.BackgroundInfo()
  .setColor(0xFF444444.toInt())
  .setSize(36f)         // dp
  .setRadius(6f)        // dp
  .setShowTimeBgBorder(true)
  .setBorderColor(0x22000000.toInt())
  .setBorderSize(1f)    // dp
  .setBorderRadius(6f)  // dp
  .setShowTimeBgDivisionLine(true)
  .setDivisionLineColor(0x30FFFFFF.toInt())
  .setDivisionLineSize(0.5f) // dp

val config = DynamicConfig.Builder()
  .setBackgroundInfo(bg)
  .build()

cv.dynamicShow(config)
```

Notes:
- Background changes are ignored when `CountdownView` is in “hide background” mode (`app:isHideTimeBackground="true"`).

### `SuffixGravity`

`DynamicConfig.SuffixGravity` values:

- `TOP = 0`
- `CENTER = 1`
- `BOTTOM = 2`

---

## Timer utility: `CustomCountDownTimer`

`CustomCountDownTimer` is a `CountDownTimer`-like utility with:

- a small adjustment to tick scheduling (to avoid certain “last second” glitches)
- `pause()`/`restart()` support

### Create and use

```kotlin
val timer = object : CustomCountDownTimer(10_000L, 1_000L) {
  override fun onTick(millisUntilFinished: Long) {
    // ...
  }
  override fun onFinish() {
    // ...
  }
}

timer.start()
```

### Public methods

- `start()`: starts from the original `millisInFuture`
- `stop()`: stops and prevents further callbacks
- `pause()`: pauses (no callbacks) and records remaining time
- `restart()`: resumes after `pause()`
- `onTick(long millisUntilFinished)`: implement your per-tick behavior
- `onFinish()`: implement your completion behavior

### Threading note

`CustomCountDownTimer` uses an Android `Handler`. Create and use it on a thread with a prepared `Looper` (typically the main thread).

---

## XML attributes reference (`CountdownView`)

All attributes are declared in `library/src/main/res/values/attrs.xml` under the `CountdownView` styleable.

### Core behavior

- `app:isHideTimeBackground` (`boolean`, default `true`)
  - `true`: plain text mode
  - `false`: background “tiles” mode

- `app:isShowDay` (`boolean`)
- `app:isShowHour` (`boolean`)
  - If omitted, day/hour can auto show/hide based on remaining time.

- `app:isShowMinute` (`boolean`, default `true`)
- `app:isShowSecond` (`boolean`, default `true`)
- `app:isShowMillisecond` (`boolean`, default `false`)

- `app:isConvertDaysToHours` (`boolean`, default `false`)
  - See “Days-to-hours conversion” notes above.

### Time text style

- `app:isTimeTextBold` (`boolean`, default `false`)
- `app:timeTextSize` (`dimension`, default `12sp`)
- `app:timeTextColor` (`color`, default `#FF000000`)

### Suffix text style

- `app:isSuffixTextBold` (`boolean`, default `false`)
- `app:suffixTextSize` (`dimension`, default `12sp`)
- `app:suffixTextColor` (`color`, default `#FF000000`)
- `app:suffix` (`string`, default `":"` when no per-unit suffix is specified)
- `app:suffixDay`, `app:suffixHour`, `app:suffixMinute`, `app:suffixSecond`, `app:suffixMillisecond` (`string`)
- `app:suffixGravity` (`enum`: `top|center|bottom`, default `center`)
- `app:suffixLRMargin` (`dimension`, default `3dp`)
- Per-suffix margins (`dimension`):
  - `suffixDayLeftMargin`, `suffixDayRightMargin`
  - `suffixHourLeftMargin`, `suffixHourRightMargin`
  - `suffixMinuteLeftMargin`, `suffixMinuteRightMargin`
  - `suffixSecondLeftMargin`, `suffixSecondRightMargin`
  - `suffixMillisecondLeftMargin`

### Background “tiles” style (only when `isHideTimeBackground="false"`)

- `app:timeBgColor` (`color`, default `#FF444444`)
- `app:timeBgSize` (`dimension`, default: derived from time text width)
- `app:timeBgRadius` (`dimension`, default `0`)

- `app:isShowTimeBgDivisionLine` (`boolean`, default `true`)
- `app:timeBgDivisionLineColor` (`color`, default `#30FFFFFF`)
- `app:timeBgDivisionLineSize` (`dimension`, default `0.5dp`)

- `app:isShowTimeBgBorder` (`boolean`, default `false`)
- `app:timeBgBorderColor` (`color`, default `#FF000000`)
- `app:timeBgBorderSize` (`dimension`, default `1dp`)
- `app:timeBgBorderRadius` (`dimension`, default `0`)

