# Getting Started

> The full step-by-step guide is the
> [user guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md)
> in the repository. For more project documentation, see the
> [repository README](https://github.com/ilazim/DSDWeb/blob/main/README.md).

## Before you start

- Use desktop **Chrome or Edge** on a secure page. The first target platform
  is Windows 10/11; other browsers and operating systems come later — see
  [Status, Preview and Planned](Status-and-Roadmap).
- The decoder needs **cross-origin isolation** (the `SharedArrayBuffer`
  headers). The hosted app at <https://dsdweb.lazim99.workers.dev> already
  sends them. If you self-host, see [DEPLOY.md](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).
- No account is required. Everything works locally in the browser first.

If the Source panel warns about the browser, WebUSB, or cross-origin
isolation, work through [Troubleshooting](Troubleshooting) before continuing.

## Your first decode (WAV file)

1. In **Source**, choose **WAV file** and pick a recording you want to decode.
2. Under **Decode**, leave **Mode** on **Auto** unless you know the recording
   uses a specific protocol.
3. Click **Start decode**. Decoded calls, events and decoder logs appear in
   the Monitor view; set volume or mute in the **Audio** panel.
4. Click **Stop** when you are done.

## Live inputs

Live sources are started from a user gesture, and some need permission first:

- **Microphone** (line-in or a virtual audio cable): allow microphone access
  and pick a device. See [Inputs and Decoding](Inputs-and-Decoding).
- **RTL-SDR**: connect the dongle, choose it in the device list (or request a
  new device), set frequency/gain/sample rate, then **Connect**. RTL-SDR
  requires WebUSB.
- **Network bridge**: start the bridge and its upstream receiver first, then
  enter the bridge URL and the pairing token it printed. Full steps are in
  the bridge documentation linked from
  [Inputs and Decoding](Inputs-and-Decoding).

For trunked systems, you may also need a channel map and/or talkgroup list —
see the trunking section of [Inputs and Decoding](Inputs-and-Decoding).

## Good next steps

- Watch the **Heard** tab to see systems, talkgroups and radio IDs heard.
- Record decoded calls as WAV in the browser and play them back or download
  them from **Recordings**.
- Read [Accounts, Keys and Privacy](Accounts-Keys-and-Privacy) before storing
  decryption keys: they stay on this device only.
