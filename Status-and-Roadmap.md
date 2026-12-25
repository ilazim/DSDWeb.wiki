# Production, Preview and Known Limits

Snapshot checked 26 December 2026. This page distinguishes public web deployments, the native APK release and development work. See [build and release resources](Building-and-Contributing) for source and setup.

## Production

[The production app](https://dsdweb.inteser.xyz/) runs the `main` release.
[Release #122](https://github.com/ilazim/DSDWeb/pull/122) brought receiver
sharing to production alongside Heard, themes and the responsive desktop
layout. Production also includes in-app group list creation, Heard workbook
export, the role-aware mobile Remote redesign with **Live** first, and opt-in
**Simultaneous trunking**.

Maintained guides: [operating guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md) ·
[Heard](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/HEARD.md) ·
[Trunking and lists](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TRUNKING_AND_LISTS.md) ·
[Quick start and mobile Remote](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/QUICK_START.md) ·
[Troubleshooting and browser support](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TROUBLESHOOTING.md) ·
[production overview](https://github.com/ilazim/DSDWeb/blob/main/README.md).

- **Monitor** has all five [input sources](Inputs-and-Decoding), signal plots,
  trunking and local WAV recordings. **Heard** lists systems, talkgroups and
  radio IDs. Graphite is the default theme for System dark.
- **Share** and **Remote** support account-free, [role-based internet and
  offline LAN invitations](Sharing-a-Receiver). Mobile opens the Remote
  client view with **Live** first. Production has no TURN relay and has sign-in disabled. Receiver sharing works independently of [optional account sync](Accounts-Keys-and-Privacy#optional-accounts-and-sync).

## Hosted preview

[The separate preview app](https://dsdweb-preview.lazim99.workers.dev/) runs
the `remote-access` branch and is used for release testing. It adds optional
account sign-in and optional operator-approved TURN relay support. Main-only
features such as Heard, the expanded themes, in-app group list creation, Heard
workbook export and the redesigned mobile Remote are not on that branch. See
the preview [README](https://github.com/ilazim/DSDWeb/blob/remote-access/README.md)
and [remote-access notes](https://github.com/ilazim/DSDWeb/blob/remote-access/docs/remote-access.md).

Both public deployments still offer separate internet and offline LAN invites. Unified routing from a single invite is opt-in preview branch code; the public preview has it disabled and rollout is gated on routed/off-site browser acceptance.

## Native Android release

The only published APK is [DSDWeb Remote 0.3.0](https://github.com/ilazim/DSDWeb/releases/tag/android-v0.3.0-preview), a debug prerelease for Android 8+. It is a receiver client, separate from mobile web. Version 0.4.0 is merged on `remote-access` ([#135](https://github.com/ilazim/DSDWeb/pull/135)) and has no published APK. Follow the [mobile guide](Mobile-and-Android) for the released version.

## What was verified

- **Browser replay and pairing:** P25 replay was verified on the production
  address in Chrome and Edge. Release verification also covered account-free
  invite pairing and revocation with replay, and LAN pairing between a phone
  and a computer ([#122](https://github.com/ilazim/DSDWeb/pull/122)).
- **Live DMR:** [#34](https://github.com/ilazim/DSDWeb/issues/34) verified that
  the control channel continued decoding during voice calls at a fixed tuner
  center. [#53](https://github.com/ilazim/DSDWeb/issues/53) verified that each
  of two account-free listeners with disjoint talkgroup permissions received
  audio for its own allowed talkgroup only.
- **Synthetic replay:** overlapping calls on distinct carriers and listener
  filtering through a reconnect were verified separately with test fixtures,
  not as on-air overlap.
- **Preview offline LAN:** same-subnet HTTPS bridge sharing, direct audio
  playback, saved-access reconnect and revocation passed
  ([#116 comment](https://github.com/ilazim/DSDWeb/issues/116#issuecomment-7896756682)).
- **Preview TURN transport vs browser acceptance:** independent off-site browsers selected relay pairs over UDP and TLS. An initial preview test also verified saved reconnect and revocation, but did not verify audible replay. Full end-to-end browser acceptance is still open ([#116](https://github.com/ilazim/DSDWeb/issues/116)); reaching the self-hosted relay from its local network is tracked separately ([#129](https://github.com/ilazim/DSDWeb/issues/129)).
- **Native Android:** the 0.3.0 release reports unit/build checks and Android API 35 emulator playback, reconnect and revocation. It tested internet signaling against a local mailbox. In addition to 0.4.0 emulator checks, the maintainer reports successful handset pairing and upgrade, background playback and recovery, and Internet playback with a publicly reachable host. TURN playback and live RTL-SDR controls still need native testing.
- **Public build evidence:** successful deploy runs inspected for [`main` at `d5652f5`](https://github.com/ilazim/DSDWeb/actions/runs/51843667127) and [`remote-access` at `d36fe3e`](https://github.com/ilazim/DSDWeb/actions/runs/51843666556). The evidence above describes specific tests and their scope. A newer change on a branch is not necessarily deployed; see the [production workflow](https://github.com/ilazim/DSDWeb/actions/workflows/ci.yml?query=branch%3Amain) for subsequent deployments.

## Known limits

- **Internet sharing:** across different networks, plan for at least one
  peer with a publicly reachable IP address. This doesn't guarantee a direct
  connection; sharing isn't reliable when neither peer is reachable, for
  example behind restrictive NAT or carrier-grade NAT. Production has no
  TURN relay; the preview adds optional TURN for approved receivers, but
  routed/off-site browser acceptance is still pending
  ([#116](https://github.com/ilazim/DSDWeb/issues/116);
  [#129](https://github.com/ilazim/DSDWeb/issues/129)).
  [Offline LAN pairing](Sharing-a-Receiver#on-a-lan-without-internet) has no
  public-IP requirement.
- **Live P25:** in-span voice following has yet to be verified on air.
- **Browser and device coverage:** a browser-emulated mobile view and a local
  Firefox Listener fixture test are covered; Safari/WebKit end-to-end support,
  wider physical-device coverage and routed-network parity are not
  established. See the maintained [browser support guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TROUBLESHOOTING.md).
- **Host reliability:** keep the web receiver visible, open and awake. A retry on the same authorized RTL-SDR requires an unambiguous device identity; physical unplug/replug and multi-radio acceptance are still open. No packaged headless receiver or installable PWA with offline startup is released. The [HTTPS pairing bridge](Sharing-a-Receiver#on-a-lan-without-internet) can serve the app on an offline LAN.

See the [project issue tracker](https://github.com/ilazim/DSDWeb/issues) for
open work and known problems.
