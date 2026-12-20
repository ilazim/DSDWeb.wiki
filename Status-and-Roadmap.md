# Production, Preview and Known Limits

## Production

[The production app](https://dsdweb.inteser.xyz/) runs the `main` release.
[Release #122](https://github.com/ilazim/DSDWeb/pull/122) brought receiver
sharing to production alongside Heard, themes and the responsive desktop
layout. See the [production feature list](https://github.com/ilazim/DSDWeb/blob/main/README.md#what-works).

- **Monitor** has all five [input sources](Inputs-and-Decoding), signal plots,
  trunking and local WAV recordings. **Heard** lists systems, talkgroups and
  radio IDs. Graphite is the default theme for System dark.
- **Share** and **Remote** support account-free, [role-based internet and
  offline LAN invitations](Sharing-a-Receiver). Mobile opens the Remote
  client view. Optional sign-in and sync are controlled separately by the
  [deployment settings](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md#cloudflare-workers-current-host).

## Hosted preview

[The separate preview app](https://dsdweb-preview.lazim99.workers.dev/) runs
the `remote-access` branch and is used for release testing.

## What was verified

- **Browser replay and pairing:** P25 replay was verified on the production
  address in Chrome and Edge. Release verification also covered account-free
  invite pairing and revocation with replay, and LAN pairing between a phone
  and a computer.
- **Live DMR:** [#34](https://github.com/ilazim/DSDWeb/issues/34) verified that
  the control channel continued decoding during voice calls at a fixed tuner
  center. [#53](https://github.com/ilazim/DSDWeb/issues/53) verified that each
  of two account-free listeners with disjoint talkgroup permissions received
  audio for its own allowed talkgroup only.
- **Synthetic replay:** overlapping calls on distinct carriers and listener
  filtering through a reconnect were verified separately with test fixtures.

## Known limits

- **Internet sharing:** across different networks, plan for at least one
  peer with a publicly reachable IP address. This doesn't guarantee a direct
  connection; sharing isn't reliable when neither peer is reachable, for
  example behind restrictive NAT or carrier-grade NAT. TURN relay (coturn)
  has not shipped. See the [direct WebRTC limitation](https://github.com/ilazim/DSDWeb/issues/116).
  [Offline LAN pairing](Sharing-a-Receiver#on-a-lan-without-internet) has no
  public-IP requirement.
- **Live P25:** in-span voice following has yet to be verified on air.

See the [project issue tracker](https://github.com/ilazim/DSDWeb/issues) for
open work and known problems.
