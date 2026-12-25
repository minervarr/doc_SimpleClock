# Android alarms: manifest, JNI recipes, behaviour, verification

All Java API use is from C++ (`platform/android/`), on the glue thread, unless stated
otherwise.

Helpers come from `framework/vk_canvas/platform/android/jni_util.hh`:
- `JNIEnv* vce::platform::jni::env_for(android_app*)` attaches once and never detaches.
- `bool check_exc(JNIEnv*, const char* where)` logs and clears any pending exception, and returns true if there was one.

**Call `check_exc` after every JNI call. Delete local refs in loops.** The `android_app*`
comes from `Host::nativeApp()`; `app->activity->clazz` is the activity `jobject`.

## MainActivity

`android/app/src/main/java/io/nava/simpleclock/MainActivity.java`:

```java
package io.nava.simpleclock;

import android.content.Intent;
import io.nava.appshell.AppShellActivity;

/**
 * The app's only component (DECISIONS ADR-002).
 *
 * loadLibrary: NativeActivity dlopen()s the .so from native code, which never
 * registers it with the JVM — without this every native method of
 * AppShellActivity throws UnsatisfiedLinkError on the first frame.
 *
 * onNewIntent → setIntent: launchMode="singleTask" delivers the alarm's
 * PendingIntent to the RUNNING activity through onNewIntent; NativeActivity /
 * AppShellActivity don't store it, so getIntent() — which the native side reads —
 * would still return the launcher intent and the alarm would never ring.
 */
public class MainActivity extends AppShellActivity {
    static { System.loadLibrary("simple_clock"); }

    @Override
    protected void onNewIntent(Intent intent) {
        super.onNewIntent(intent);
        setIntent(intent);
    }
}
```

That is the whole file. Nothing else goes in it.

## Manifest

`android/app/src/main/AndroidManifest.xml`. M0 leaves out the exact-alarm permissions and
the `showWhenLocked`/`turnScreenOn` attributes; M1.4 adds them; M2.1 adds
`MANAGE_EXTERNAL_STORAGE`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- M1: exact alarms. USE_EXACT_ALARM (33+) is install-time for alarm clocks;
         SCHEDULE_EXACT_ALARM covers 31–32 (default-granted, revocable). -->
    <uses-permission android:name="android.permission.USE_EXACT_ALARM" />
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"
        android:maxSdkVersion="32" />

    <!-- M2 only: the in-app browser reads music with plain paths (ADR-011). -->
    <uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE"
        tools:ignore="ScopedStorage" />

    <application android:label="Clock" android:theme="@style/ClockTheme">
        <activity
            android:name="io.nava.simpleclock.MainActivity"
            android:exported="true"
            android:launchMode="singleTask"
            android:showWhenLocked="true"
            android:turnScreenOn="true"
            android:screenOrientation="portrait"
            android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|keyboardHidden|keyboard|navigation|uiMode|density|fontScale|locale|layoutDirection|touchscreen|colorMode"
            android:label="Clock">
            <meta-data android:name="android.app.lib_name" android:value="simple_clock" />
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

Why each piece is there:
- **`singleTask` plus the full `configChanges` list:** if the activity is ever recreated, `android_main` returns and the app dies mid-ring. This was learned in Matrix_Player.
- **The theme:** avoids a black flash during Vulkan start-up.
- **`showWhenLocked`/`turnScreenOn` (API 27+):** let the ring screen appear over the keyguard with the screen turned on.

## Schedule (alarm_scheduler.cc)

Get the context's class loader once, and cache `jclass` global refs for:
- `android/app/AlarmManager`
- `android/app/AlarmManager$AlarmClockInfo`
- `android/app/PendingIntent`
- `android/content/Intent`
- `io/nava/simpleclock/MainActivity`

Framework classes may use `FindClass` (the glue thread is attached through the activity,
but use the loader for safety). App classes **must** use the loader:

