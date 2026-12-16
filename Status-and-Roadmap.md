# Status, Preview and Planned Features

See the repository's [production README](https://github.com/ilazim/DSDWeb/blob/main/README.md#what-works-by-branch)
and [preview README](https://github.com/ilazim/DSDWeb/blob/remote-access/README.md#try-the-preview)
for detailed feature lists.

## Production (`main`)

<https://dsdweb.inteser.xyz/> runs the browser decoder with all five
[input sources](Inputs-and-Decoding), local Monitor plots, trunk following,
WAV recordings and device-only key profiles. Replay was verified on the
production address in Chrome and Edge.

The **Heard** tab and five newer dark themes (including the Graphite default
for System dark) are on production only. Hosted sign-in, sync and receiver
sharing are unavailable on production.

## Hosted preview (`remote-access`)

<https://dsdweb-preview.lazim99.workers.dev> includes the core decoder and the
following preview features:

- **Share** and **Remote** with [one-invite internet and offline LAN pairing](Sharing-a-Receiver)
  ([#89](https://github.com/ilazim/DSDWeb/pull/89)), host-enforced roles,
  revocation, persistent bans, audit and control locks. Optional email
  sign-in and sync are enabled here.
- Role-gated remote controls, live data and audio, history, alerts, bandwidth
  modes and listener delay. Permitted clients can see remote waterfall,
  constellation and eye plots, see host-managed radio names, and browse,
  play or download host recordings.
- Multiple shared receivers, a host dashboard with receiver health and Wake
  Lock, recovery after USB faults, and a remote-only view on mobile browsers.

An earlier hosted Chrome fixture test covered internet sharing, Listener
permissions and revocation. For #89, the actual HTTPS bridge passed a
single-machine offline pairing and revocation test with outside-network
requests blocked.
Two-device offline LAN testing, live RF and wider internet testing, real
phones, and recovery from a physical USB fault still need verification.

## In development

- [Simultaneous in-span trunking (#34)](https://github.com/ilazim/DSDWeb/issues/34)
  and [per-client talkgroup selection (#53)](https://github.com/ilazim/DSDWeb/issues/53)
  are being developed together. Chrome and Edge fixture testing on an
  earlier combined checkout verified separate audio and call data for two
  listeners with overlapping calls. The integration [PR #94](https://github.com/ilazim/DSDWeb/pull/94)
  targets only `multi-decoder` and is still open. Neither site has these
  features; physical receiver validation is pending.
- TURN relay is deferred. See the [remote access roadmap](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md#milestones)
  and [issues](https://github.com/ilazim/DSDWeb/issues) for later work,
  including native clients, a headless host and wider browser support.
