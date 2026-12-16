# Status, Preview and Planned Features

This page keeps three things separate: what is deployed, what is preview-only,
and what is planned. The canonical status and roadmap live in the repository
[README](https://github.com/ilazim/DSDWeb/blob/main/README.md#roadmap) — if
this page and the README ever disagree, the README wins.

## Deployed on `main`

- dsd-neo compiled to WebAssembly, running in a browser worker: Auto, P25
  Phase 1/2, DMR, NXDN48/96, D-STAR, YSF, dPMR, M17, EDACS, ProVoice and
  TETRA (I/Q only) presets.
- Inputs: WAV file, I/Q replay, microphone, RTL-SDR over WebUSB, and the
  local network bridge — see [Inputs and Decoding](Inputs-and-Decoding).
- Monitor with system/site readout, calls, logs, spectrum/waterfall and
  signal-quality views, themes, and trunk following with channel maps,
  talkgroup lists and in-band follow.
- Heard tab (systems, talkgroups and radio IDs heard, with clear/encrypted/
  mixed flags), a position map, local WAV recordings, and device-only key
  profiles.
- The live site is <https://dsdweb.lazim99.workers.dev> (desktop Chrome or
  Edge; Windows 10/11 is the first target). Merges to `main` that pass the
  checks deploy automatically.

## Built in, but not enabled on the live site

Optional account sign-in and sync of channel maps and talkgroup lists is
built into the code but **not yet enabled on the live site**. The app works
without an account either way — see
[Accounts, Keys and Privacy](Accounts-Keys-and-Privacy).

## Preview only

A preview build of the `remote-access` branch is available at
<https://dsdweb-preview.lazim99.workers.dev>. See the
[preview branch README](https://github.com/ilazim/DSDWeb/blob/remote-access/README.md)
for current receiver-sharing features and test status.

## Planned, not deployed

- **Sharing a receiver with other users (remote access).** Planned and
  described as a roadmap in
  [`docs/remote-access.md`](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md),
   on `main`. It is not part of the production app today.
- **More platforms and browsers.** macOS, Linux, Android, Firefox and Safari
  come later; the first target is Windows 10/11 with desktop Chrome or Edge.
- Further planned work is tracked in the
  [README roadmap](https://github.com/ilazim/DSDWeb/blob/main/README.md#roadmap)
  and in [issues](https://github.com/ilazim/DSDWeb/issues). Check there for
  current priorities instead of relying on older summaries.
