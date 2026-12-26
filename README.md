# Snapmaker U1 Wear OS Watch Face by twDragon

Check a print from your wrist. The watch face shows progress and cavity temperature. Tap the ring to open **twDragon U1 Monitor** for a camera view, job details and optional alerts.

![Watch face and U1 Monitor simulation](cover.png)

**Free Google Play closed beta** · Wear OS 5 or later · Two watch apps · No companion phone app required

## Try it on your watch

1. Join [twDragon Testers](https://groups.google.com/g/twdragon-testers) using the Google account on your watch.
2. Accept both invitations for [U1 Watch Face](https://play.google.com/apps/testing/com.twdragon.u1face) and [U1 Monitor](https://play.google.com/apps/testing/com.twdragon.u1printer).
3. Install [the watch face](https://play.google.com/store/apps/details?id=com.twdragon.u1face) and [the monitor](https://play.google.com/store/apps/details?id=com.twdragon.u1printer). If your phone shows an incompatibility warning, select the watch as the install target or use Google Play on the watch.
4. Open U1 Monitor on a trusted local network. Enter the printer’s Moonraker address, including the port if needed. Leave the camera field blank to try the default U1 snapshot endpoint. Keep the printer and camera off the public internet.
5. Select the watch face. In its editor, assign **Snapmaker U1 print** to the ring. Choose a color theme and temperature units.

## Follow a print

![Simulated print cycle in regular and always-on modes](print-cycle.gif)

The ring sweeps clockwise from 7 o’clock at 0% through noon at 50% to 5 o’clock at 100%. Always-on mode keeps the ring, time, date and battery on black. Wear OS controls refresh timing, so the dial can lag behind the open monitor.

| Gesture | What opens |
| --- | --- |
| Tap the clock | Timer |
| Tap the date, heart rate, steps, weather or battery | Corresponding watch app, where supported |
| Tap the print ring or printer panel | U1 Monitor |
| Swipe from right to left on the camera screen | Progress, estimated time left, layers, nozzle, bed and cavity temperatures |
| Swipe from left to right on the camera screen | Printer settings |

The monitor reads Moonraker over local Wi-Fi. It sends no print control commands. The camera refreshes JPEG snapshots while open. Missing sensor values appear as dashes.

## U1 Monitor 0.2.1 · build 4

The status screen, background monitor and watch face now share the latest printer reading. Opening print details requests a dial refresh when progress changes, even with printer alerts off. A delayed response cannot overwrite a newer sample. If a query fails, the dial provider can reuse a reading up to 90 seconds old.

For frequent background updates, enable printer alerts. Wear OS controls when the dial redraws. With alerts off and the monitor closed, progress can lag by several minutes. The watch face stays at 0.1.2. Google Play availability depends on the closed-test rollout.

## U1 Monitor 0.2

During calibration the monitor shows **Preparing** and the slicer's estimated print duration. Once printing starts, the screen shows estimated time left. A dash means the monitor does not have enough information yet.

When you open the monitor, it checks a small [version file](https://2wdragon.github.io/Snapmaker-U1-Wear-OS-by-twDragon/monitor-version.txt) on GitHub Pages. **Update** opens Google Play on the watch. **Later** postpones the reminder for that version for 24 hours. **Check for updates** in settings checks immediately. The printer still works offline on your local network.

Version 0.1 has no built-in reminder. For the first update, use the Play Store on your watch or enable automatic updates. Availability depends on Google Play rollout and your testing account.

[Privacy policy](https://2wdragon.github.io/Snapmaker-U1-Wear-OS-by-twDragon/privacy.html)

## Feature walkthrough

[Watch the narrated walkthrough in English (2:23, MP4)](https://2wdragon.github.io/Snapmaker-U1-Wear-OS-by-twDragon/walkthrough-en.mp4)

[Hebrew video with music (2:23, MP4)](walkthrough-he.mp4)

[English GIF](walkthrough.gif) · [מדריך בעברית](walkthrough-he.gif)

![Simulated watch settings, shortcuts and alerts](walkthrough.gif)

The images and animations use simulated readings. The walkthroughs show Watch Face 0.1.2 and Monitor 0.2. The 0.2.1 changes affect refresh behavior.

## Alerts

Enable printer alerts in U1 Monitor and grant notification permission. The watch checks the printer about every 15 seconds for starts, pauses, completion, cancellation, errors and lost connections. Monitoring uses additional battery. Try **Test alert in 4s** while wearing the watch. Do Not Disturb, charging and off-wrist detection can suppress notifications or popups. Reopen the monitor after a reboot or update.

## Build from source

[Download the full source code](Snapmaker-U1-Wear-OS-by-twDragon.zip) and extract the ZIP. Open the extracted folder in Android Studio with JDK 17 and Android SDK 35. Run `gradlew.bat assembleDebug` on Windows or `./gradlew assembleDebug` on macOS or Linux.

- `face/` contains the Watch Face Format resources.
- `printer/` contains the Kotlin monitor, camera, alerts and complication data provider.

Install both debug APKs on a development watch. Debug builds and Google Play builds use different signing keys.

## Feedback and license

Please [open an issue](https://github.com/2wDragon/Snapmaker-U1-Wear-OS-by-twDragon/issues) with your Wear OS version and steps to reproduce the problem. Remove private addresses, camera images and personal data from screenshots.

Original code is available under the [MIT License](LICENSE). DSEG7 Classic Bold and Nunito retain their respective [DSEG](DSEG-LICENSE.txt) and [Nunito](nunito_license.txt) licenses.

An independent community project by twDragon for Snapmaker U1 owners.
