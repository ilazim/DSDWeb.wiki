# Getting Started

Replay a short recording to try the decoder without radio hardware or an account.

## Before you start

- [Open DSDWeb](https://dsdweb.inteser.xyz/) in desktop **Chrome or Edge**.
  Windows 10/11 is the primary target. On mobile, the app opens the
  [Remote client](Mobile-and-Android) for listening to an existing host.
- The decoder needs **cross-origin isolation** for `SharedArrayBuffer`. The
  hosted app already sends the required headers. If you self-host, see
  [Deployment and hosting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).
- You don't need microphone or USB permission to replay a file. Allow those only when setting up the relevant input. The app keeps lists and recordings in the current browser profile and site; [read what is stored or shared](Accounts-Keys-and-Privacy).
- For a browser Remote client, use a browser with WebRTC, WebCrypto, IndexedDB and Web Audio. It doesn't need WebUSB or the decoder's shared memory. See [browser coverage](Status-and-Roadmap#known-limits).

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

For a second check, replay the P25 Phase 1 [control-channel data](https://raw.githubusercontent.com/arancormonk/dsd-neo/da2d7fdfbd1d994d9ad3a364a18a981f1afe95b6/tests/fixtures/iq/p25p1_c4fm_cc.iq) and [its sidecar](https://raw.githubusercontent.com/arancormonk/dsd-neo/da2d7fdfbd1d994d9ad3a364a18a981f1afe95b6/tests/fixtures/iq/p25p1_c4fm_cc.iq.json) in the same mode. Look for a system identity in the readout and control events in the log. The control-channel sample need not produce speech. These are upstream public test files; see [fixture provenance and terms](https://github.com/arancormonk/dsd-neo/blob/da2d7fdfbd1d994d9ad3a364a18a981f1afe95b6/THIRD_PARTY.md).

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
- Open [Heard](Trunking-Lists-and-Heard#heard-and-excel-export)
  to browse systems, talkgroups and radio IDs heard.
- [Record decoded calls as WAV](Audio-and-Recordings#record-calls-in-the-browser), then play or download them from **Recordings**.
- Learn what the [plots, status and logs](Operating-the-Monitor) show while a signal is being decoded.
- To share a receiver, follow the [internet or offline LAN invite walkthrough](Sharing-a-Receiver).
