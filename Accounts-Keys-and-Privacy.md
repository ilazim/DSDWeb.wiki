# Accounts, Keys and Privacy

## Working without an account

DSDWeb works without an account. Channel maps, talkgroup lists and other
library data are kept in browser storage (IndexedDB), and recordings are held
in browser storage too. Clearing site data clears that local data.

## Optional accounts and sync

The code includes optional email sign-in with backup and sync of channel maps
and talkgroup lists using Supabase. **This is not yet enabled on the live
site** — see [Status, Preview and Planned](Status-and-Roadmap).

If you self-host the account backend, follow the repository's
[`supabase/README.md`](https://github.com/ilazim/DSDWeb/blob/main/supabase/README.md)
instead of guessing at configuration, and never put service-role credentials
in a browser build.

## Decryption keys never leave the device

- Key profiles (single keys, keyrings, DMR talkgroup key maps and keystreams)
  are stored **only in this browser**, encrypted at rest, outside the sync
  store. They never sync to an account.
- To move keys to another device, export a **passphrase-protected key file**
  from the app and import it on the other device. Use a strong passphrase:
  if it is lost, the file cannot be recovered.
- Clearing site data removes the device key and the stored profiles.
- Implementation notes: [`packages/keys/README.md`](https://github.com/ilazim/DSDWeb/blob/main/packages/keys/README.md).

## Recordings

Decoded calls recorded in the app are WAV files held in browser storage, with
playback and download in the Recordings tab. Recordings never sync or leave
the device unless you download them yourself.

## When reporting problems

Do not include decryption keys, key files, bridge pairing tokens, account
credentials, recordings, or personal radio details in issues or posts. A
browser name, input type, decode mode and the exact on-screen message are
usually enough — see [Troubleshooting](Troubleshooting).
