# Accounts, Keys and Privacy

## Working without an account

You can decode without an account. Channel maps, talkgroup lists, recordings
and key profiles are stored in the browser, per site origin. Production and
preview use separate storage. Browser data does not follow a change of address;
export lists and keys or download recordings if you need to keep them.
Clearing a site's data removes its local library, recordings and keys.

## Optional accounts and sync

The [hosted preview](https://dsdweb-preview.lazim99.workers.dev) offers email
sign-in and can sync channel maps, talkgroup lists and theme preference.
Production has sign-in disabled. On the preview, sign-in is required for the
host to share over the internet; invite recipients and offline LAN hosts can
stay signed out. See [Sharing a Receiver](Sharing-a-Receiver).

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
Recordings do not sync to an account. On the preview, the host can give a
remote client permission to browse, play or download host recordings, or to
record received audio locally. The host's role settings also govern access to
decrypted audio.

## When reporting problems

Do not include decryption keys, key files, bridge tokens, receiver invites,
account credentials, recordings, or personal radio details in issues or posts. A
browser name, input type, decode mode and the exact on-screen message are
usually enough — see [Troubleshooting](Troubleshooting).
