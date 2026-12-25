# Mobile and Android

Both clients connect to an existing [browser receiver](Sharing-a-Receiver). Your phone does not run the decoder or host an RTL-SDR.

| | Mobile web | Native Android preview |
| --- | --- | --- |
| **Open** | Open the invite in a compatible browser; no install. | Install the [published 0.3.0 debug prerelease APK](https://github.com/ilazim/DSDWeb/releases/tag/android-v0.3.0-preview) on Android 8+ (API 26). |
| **Join** | Open a link, scan its QR with the device camera, or paste the key in Remote. | Paste the link/key or use the in-app QR scanner. Camera permission is only needed to scan. |
| **Available views** | Production opens **Live** first; **Signal**, **Listen**, **History** and **Controls** depend on role and bandwidth. | **Live**, **Listen** and permission-gated **Signal**, **History** and **Controls**; playback has a notification player. |
| **Limits** | WebRTC, WebCrypto, IndexedDB and Web Audio are needed; [browser coverage](Status-and-Roadmap#known-limits) is limited. | No alerts, recording or waterfall history in 0.3.0. Native UDP TURN and TURN over TLS have not been tested. |

## Listen in the mobile browser

Open the invite in the same browser profile you will use to listen. If a page to connect opens, paste the key or link under **Connect with an invite**. After pairing, use **Live** for receiver status and current calls, **Signal** for allowed plots, **History** for allowed past activity, and **Listen** for audio, bandwidth and receive preferences. If a tab is absent, check both bandwidth and the role. If prompted, tap **Enable audio**. The hosted preview has the earlier mobile layout.

## Pair and reconnect in the Android app

1. Download the APK from the [0.3.0 prerelease](https://github.com/ilazim/DSDWeb/releases/tag/android-v0.3.0-preview). The release includes a SHA-256 checksum; this is a debug test build. An upgrade over an APK signed by the same key can retain saved access.
2. Ask the owner for an account-free invite with audio access. Paste the link or key, or tap **Scan invite QR**. For an offline LAN invite, Android must trust the bridge certificate. Leave **Browser origin** blank if the bridge serves the app; otherwise use the exact HTTPS origin provided by the bridge operator.
3. Tap **Start listening**. Audio starts if the host permits it and Android grants audio focus. Use **Listen** for audio and receive selection; choose **Full** if you want plots that your receiver and role support.
4. Tap **Disconnect** to stop. Return via the named receiver under **Saved authorisations**. For an interrupted first internet claim, use **Resume pending Internet invite** if shown. Saved access will not reconnect after host revocation or expiry.

The native app can continue playback after leaving its activity. The published 0.3.0 release notes cover emulator and local-mailbox testing. See the [0.3.0 pairing documentation](https://github.com/ilazim/DSDWeb/blob/android-v0.3.0-preview/apps/android/README.md) and [verification status](Status-and-Roadmap#what-was-verified).

Android 0.4.0 changes are merged on `remote-access` but have no published APK. The maintainer reports that handset pairing and upgrades, background playback and recovery, and Internet playback with a publicly reachable host worked on the preview build. That check did not use TURN. The [preview source and documentation](https://github.com/ilazim/DSDWeb/blob/remote-access/apps/android/README.md) describe the build. See the public [screenshot gallery](https://github.com/ilazim/DSDWeb/blob/main/README.md#screenshots) for mobile web and the published Android release.
