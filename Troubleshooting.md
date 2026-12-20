# Troubleshooting

Check the exact message first — the app usually names the missing capability.
See also the repository's [troubleshooting guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TROUBLESHOOTING.md).

## "Cross-origin isolation is required to decode."

The decoder's worker needs `SharedArrayBuffer`, which browsers only expose on
cross-origin-isolated pages.

- Use the hosted app at <https://dsdweb.inteser.xyz/>, or serve your
  own build with `Cross-Origin-Opener-Policy: same-origin` and
  `Cross-Origin-Embedder-Policy: credentialless` on **every** response.
- Self-hosting also needs `.wasm` served as `application/wasm` and SPA
  fallback to `index.html`. See [DEPLOY.md](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).

## "Unsupported browser" / live input is unavailable

Use desktop Chrome or Edge for local decoding; Windows 10/11 is the primary
target. A phone opens the [Remote client](Sharing-a-Receiver#joining-from-either-kind-of-invite)
for joining an existing receiver.

- **RTL-SDR:** needs WebUSB. Use Chrome/Edge, choose or request the device
  from the Source panel device list (already-granted devices are listed), and
  connect from a user gesture.
- **Microphone:** needs a secure, cross-origin-isolated page with media
  capture. Allow the browser's microphone permission, pick the right device,
  and try the polarity (inverted) control if the audio appears inverted.

## I/Q replay will not start

An I/Q replay needs **both** files: the data file and its JSON sidecar. The
sidecar must be a JSON object. Also note that **TETRA is I/Q-only** — it is
disabled for WAV and microphone inputs in the Source panel.

## No audio, or choppy audio

- Check the **Audio** panel: volume, mute, and the output/underrun/overrun
  readouts.
- Audio starts from a user gesture; click **Start decode** / **Connect**
  rather than expecting sound before a session runs.
- WAV input is decoded as fast as possible, so a long WAV can outrun playback;
  I/Q replay can be paced in realtime.

## Network bridge input problems

- **"Sample source unavailable" after pairing:** the upstream receiver
  probably was not listening yet when you clicked **Connect**. Start the
  upstream (for example `rtl_tcp`) first, confirm it is actually listening on
  the endpoint given to the bridge, then reconnect. Some receivers take
  several seconds to initialise before opening their listener.
- **Chrome blocks the local connection:** allow local-network access for the
  DSDWeb site in the browser's site settings, then reconnect. The app still
  needs the COOP/COEP headers above.
- **Hosted app rejected:** a hosted deployment must be started with the exact
  origin flag (`-origin https://your-app.example`, no trailing slash).
- **Token:** the bridge prints its pairing token once per launch. Restarting
  the bridge rotates it, so copy the new token into the browser. Never share
  the token.
- In input mode the bridge carries **one stream at a time** and binds to
  loopback. Full details: [Local bridge](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md).

## A receiver invite doesn't connect

- Ask the host to confirm sharing is on. If you're joining for the first
  time and the invite has expired or run out of uses, ask for a new invite.
- **Across different networks:** plan for at least one peer with a publicly
  reachable IP. That doesn't guarantee a direct WebRTC connection. When
  neither peer is reachable (for example behind restrictive NAT or carrier-grade
  NAT), internet sharing isn't reliable. Production has no TURN relay (coturn).
  See [internet invite setup and limits](Sharing-a-Receiver#over-the-internet).
- **Offline LAN:** both devices must load the app locally, be able to reach
  each other, and trust the HTTPS pairing bridge. Check that the host still
  sees **LAN bridge ready**. No public IP is needed. See the
  [offline LAN steps](Sharing-a-Receiver#on-a-lan-without-internet).

## Keys and recordings seem to be gone

Key profiles are stored encrypted in this browser only, and clearing site
data removes the device key and the profiles. An exported key file can only
be recovered with its passphrase — there is no recovery if it is lost. Keys
and recordings do not sync to an account. See
[Accounts, Keys and Privacy](Accounts-Keys-and-Privacy).

## Sign-in is missing

Sign-in appears only in deployments that enable it. You can decode, host
a shared receiver or join from an invite without an account. See
[optional sign-in and sync](Accounts-Keys-and-Privacy#optional-accounts-and-sync).

## Still stuck?

Look at the Monitor event and decoder logs and the signal-quality panel, then
open an issue with your browser, input type and decode mode, and the exact
message you saw. Do **not** include decryption keys, bridge tokens, receiver
invites, account credentials, recordings, or personal radio details:
<https://github.com/ilazim/DSDWeb/issues>.
