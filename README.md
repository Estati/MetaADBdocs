# Meta Quest ADB Command Reference (Full List)

All commands below are run after `adb shell` — that prefix is omitted throughout unless a full line is shown for clarity.

## Get Property

```bash
getprop debug.oculus.[property]
```

Reads the current value of any `debug.oculus.*` property.

## Screen & Performance

| Command | Values | Description |
| --- | --- | --- |
| `setprop debug.oculus.refreshRate [value]` | Device-specific. Quest 1: `60`, `72`. Quest 2: `60`, `72`, `80`, `90`, `120`. Quest Pro: `72`, `80`, `90`. Quest 3 / 3S: `72`, `80`, `90`, `120`. Default `72`. | Override the screen refresh rate. Higher rates may require Experimental Features enabled in headset settings, depending on model/OS version. Officially documented. |
| `setprop debug.oculus.swapInterval [value]` | `1`, `2`, ... | Frame swap interval; often paired with `refreshRate` to force a rate to actually apply (e.g. 45Hz = 90Hz at swapInterval 2). |
| `setprop debug.oculus.textureWidth [value]` | Device-specific defaults. Quest 1: `1216`. Quest 2 / Pro: `1440`. Quest 3 / 3S: `1680`. | Override the default render texture width. Officially documented. |
| `setprop debug.oculus.textureHeight [value]` | Device-specific defaults. Quest 1: `1344`. Quest 2 / Pro: `1584`. Quest 3 / 3S: `1760`. | Override the default render texture height. Officially documented. |
| `setprop debug.oculus.cpuLevel [value]` | `0` (slowest) to `5` (fastest); default set by the running app | Override the app's default CPU clock level. |
| `setprop debug.oculus.gpuLevel [value]` | `0` (slowest) to `5` (fastest); default set by the running app | Override the app's default GPU clock level. Max CPU and max GPU level together are sometimes not both honored on the same build. |
| `setprop debug.oculus.adaclocks.force [value]` | `0` (disabled), `1` (enabled) | Force/disable adaptive clocking. |
| `setprop debug.oculus.phaseSync [value]` | `0` (disabled), `1` (enabled) | Toggle phase sync (frame pacing feature). |
| `setprop debug.oculus.foveation.level [value]` | `0` (off) to `4` (high top) | Foveated rendering quality at the edges of view. Higher = better performance, lower = better quality. |
| `setprop debug.oculus.foveation.dynamic [value]` | `0` (disabled), `1` (enabled, default in apps with dynamic FFR) | Disable to see your app at its highest configured foveation level. Officially documented. |
| `setprop debug.oculus.experimentalEnabled [value]` | `0` (disabled, default), `1` (enabled) | Enable access to experimental headset features (e.g. unlocks sample/experimental apps in SideQuest on Quest 3). |
| `setprop debug.oculus.forceChroma [value]` | `0` (disabled), `1` (enabled, default) | Toggle chromatic aberration correction. |
| `setprop debug.oculus.guardian_pause [value]` | `0` (disabled), `1` (enabled, default) | Toggle the Guardian boundary system. |
| `setprop debug.oculus.headsetOverride [value]` | `1` (enabled) | Unlocks overriding certain headset-level display/FOV values. Community-sourced, not officially documented. |
| `setprop debug.oculus.captureFovDegrees [value]` | degrees, e.g. `140` | Sets the FOV used for the flat mirrored/capture view. Community-sourced, not officially documented. |

Apply refresh rate changes (some launchers/tools do this after setting refreshRate):

```bash
input keyevent KEYCODE_SLEEP
input keyevent KEYCODE_WAKEUP
```

Example — widen capture/mirror FOV (community recipe, Quest 3):

```bash
setprop debug.oculus.headsetOverride 1
setprop debug.oculus.captureFovDegrees 140
setprop debug.oculus.eyeFovUp 70
setprop debug.oculus.eyeFovDown 70
setprop debug.oculus.eyeFovInward 70
setprop debug.oculus.eyeFovOutward 70
```

## Eye Field of View

```bash
setprop debug.oculus.eyeFovDown [number]
setprop debug.oculus.eyeFovUp [number]
setprop debug.oculus.eyeFovOutward [number]
setprop debug.oculus.eyeFovInward [number]
```

Adjust the rendered field of view per direction, per eye (in degrees).

## Screen Recording / Video Capture

