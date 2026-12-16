# Troubleshooting

Check the exact message first — the app usually names the missing capability.

## "Cross-origin isolation is required to decode."

The decoder's worker needs `SharedArrayBuffer`, which browsers only expose on
cross-origin-isolated pages.

- Use the hosted app at <https://dsdweb.lazim99.workers.dev>, or serve your
  own build with `Cross-Origin-Opener-Policy: same-origin` and
  `Cross-Origin-Embedder-Policy: credentialless` on **every** response.
- Self-hosting also needs `.wasm` served as `application/wasm` and SPA
  fallback to `index.html`. See [DEPLOY.md](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).

## "Unsupported browser" / live input is unavailable

Live input needs desktop Chrome or Edge. The first target platform is Windows
10/11; macOS, Linux, Android, Firefox and Safari come later — see
[Status, Preview and Planned](Status-and-Roadmap).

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

## Network bridge problems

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
- The bridge carries **one stream at a time** and binds to loopback. Full
  details: [`bridge/README.md`](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md).

## Keys and recordings seem to be gone

Key profiles are stored encrypted in this browser only, and clearing site
data removes the device key and the profiles. An exported key file can only
be recovered with its passphrase — there is no recovery if it is lost. Keys
and recordings do not sync to an account. See
[Accounts, Keys and Privacy](Accounts-Keys-and-Privacy).

## Sign-in is not offered on the live site

That is expected for now: account sign-in/sync is built in but not yet enabled
on the live site, and the app works fully without an account. Details in
[Accounts, Keys and Privacy](Accounts-Keys-and-Privacy) and
[Status, Preview and Planned](Status-and-Roadmap).

## Still stuck?

Look at the Monitor event and decoder logs and the signal-quality panel, then
open an issue with your browser, input type and decode mode, and the exact
message you saw. Do **not** include decryption keys, bridge tokens, account
credentials, recordings, or personal radio details in a report:
<https://github.com/ilazim/DSDWeb/issues>.
