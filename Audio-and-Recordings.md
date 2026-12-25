# Audio and Recordings

DSDWeb plays decoded speech and can save decoded calls to WAV. A WAV produced by **Recordings** contains the decoded speech. For input to **WAV file**, use discriminator audio from the original digital signal, or replay matching I/Q data and a sidecar instead.

## Listen to replay or live audio

1. Select **Start decode** or **Connect** yourself. That gesture permits the browser to start audio. In **Remote**, select **Enable audio** if it appears.
2. In **Audio** or mobile **Listen**, check mute and volume and confirm your browser and operating system are using the intended output. Check the Monitor's **Calls** and **Event log** for ongoing voice. A [control-channel fixture](Getting-Started#your-first-decode-iq-replay) can produce a system and events without speech.
3. Use I/Q replay to listen in real time. WAV input decodes as fast as possible, so a long file can outrun playback even if decoding found calls. If you see audio underruns or overruns, compare a short known voice sample and check live signal or dropped-input counters separately.

An encrypted call can appear in an event or call row without audible speech. Local follow/mute policy and, for Remote, the host's permissions and your receive preferences can all affect playback. See [Troubleshooting](Troubleshooting#no-audio-or-choppy-audio).

## Record calls in the browser

1. Before a call or replay, go to **Monitor → Recording** and turn on **Record decoded calls**. The panel shows **Armed** and how much is stored.
2. Let a decoded call finish. Open **Recordings → Call recordings** and use **Play**, **Download**, or **Delete**. Turn capture off when finished.
3. Download files you plan to keep. The browser recording store has a **64 MiB** cap and drops oldest WAVs as new files make room. Browser quotas and clearing site data can also remove recordings. Recording needs a browser that supports the origin-private file system and Web Locks.

## Record or play audio from a shared receiver

- **Record received audio locally:** a permitted web Remote client can capture its own received stream. Its local recordings are distinct from files captured on the host.
- **Browse host recordings:** a permitted web Remote client can list, play and download eligible host recordings. The receiver selection, role, talkgroup restrictions and decrypted-audio permission still apply. Captures without reliable assignment to a call or without compatible provenance stay local. Switching role or receiver can clear the list and cancel a transfer. Revoking a connection can't recall WAVs already downloaded.
- The published native Android preview doesn't have recording or host recording browsing. See [Mobile and Android](Mobile-and-Android).

Recordings do not sync to an account. See [privacy and storage](Accounts-Keys-and-Privacy#recordings) and the [repository's recording permission details](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md#what-is-streamed).
