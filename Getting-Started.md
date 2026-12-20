# Getting Started

Replay a short recording to try the decoder without radio hardware or an account.

## Before you start

- [Open DSDWeb](https://dsdweb.inteser.xyz/) in desktop **Chrome or Edge**.
  Windows 10/11 is the primary target. On mobile, the app opens the
  [Remote client](Sharing-a-Receiver#joining-from-either-kind-of-invite).
- The decoder needs **cross-origin isolation** for `SharedArrayBuffer`. The
  hosted app already sends the required headers. If you self-host, see
  [Deployment and hosting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).

If the Source panel warns about the browser, WebUSB, or cross-origin
isolation, work through [Troubleshooting](Troubleshooting) before continuing.

## Your first decode: I/Q replay

1. Save both files from the pinned dsd-neo P25 Phase 1 voice sample: the
   [I/Q data file](https://raw.githubusercontent.com/arancormonk/dsd-neo/da2d7fdfbd1d994d9ad3a364a18a981f1afe95b6/tests/fixtures/iq/p25p1_c4fm_vc.iq)
   and the [JSON sidecar](https://raw.githubusercontent.com/arancormonk/dsd-neo/da2d7fdfbd1d994d9ad3a364a18a981f1afe95b6/tests/fixtures/iq/p25p1_c4fm_vc.iq.json)
   (use **Save link as** if the browser opens the JSON as text).
2. In **Monitor → Source**, choose **I/Q replay** and load the two files in
   **Sidecar** and **Data**. Under **Decode → Mode**, choose **P25 Phase 1**.
3. Click **Start decode** and look for the voice call in **Calls** or **Event log**.
   Volume and mute are in **Audio**.

## Decode a WAV file

1. In **Monitor → Source**, choose **WAV file** and pick a recording of the
   digital radio signal, such as a discriminator-audio WAV. A recording of
   already-decoded speech does not contain the signal the decoder needs.
2. Under **Decode**, leave **Mode** on **Auto** unless you know the recording
   uses a specific protocol.
3. Click **Start decode**. Decoded calls, events and decoder logs appear in
   the Monitor view; set volume or mute in the **Audio** panel.
4. Click **Stop** when you are done.

## Good next steps

- See the [quick start for all five inputs](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/QUICK_START.md#sources)
  or [Inputs and Decoding](Inputs-and-Decoding) for live sources and trunking.
- Open [Heard](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/HEARD.md)
  to browse systems, talkgroups and radio IDs heard.
- Record decoded calls as WAV in the browser and play them back or download
  them from **Recordings**.
- To share a receiver, follow the [internet or offline LAN invite walkthrough](Sharing-a-Receiver).