```cpp
jobject act    = app->activity->clazz;
jclass  actCls = env->GetObjectClass(act);
jobject loader = env->CallObjectMethod(act,
    env->GetMethodID(actCls, "getClassLoader", "()Ljava/lang/ClassLoader;"));
jclass  ldrCls = env->FindClass("java/lang/ClassLoader");
jmethodID loadClass = env->GetMethodID(ldrCls, "loadClass", "(Ljava/lang/String;)Ljava/lang/Class;");
jstring name   = env->NewStringUTF("io.nava.simpleclock.MainActivity");   // dots, not slashes
jclass mainCls = (jclass)env->NewGlobalRef(env->CallObjectMethod(loader, loadClass, name));
```

### Building the PendingIntent

```cpp
// Intent i = new Intent(act, MainActivity.class);
jobject intent = env->NewObject(intentCls,
    env->GetMethodID(intentCls, "<init>", "(Landroid/content/Context;Ljava/lang/Class;)V"), act, mainCls);
// i.setAction("io.nava.simpleclock.FIRE");  — makes the operation intent distinct from showIntent
// i.putExtra("clock_fire", std::to_string(atMs))
env->CallObjectMethod(intent,
    env->GetMethodID(intentCls, "putExtra", "(Ljava/lang/String;Ljava/lang/String;)Landroid/content/Intent;"),
    jKey, jVal);
// i.addFlags(FLAG_ACTIVITY_NEW_TASK 0x10000000 | FLAG_ACTIVITY_SINGLE_TOP 0x20000000)

// PendingIntent.getActivity(act, 0, i, FLAG_UPDATE_CURRENT 0x08000000 | FLAG_IMMUTABLE 0x04000000)
jmethodID getActivity = env->GetStaticMethodID(piCls, "getActivity",
    "(Landroid/content/Context;ILandroid/content/Intent;I)Landroid/app/PendingIntent;");
jobject op = env->CallStaticObjectMethod(piCls, getActivity, act, 0, intent, 0x08000000 | 0x04000000);
```

`showIntent` is the same, but with requestCode `1`, no extra and no action. The system
opens it when the user taps the alarm icon in the status bar.

### setAlarmClock / cancel

```cpp
jobject am = env->CallObjectMethod(act,
    env->GetMethodID(actCls, "getSystemService", "(Ljava/lang/String;)Ljava/lang/Object;"),
    env->NewStringUTF("alarm"));                         // Context.ALARM_SERVICE
// new AlarmManager.AlarmClockInfo(long triggerTime, PendingIntent showIntent)
jobject info = env->NewObject(infoCls,
    env->GetMethodID(infoCls, "<init>", "(JLandroid/app/PendingIntent;)V"), (jlong)atMs, show);
env->CallVoidMethod(am, env->GetMethodID(amCls, "setAlarmClock",
    "(Landroid/app/AlarmManager$AlarmClockInfo;Landroid/app/PendingIntent;)V"), info, op);
// cancel:
env->CallVoidMethod(am, env->GetMethodID(amCls, "cancel", "(Landroid/app/PendingIntent;)V"), op);
```

`setAlarmClock` throws `SecurityException` if exact alarms are not permitted. `check_exc`
catches it: log it, and set a flag so the UI shows the banner.

### canScheduleExactAlarms / settings screen

```cpp
if (android_get_device_api_level() >= 31) {
    jboolean ok = env->CallBooleanMethod(am, env->GetMethodID(amCls, "canScheduleExactAlarms", "()Z"));
}
// Open: new Intent("android.settings.REQUEST_SCHEDULE_EXACT_ALARM",
//                  Uri.parse("package:io.nava.simpleclock")); act.startActivity(i)
```

## Intent (intent_bridge.cc)

```cpp
// Intent i = act.getIntent(); String s = i.getStringExtra("clock_fire");
// if (s != null) { i.removeExtra("clock_fire"); return std::stoll(s); }
jobject i = env->CallObjectMethod(act, env->GetMethodID(actCls, "getIntent", "()Landroid/content/Intent;"));
jstring s = (jstring)env->CallObjectMethod(i,
    env->GetMethodID(intentCls, "getStringExtra", "(Ljava/lang/String;)Ljava/lang/String;"), jKey);
env->CallVoidMethod(i, env->GetMethodID(intentCls, "removeExtra", "(Ljava/lang/String;)V"), jKey);
// moveTaskToBack:
env->CallBooleanMethod(act, env->GetMethodID(actCls, "moveTaskToBack", "(Z)Z"), JNI_TRUE);
```

