# Accounts, Keys and Privacy

## Working without an account

You can decode and [share or join a receiver](Sharing-a-Receiver) without
an account. Channel maps, talkgroup lists, recordings and key profiles are
stored in the browser, per site origin. Production, preview and a locally
served app have separate browser storage. Export lists and keys or download
recordings if you need to move them. Clearing a site's data removes its local
library, recordings and keys.

## Optional accounts and sync

Where the deployment offers email sign-in, you can opt into syncing channel
maps, talkgroup lists and theme preference. The
[account deployment setting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md#cloudflare-workers-current-host)
is independent of receiver sharing. An internet invite uses the hosted
signaling backend even when both devices are signed out. Audio and radio data
travel over encrypted WebRTC between the browsers. Production uses direct
paths only; the preview can also offer optional TURN relay candidates for
operator-approved receivers alongside direct candidates, preferring a direct
pair when available.

If you self-host the account backend, follow the repository's
[`supabase/README.md`](https://github.com/ilazim/DSDWeb/blob/main/supabase/README.md)
instead of guessing at configuration, and never put service-role credentials
in a browser build.

## Decryption keys never leave the device

- Key profiles (single keys, keyrings, DMR talkgroup key maps and keystreams)
  are stored **only in this browser**, encrypted at rest, outside the sync
  store. They never sync to an account or transfer to remote listeners.
- To move keys to another device, export a **passphrase-protected key file**
  from the app and import it on the other device. Use a strong passphrase:
  if it is lost, the file cannot be recovered.
- Clearing site data removes the device key and the stored profiles.
- Implementation notes: [`packages/keys/README.md`](https://github.com/ilazim/DSDWeb/blob/main/packages/keys/README.md).

## Recordings

The **Recordings** tab plays and downloads WAV files from browser storage.
Recordings do not sync to an account. The host can give a remote client
permission to browse, play or download eligible host recordings, or to
record received audio locally. The host's role settings also govern access
to decrypted audio. See
[host recording permissions and limits](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md#what-is-streamed).

## When reporting problems

Do not include decryption keys, key files, bridge tokens, receiver invites,
account credentials, recordings, or personal radio details in issues or posts. A
browser name, input type, decode mode and the exact on-screen message are
usually enough — see [Troubleshooting](Troubleshooting).
