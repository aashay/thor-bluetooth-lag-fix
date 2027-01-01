# Why Bluetooth game audio lags on the AYN Thor

This write-up explains the cause, the evidence and the fix. It also includes a bug report for AYN and
Qualcomm. **Confirmed** claims are backed by code, logs or measurements. **Inferred** claims are
likely but unproven.

Test setup: AYN Thor (Android 13, Snapdragon 8 Gen 2), Genki Waveform earbuds (aptX Adaptive),
December 2026.

## Summary

The Bluetooth radio isn't the problem. Qualcomm's aptX switcher, `com.qualcomm.qtil.aptxals`
(a system app, version 5.0.33), picks the aptX Adaptive **High Quality** profile for almost every game.
High Quality adds about 320 ms in the codec. In many apps it also inflates the app's audio buffer by
about 380 ms. **Gaming Mode** removes both penalties, but the switcher rarely picks it, and AYN ships
no visible way to change the setting.

**Update, December 31:** the switcher rarely picks Gaming Mode because of AYN's own settings app. It
attaches a system-wide equalizer that stops Android from giving any app a fast track, even when the
equalizer is off. The Odin 2 Portal doesn't get this equalizer, so its switcher works. See
[AYN's equalizer blocks the fast path](#ayns-equalizer-blocks-the-fast-path).

## Cause

1. **Confirmed.** On Auto-adjust, the switcher picks Gaming Mode only if the focused app's audio
   track runs on Android's FAST mixer. It never checks whether the app is a game. On the Thor,
   emulators, GeForce NOW and GameNative end up on normal tracks, so they get High Quality. Several
   of them ask for a fast track; AYN's equalizer makes Android refuse it (see below).
2. **Confirmed.** In High Quality, the Bluetooth stack logs
   `btif_av_get_audio_delay: Updating Aptx Adaptive specific delay: 3200` (320 ms). In Gaming Mode
   it logs `700` (70 ms).
3. **Confirmed.** AYN ships the switcher's per-app list empty. Qualcomm's settings screen,
   `com.qualcomm.qtil.aptxacu/.aptxacuSettingsActivity`, exists on the Thor but has no icon and no
   entry in Settings.
4. **Confirmed.** Android's standard low-latency switch doesn't work on the Thor's Bluetooth audio
   driver (`setLatencyMode(LOW) returned -38`), so the usual game path can't help.

## Why High Quality costs twice

Android sizes a normal app's audio buffer from the latency the output reports when its stream opens.
The Bluetooth output reports 341 ms when it opens in High Quality and 91 ms in Gaming Mode. Apps that
keep their buffer full therefore queue about 380 ms of extra sound in High Quality.

Hades II through GameNative:

| Output when the stream opened | App buffer | Reported output latency |
|---|---|---|
| Bluetooth, High Quality | 18,278 frames (381 ms) | 341 ms |
| Bluetooth, Gaming Mode | 5,772 frames (120 ms) | 91 ms |
| Thor speaker | 2,886 frames (60 ms) | 21 ms |

Switching modes mid-stream fixes the codec delay but not the buffer. **Gaming Mode must be on when
the sound starts.** GeForce NOW showed the same 381 ms buffer; NVIDIA's app isn't the cause.

## Measurements

A test app played a chirp and recorded it through the Thor's microphone. Each result is the median
of 20 detections, with an interquartile range under 0.2 ms.

| Output | Round trip | Compared with the speaker |
|---|---|---|
| Thor speaker, normal track | 199.9 ms | — |
| Thor speaker, FAST track | 58.0 ms | −142 ms |
| aptX Adaptive, High Quality | 520.9 ms | +321 ms |
| aptX Adaptive, Gaming Mode | 241.2 ms | +41 ms |

Listening tests matched: melonDS, Azahar and Hades II sounded in sync with Gaming Mode and late with
High Quality.

## AYN's equalizer blocks the fast path

*Added December 31, 2026. Same Thor and Genki Waveform earbuds, plus an Odin 2 Portal for comparison.*

### What happens

1. **Confirmed.** AYN's settings app, `com.odin.settings`, creates a system-wide equalizer when it
   starts. In `com/ro/settings/activity/equalizer/e.java`, a static initializer calls
   `new Equalizer(-1, 0)`. Session 0 means every app's audio. `SettingsApplication.onCreate` triggers
   it through `e.f()`.
2. **Confirmed.** The code runs only when `ro.product.model` is exactly `AYN Thor`. The Thor Lite and
   the Odin 2 Portal skip it.
3. **Confirmed.** The equalizer stays attached when it's turned off. AudioFlinger listed it on the
   Bluetooth output as registered but not enabled. Android logs
   `Equalizer: WARNING: attaching an Equalizer to global output mix is deprecated!` when it attaches.
4. **Confirmed.** While it's attached, Android refuses every fast-track request on the Bluetooth
   output. Apps fall back to normal tracks with bigger buffers, and the aptX switcher never sees a
   fast track, so Auto-adjust stays in High Quality.

### Evidence

Every row used the same Thor, the same earbuds and Auto-adjust. The test app asked for a fast track
(`PERFORMANCE_MODE_LOW_LATENCY`).

| Test | Equalizer attached? | Fast track granted? | Round trip |
|---|---|---|---|
| Test app, low-latency request | No | Yes, and the switcher picked Gaming Mode | 105.8 ms |
| Test app, low-latency request | Yes | No (`perf_granted=NONE`) | 423.1 ms |
| WatermelonDS, New Super Mario Bros. | No | Yes, and the switcher picked Gaming Mode | not measured |
| WatermelonDS, New Super Mario Bros. | Yes | No | not measured (423 ms reported) |

The 105.8 ms run came first, at 16:22. The dumps I saved from 17:06 on show no equalizer, and Android
granted the fast track, so it wasn't attached then either. The 423.1 ms run came after I re-attached
it at 17:27.

With the equalizer attached, the logs match a December 24 capture of the same game exactly.
WatermelonDS (through Oboe) requests low latency, and Android strips it:

```
AudioFlinger: createTrack_l(): mismatch between requested flags (00000104) and output flags (00000006)
AudioStreamTrack: open() flags changed from 0x00000104 to 0x00000000
AudioStreamTrack: open() perfMode changed from 12 to 10
```

Without the equalizer, the same request keeps the fast flag (`flags changed from 0x00000104 to
0x00000004`). DroidDeck (Hades II menu) also got a fast track, and the switcher picked Gaming Mode.

To reproduce, restart AYN's settings app with `adb shell am crash com.odin.settings`. It's a
persistent app, so Android restarts it, and AudioFlinger logs
`createEffect ... priority -1, sessionId 0` as the equalizer attaches.

### Odin 2 Portal comparison

The Portal's Bluetooth and audio files match the Thor's (395 of 397 files), although its kernel and
firmware builds differ. With the same
earbuds on Auto-adjust, it behaved like the Thor does without the equalizer:

| Test app | Odin 2 Portal | Thor, equalizer attached | Thor, no equalizer |
|---|---|---|---|
| Normal track | 520.8 ms | 520.7 ms | 520.7 ms |
| Low-latency request | 117.8 ms | 423.1 ms | 105.8 ms |

### What Gaming Mode does and doesn't fix

The Gaming Mode override fixes the codec delay for every app: 521 ms → 241 ms on a normal track. It
can't restore the fast track, so apps that ask for low latency still lose about 135 ms while the
equalizer is attached. With Gaming Mode on and no equalizer, the test app measured 105.5 ms.

### Still open

- **Confirmed.** The equalizer was missing for part of the day because the audio server had crashed
  and restarted the evening before (`TimeCheck timeout for IAudioFlinger::getParameters`, during
  Bluetooth profile testing). The restart wiped all audio effects. AYN's settings app creates the
  equalizer only once, when it starts, so it didn't come back until the app restarted. Without it,
  the Thor behaved exactly like the Portal.
- **Inferred.** The switcher seems to remember apps that used Gaming Mode before. After WatermelonDS
  had a fast track once, the switcher kept picking Gaming Mode for it even after the fast track was
  refused. On December 24, with no such history, it picked High Quality.
- There's no safe user fix. Removing the equalizer takes an audio server restart, which needs root.
  Restarting AYN's settings app or rebooting re-attaches it.

## Fix

1. Open `com.qualcomm.qtil.aptxacu/.aptxacuSettingsActivity` with the Thor Bluetooth Lag Fix app, any
   activity launcher, or adb:
   ```
   adb shell am start -n com.qualcomm.qtil.aptxacu/.aptxacuSettingsActivity
   ```
2. Tap **Set audio profile preference** and pick **Gaming Mode**. The setting survives reconnects and
   restarts (confirmed). To undo it, pick **Auto-adjust**.

To limit the change to chosen games, use **Set application audio profile preference** instead. The
per-app list only works for apps whose audio the switcher can see (see below).

The fix only applies to aptX Adaptive earbuds and headphones. AAC, SBC, LDAC and LE Audio devices
don't use this setting.

**Trade-off (confirmed in logs).** In Gaming Mode, the switcher sets Bluetooth to `SCAN_MODE_NONE`.
That may stop Bluetooth controllers from connecting while headphones play (inferred). Built-in
controls and USB controllers are unaffected.

## Known gaps

1. **Confirmed.** If the focused app has no audio playing, the switcher always picks High Quality.
   It ignores both the global setting and the per-app list.
2. **Confirmed.** The switcher checks only the first process it finds for the focused app.
   GeForce NOW plays sound from `com.nvidia.geforcenow:RemoteVideoProcess`, and GameNative plays it
   from a native PulseAudio process. The switcher often concludes these apps are silent, so it picks
   High Quality and flips back and forth, with a short dropout on each flip.
3. **Confirmed.** GeForce NOW keeps its audio buffer when the output changes, so a stream that started
   in High Quality stays slow until you start a new session. GameNative rebuilds its buffer when the
   output changes.
4. **Inferred.** A switch from High Quality to Gaming Mode during playback once silenced the earbuds
   until they reconnected.

**Workaround.** If a game still sounds late, reconnect your earbuds or headphones while the game is
open. For GeForce NOW, connect them before you start the game session.

## Don't disable the switcher

Don't run `pm disable-user com.qualcomm.qtil.aptxals`. It's a persistent system app, so Android
starts it anyway. With its components disabled, it crashes at boot
(`Tried to schedule job for non-existent component ... aptxalsNotify`), and Android's Rescue Party
reboots the device. Repeated crashes escalate toward a settings reset and a factory-reset prompt.
This happened during testing and was reversed immediately.

## Bug report for AYN and Qualcomm

**Title:** aptX Adaptive stays in High Quality for games. The switcher misses multi-process apps and
ignores the user's override.

**Steps:** Pair aptX Adaptive headphones. Open melonDS, Azahar, GeForce NOW or GameNative and play a
sound. Run `adb shell dumpsys activity service com.qualcomm.qtil.aptxals/.aptxalsService`. It reports
`HIGH_QUALITY`, and logcat shows `Aptx Adaptive specific delay: 3200`.

**Expected:** A gaming handheld uses Gaming Mode for games.

**Suggested fixes, in priority order:**
1. **AYN:** in `com.odin.settings`, don't attach `new Equalizer(-1, 0)` while the equalizer is off,
   and don't attach it to session 0 at all. Attach effects per app session instead. The global
   equalizer blocks every fast track on the Thor (see
   [AYN's equalizer blocks the fast path](#ayns-equalizer-blocks-the-fast-path)).
2. In `aptxalsAudioMonitor.checkFocusedProcess`, match audio by UID, covering every process of the app
   (including native children), not just the first process found.
3. Honour the user's global and per-app setting even when the app is briefly silent.
4. Default to Gaming Mode, or ship a per-app list, for the emulators and streaming apps the Thor is
   sold for. Treat `android:appCategory="game"` as a Gaming signal.
5. Add a Settings entry for the aptX screen, which already exists.
6. Optionally, implement `setLatencyMode` in the Bluetooth audio driver.

## Ruled out

- **Wi-Fi interference, A2DP offload and Bluetooth firmware.** Gaming Mode on the same hardware
  measured only 41 ms slower than the speaker.
- **NVIDIA and GameNative.** Their large buffers come from Android's sizing rule described above.

## Open questions

- **Answered December 31:** why the Odin 2 Portal feels faster. With aptX Adaptive, it's AYN's
  equalizer (above). With a Sony WH-1000XM6, the Thor had connected over LE Audio and the Portal over
  classic Bluetooth. On the same connection type, both measured the same.
- **Answered December 31:** LE Audio with the WH-1000XM6. On both devices, it measured about 280 ms
  on a normal track and about 142 ms on a low-latency track, roughly 110 ms faster than the best
  classic codec. But the headphones play about 0.8% slow and skip about 60 ms of audio every 8.4
  seconds, on the Thor and the Portal alike.
- How Bluetooth controllers behave with Gaming Mode always on.