- The extra is an ASCII digit string, so `GetStringUTFChars` is safe here.
- For anything user-visible (labels, paths), convert through UTF-16 (`utf16_utf8.hh`), never `NewStringUTF`, because modified UTF-8 breaks emoji.
- Alternative: `app_shell/os/launch_intent.hh`'s `read_string_extra(app, "clock_fire")` reads the extra, but it does not remove it. Use our own bridge for take-and-remove.

## Audio on the alarm stream (alarm_sink.cc)

```cpp
AAudioStreamBuilder* b; AAudio_createStreamBuilder(&b);
AAudioStreamBuilder_setDirection(b, AAUDIO_DIRECTION_OUTPUT);
AAudioStreamBuilder_setFormat(b, AAUDIO_FORMAT_PCM_I16);
AAudioStreamBuilder_setChannelCount(b, fmt.channels);
AAudioStreamBuilder_setSampleRate(b, fmt.sampleRate);         // granted may differ → read back
AAudioStreamBuilder_setSharingMode(b, AAUDIO_SHARING_MODE_SHARED);
AAudioStreamBuilder_setPerformanceMode(b, AAUDIO_PERFORMANCE_MODE_NONE);
AAudioStreamBuilder_setUsage(b, AAUDIO_USAGE_ALARM);          // API 28 — the reason minSdk is 28
AAudioStreamBuilder_setContentType(b, AAUDIO_CONTENT_TYPE_SONIFICATION);
AAudioStreamBuilder_setErrorCallback(b, onError, this);       // sets disconnected_ flag only
AAudioStreamBuilder_openStream(b, &stream_); AAudioStreamBuilder_delete(b);
granted.sampleRate = AAudioStream_getSampleRate(stream_);
AAudioStream_requestStart(stream_);
// write: AAudioStream_write(stream_, data, frames, 100'000'000 /*ns*/)
```

- The volume follows the **alarm** volume slider, and it plays even when media is muted.
- Do not touch audio focus; that needs Java and is not needed for the alarm usage.
- The tone is rendered at the granted rate, so the tone never needs resampling.

## Behaviour matrix (what to expect, and what to verify in TESTING.md)

| Situation | setAlarmClock alarm | Our handling |
|---|---|---|
| App foreground | fires → onNewIntent | `checkFire` on focus/foreground |
| App backgrounded | fires → activity brought to front | warm path |
| Swiped from recents | process may die; the alarm stays | cold path |
| `adb shell am kill` / low-memory kill | the alarm stays | cold path |
| Doze / idle | exempt (alarm clock) | — |
| Screen locked/off | activity shows over the keyguard, screen on | `showWhenLocked`/`turnScreenOn` |
| **Force stop** | **alarm cleared** (OS) | rescheduled on the next open |
| **Reboot** | **alarm cleared** | rescheduled on the next open, with a notice (ADR-005) |
| Time/zone change | the alarm stays at an absolute time | rescheduled on the next foreground (ADR-010 gap) |
| Exact alarms revoked (31–32) | `SecurityException` | banner + settings |

## adb verification helpers

```bash
adb shell dumpsys alarm | grep -A3 io.nava.simpleclock      # is our alarm registered? when?
adb shell am kill io.nava.simpleclock                       # kill the process (background first: press Home)
adb shell input keyevent KEYCODE_POWER                      # screen off / lock
adb shell dumpsys deviceidle force-idle                     # force Doze (unforce: dumpsys deviceidle unforce)
adb logcat -s ClockMain:V AndroidHost:V simple_clock:V
adb shell run-as io.nava.simpleclock cat files/alarms.txt   # debug builds only
adb shell am start -n io.nava.simpleclock/.MainActivity --es clock_fire $(($(date +%s)*1000))  # simulate a fire
```