| Command | Values | Description |
| --- | --- | --- |
| `setprop debug.oculus.screenCaptureEye [value]` | `0` (left), `1` (right), `2` (both/3D) | Which eye(s) to record. |
| `setprop debug.oculus.enableVideoCapture [value]` | `0` (default/stop), `1` (start) | Start/stop video capture. Officially documented. |
| `setprop debug.oculus.fullRateCapture [value]` | `0` (default, half rate), `1` (full rate) | Capture at full refresh rate instead of half. Officially documented. |
| `setprop debug.oculus.capture.fps [value]` | e.g. `30` | Recording frame rate. |
| `setprop debug.oculus.capture.width [value]` | `1024` (default) | Recorded video width. Officially documented. |
| `setprop debug.oculus.capture.height [value]` | `1024` (default) | Recorded video height. Officially documented. |
| `setprop debug.oculus.capture.bitrate [value]` | `5000000` (default, ~5Mbps) | Recorded video bitrate. Officially documented. |
| `setprop debug.oculus.videoBitrate [value]` | `5000000` / `15000000` / `25000000` | Alternate/legacy bitrate property seen on some older builds. Community-sourced. |
| `setprop debug.oculus.videoResolution [value]` | `1024`, `1536`, etc. | Alternate/legacy capture resolution property. Community-sourced. |

Example — enable 3D (both-eye) high-bitrate capture:

```bash
setprop debug.oculus.screenCaptureEye 2
setprop debug.oculus.capture.width 3840
setprop debug.oculus.capture.height 1920
setprop debug.oculus.capture.bitrate 40000000
```

Example — "potato mode" (minimal quality, smallest file size):

```bash
setprop debug.oculus.capture.bitrate 1000
setprop debug.oculus.capture.height 500
setprop debug.oculus.capture.width 500
```

Take an undistorted screenshot:

```bash
am startservice -n com.oculus.metacam/.capture.CaptureService -a TAKE_SCREENSHOT [--ei screenshot_height <value>] [--ei screenshot_width <value>]
```

## App SpaceWarp / Frame-Rate Debugging

Officially documented. Used to debug App SpaceWarp (AppSW) motion-vector rendering and swap behavior.

Show the motion-vector debug overlay (color-coded by object movement):

```bash
setprop debug.oculus.spaceWarpDebug 1
setprop debug.oculus.MVOverlay 4
setprop debug.oculus.MVOverlay.Alpha 0.8
input keyevent "KEYCODE_POWER"
input keyevent "KEYCODE_POWER"
```

Turn the overlay back off when done:

```bash
setprop debug.oculus.spaceWarpDebug 0
input keyevent "KEYCODE_POWER"
input keyevent "KEYCODE_POWER"
```

Force a 45/90 swap cadence before launching an app, to verify SpaceWarp is engaging:

```bash
setprop debug.oculus.sysPropDebug 1
setprop debug.oculus.swapInterval 2
input keyevent 26
```

Community members have also tried `debug.oculus.forceSpaceWarp` to force AppSW on regardless of app support. As of recent testing this does not reliably work — mentioned here for completeness but shouldn't be relied on.

## Headlock

Locks a render layer/element to the headset's view (rather than world space) and controls its distance along the Z axis. Not officially documented — values below are based on observed community usage.

| Command | Values | Description |
| --- | --- | --- |
| `setprop debug.oculus.headlock [value]` | `0` (off), `1`, `3` (an alternate "off" doesnt really work) | Headlock mode. `1` appears to enable/start headlocking; `3` is used as an end/alternate state in the sequence below. Exact mode meanings aren't officially documented. |
| `setprop debug.oculus.headlock.translation.z(or y) [value]` | float, e.g. `-0.5` to `-62.5`, or `1` | Distance offset (in meters) of the headlocked element along the Z or Y axis. Negative pushes it away from the viewer. |

Example — ramp the headlocked element's Z or Y distance out smoothly, then reset:

```bash
setprop debug.oculus.headlock 1

i=1
while [ $i -lt 125 ]; do
  setprop debug.oculus.headlock.translation.z -$(awk -v i=$i 'BEGIN {print i * 0.5}')
  i=$((i + 1))
done

setprop debug.oculus.headlock.translation.z 1
setprop debug.oculus.headlock 0
```

This steps `translation.z` from `-0.5` down to `-62.0` in 0.5m increments (a smooth animated push-out), then snaps it back to `1` and switches headlock to mode `3`.

## Overlay / Debug Stats

```bash
setprop debug.oculus.omms.enableGraph [true|false]
setprop debug.oculus.omms.enableStats [true|false]
```

`enableGraph` shows/hides a performance graph overlay; `enableStats` shows/hides a performance stats overlay.

