# Klon Demo 1.9

Klon is a live electronic instrument for Android, Windows and iOS. Start a loop, move a note, and change the sound while the rhythm keeps playing. The demo gives you **45 minutes per session** and lets you save your work when the timer runs out.

## Download

| Platform | Download | Requirements |
| --- | --- | --- |
| Android | [Get the APK · 2.3 MiB](https://github.com/rajkostojanovic/Klon-Demo/releases/download/v1.9/Klon-Demo-1.9-Android.apk) | Android 9 or later, ARMv7 or ARM64, up-to-date Android System WebView |
| Windows | [Get the ZIP · 218 MiB](https://github.com/rajkostojanovic/Klon-Demo/releases/download/v1.9/Klon-Demo-1.9-Windows-x64.zip) | Windows x64 |
| iOS preview | [Get the unsigned IPA](https://github.com/rajkostojanovic/Klon-Demo/releases/download/v1.9/Klon-Demo-1.9-iOS18-unsigned.ipa) | iOS 18 or later, personal signing required |

Use the links above or visit [Releases for downloads and SHA-256 checksums](https://github.com/rajkostojanovic/Klon-Demo/releases/tag/v1.9). GitHub’s **Code → Download ZIP** contains only this guide.

**Android** — Open the APK on your device and choose **Install**. If prompted, allow installation from the app you used to open the APK. You can turn that permission off again afterward. Klon Demo can run alongside the full version of Klon.

**Windows** — Extract the entire ZIP and open **Klon Demo.exe**. Keep the `_internal` folder beside it. No installer or separate Python installation is needed.

## iOS 18 and later · Preview

### Install from a Windows PC

The IPA requires signing. You can use AltStore Classic with a free Apple Account.

1. Follow the [AltServer Windows setup guide](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) to install iTunes and AltServer on your PC.
2. Connect your unlocked iPhone or iPad by USB, trust the computer and enable Wi-Fi sync in iTunes.
3. In the Windows system tray, choose **AltServer → Install AltStore** and select your device. Sign in when prompted.
4. On the device, trust your developer profile under **Settings → General → VPN & Device Management**. Enable **Developer Mode** under **Settings → Privacy & Security** and restart when prompted.
5. On the device, [download the Klon Demo IPA](https://github.com/rajkostojanovic/Klon-Demo/releases/download/v1.9/Klon-Demo-1.9-iOS18-unsigned.ipa) to Files. Open **AltStore → My Apps → +** and select the IPA. Keep AltServer running during installation.

With a free Apple Account, [refresh your apps](https://faq.altstore.io/altstore-classic/your-altstore) before seven days have passed. Connect to the same Wi-Fi network as the PC running AltServer and tap **My Apps → Refresh All**.

### Sessions and project files

The 45-minute session includes time spent paused or in the background. When the session ends, save your project in Files. Quit the app from the app switcher and reopen it for another session.

This preview uses the system audio output. Separate headphone preview and ZIP project bundles are unavailable. Save projects as JSON and keep the original sample files so you can locate them again when reopening. Tested on an iPhone 16 Pro simulator running iOS 18.5. Physical device playback and installation still need verification.

## Play your first loop

1. Lower your speaker volume and press **Play**. The example starts with two parts, **Short events** and **Long events**.
2. Select **Delta** above Short events. Drag a note to change its timing and pitch, or tap an empty spot on the graph to add one. Press **TAP** to hear the selected note.
3. Choose **Edit** in **Alpha** and adjust the base frequency. The rhythm stays in place as the sound changes.
4. Open **Playback Method** to adjust volume and pan. New structures start silent, so raise **Volume** in Delta or Playback Method to bring them in.

For a second example, open **••• → Alpha Forge**. Save any edits you want to keep first.

## Save and resume

The timer runs from launch, including while playback is paused. When the session ends, the audio fades and **Save project as…** remains available. Choose **Close demo**, reopen Klon Demo, and use **Open** to continue with your saved `.epsilon.json` project.

You can move projects between Android and Windows. Keep any imported recordings with the project and use **Locate sample** if a file has moved.

## Tested on Android

The published APK ran on a **Vivax TPC-102 4G** with Android 9 and 32-bit ARM. On-device tests covered playback, two simultaneous touches, live note and frequency changes, muting, TAP, pitch envelopes, and sample playback. See the [1.9 test notes](https://github.com/rajkostojanovic/Klon-Demo/releases/tag/v1.9) for audio measurements and the accelerated session test.