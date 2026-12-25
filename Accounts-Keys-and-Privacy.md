# Accounts, Keys and Privacy

## Working without an account

You can decode and [share or join a receiver](Sharing-a-Receiver) without
an account. Channel maps, talkgroup lists, recordings and key profiles are
stored in the browser, per site origin. Production, preview and a locally
served app have separate browser storage. Export lists and keys or download
recordings if you need to move them. Clearing a site's data removes its local
library, recordings and keys.

| Data | Where it goes |
| --- | --- |
| Local channel maps, group lists and theme | This browser profile and site unless you export lists or opt into supported account sync. |
| Receiver identity, grants and saved receiver access | Stored for that host or client. Internet sharing also uses hosted signaling to register the receiver, track access and exchange connection details; offline LAN signaling uses the local bridge. |
| Live audio, radio data, plots and history | Decoded on the host and sent over encrypted WebRTC when its role allows access. Signaling does not carry radio audio. |
| Call recordings | Browser-private storage; a downloaded file or permitted host-to-client transfer creates a separate copy. |
| Radio key material | Device-only; no account sync or transfer to listeners. |

## Optional accounts and sync

Production has sign-in disabled. Where enabled (including the hosted preview), you can use email sign-in and opt into syncing channel
maps, talkgroup lists and theme preference. The
[account deployment setting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md#cloudflare-workers-current-host)
is independent of receiver sharing. An internet invite uses the hosted
signaling backend even when both devices are signed out. Audio and radio data
travel over encrypted WebRTC between the browsers. Production uses direct
paths only; the preview can also offer optional TURN relay candidates for
operator-approved receivers alongside direct candidates, preferring a direct
pair when available.

A direct WebRTC connection can disclose network addresses to the peer. Receiver roles govern access to radio data and controls, not network anonymity. The receiver identity from the invite is checked when the client connects.

In the Account dialog, request a sign-in link and open it in the same browser or enter the code from the message. **Merge local data** copies local lists into the account and enables sync; **Keep local** leaves them in browser-local use. Export important lists before changing storage mode. The dialog can sign out or delete the account and its synced data; deletion supplies a separate option to clear local list copies. Clearing all site data is a different operation and can remove saved receiver access, the host identity, keys and recordings as well.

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

See [Audio and Recordings](Audio-and-Recordings) for capture, playback and storage limits. The host controls who can receive decrypted audio separately from who can see encryption metadata. An invite is access to a receiver; share it privately, assign only needed permissions and [revoke it](Sharing-a-Receiver#roles-talkgroups-and-revocation) if it reaches the wrong person.

## When reporting problems

Do not include decryption keys, key files, bridge tokens, receiver invites,
account credentials, recordings, or personal radio details in issues or posts. A
browser name, input type, decode mode and the exact on-screen message are
usually enough — see [Troubleshooting](Troubleshooting).