## Proximity Sensor / Screen Timeout

Disable proximity sensor (keep screen on / prevent auto-sleep):

```bash
am broadcast -a com.oculus.vrpowermanager.prox_close [--ei duration <ms>]
```

Re-enable proximity sensor:

```bash
am broadcast -a com.oculus.vrpowermanager.automation_disable
```

## Keyboard / IME

Enable/disable the default Quest system keyboard:

```bash
ime enable com.oculus.vrshell/com.oculus.panelapp.keyboardv2.KeyboardInputMethodService
ime disable com.oculus.vrshell/com.oculus.panelapp.keyboardv2.KeyboardInputMethodService
```

Enable and switch to Gboard (after installing it):

```bash
ime enable com.google.android.inputmethod.latin/com.android.inputmethod.latin.LatinIME
ime set com.google.android.inputmethod.latin/com.android.inputmethod.latin.LatinIME
```

## Telemetry & System Services

Enable/disable Meta's background system packages, useful for reducing overhead/telemetry:

```bash
pm [enable|disable] com.oculus.unifiedtelemetry
pm [enable|disable] com.oculus.gatekeeperservice
pm [enable|disable] com.oculus.notification_proxy
pm [enable|disable] com.oculus.bugreporter
pm [enable|disable] com.oculus.os.logcollector
pm [enable|disable] com.oculus.appsafety
```

Disabling some of these (e.g. `appsafety`, `gatekeeperservice`) can affect stability or app compatibility — re-enable if you notice issues.

## Link / Air Link

Enable Link (wired):

```bash
am start "xrstreamingclient://?launch_location=ODH&alink=true&adaptiveSrcLatencyMs=100&maxAdaptiveSrcLatencyMs=400&posePerSecond=500&sessionId=ODH"
```

Disable Link:

```bash
am force-stop com.oculus.xrstreamingclient
```

Enable Air Link:

```bash
am broadcast -a "com.oculus.systemux.action.TOGGLE_AIRLINK" --ez enable_airlink 1
```

Disable Air Link:

```bash
am broadcast -a "com.oculus.systemux.action.TOGGLE_AIRLINK" --ez enable_airlink 0
```

## App / Process Management

```bash
am kill-all
am force-stop com.my.app.package
monkey -p com.package.name -c android.intent.category.LAUNCHER 1
```

`am kill-all` kills all background processes. `am force-stop` force-stops a specific app. `monkey -p ... -c android.intent.category.LAUNCHER 1` launches an app by package name.

Outside the `adb shell` prefix, run directly from your PC terminal:

```bash
adb install -r app.apk
adb -s <serial> install app.apk
adb connect <host>:<port>
adb devices
adb uninstall com.package.name
adb pull /sdcard/path ./local/path
adb push ./local/path /sdcard/path
adb logcat
```

`-s <serial>` targets a specific device when multiple are connected (`-d` = all USB, `-e` = all remote/emulator). `adb connect` only supports one-to-one Wi-Fi connections.

## Other

Nearly all standard Android `adb shell` commands also work on Quest, since it's Android under the hood — including `pm list packages`, `dumpsys`, `input keyevent`, and `settings get/put`.

Sources drawn on for this list:

- Meta's official docs: https://developers.meta.com/horizon/documentation/native/android/ts-systemproperties/
- https://gist.github.com/t-34400/3bc5f81d9e40b69072c99d5d640b5c89
- https://gist.github.com/Pulimet/5013acf2cd5b28e55036c82c91bd56d8
- https://github.com/twhlynch/Web-ADB-Menu
- https://github.com/EloiStree/CodeAndQuestsEveryDay/wiki/AdbCommands
- XDA Forums thread on Quest 2 ADB tricks

**Important caveats**

- Only a handful of `debug.oculus.*` properties (marked "officially documented" above) are confirmed by Meta's own developer docs. Everything else — including `headlock`, `headsetOverride`, `captureFovDegrees`, `omms.*`, `adaclocks.force`, `phaseSync`, and the alternate video-capture props — is community-discovered/reverse-engineered, not published by Meta. Behavior can vary or break between Horizon OS updates.
- Default values, and which refresh rates/resolutions are even valid, differ by headset model (Quest 1 / 2 / Pro / 3 / 3S). Check with `getprop` after setting.
- Changes made with `setprop` do not persist across a reboot.
- There is no single authoritative "full list" of every `debug.oculus.*` property. Meta hasn't published one, and this list represents everything findable across official docs, developer gists, and community trial-and-error as of today.
