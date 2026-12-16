# Getting Started

> See the [user guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md)
> and the [quick start for all five inputs](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/QUICK_START.md).

## Before you start

- Open <https://dsdweb.inteser.xyz/> in desktop **Chrome or Edge**. The first
  target platform is Windows 10/11. No account is required to decode.
- The decoder needs **cross-origin isolation** for `SharedArrayBuffer`. The
  hosted app already sends the required headers. If you self-host, see
  [Deployment and hosting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).

If the Source panel warns about the browser, WebUSB, or cross-origin
isolation, work through [Troubleshooting](Troubleshooting) before continuing.

## Your first decode (WAV file)

1. In **Source**, choose **WAV file** and pick a recording you want to decode.
2. Under **Decode**, leave **Mode** on **Auto** unless you know the recording
   uses a specific protocol.
3. Click **Start decode**. Decoded calls, events and decoder logs appear in
   the Monitor view; set volume or mute in the **Audio** panel.
4. Click **Stop** when you are done.

## Good next steps

- See [Inputs and Decoding](Inputs-and-Decoding) for I/Q replay, live inputs,
  and trunking with channel maps and talkgroup lists.
- On production, watch the **Heard** tab for systems, talkgroups and radio IDs.
- Record decoded calls as WAV in the browser and play them back or download
  them from **Recordings**.
- To share a receiver with someone else, see the preview's
  [one-invite setup](Sharing-a-Receiver).
