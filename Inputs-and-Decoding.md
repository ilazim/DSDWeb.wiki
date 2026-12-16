# Inputs and Decoding

> For your first decode, see [Getting Started](Getting-Started). Detailed
> operating instructions are in the
> [user guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md).
> Bridge setup is in
> [`bridge/README.md`](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md).

## Input sources

The Source panel offers five inputs:

| Input | Needs | Notes |
| --- | --- | --- |
| **WAV file** | A `.wav` recording | Decoded as fast as possible; simplest way to try the decoder. |
| **I/Q replay** | A data file **and** its JSON sidecar | Both files are required. TETRA is only available with I/Q-capable inputs. |
| **Microphone** | Microphone/line-in permission on a secure, cross-origin-isolated page | Pick a device in the Source panel; there is a polarity (inverted) control. |
| **RTL-SDR** | Desktop Chrome or Edge with WebUSB, on a cross-origin-isolated page | Frequency, gain, PPM (including automatic correction), bias tee and sample rate. Set the sample rate before starting. |
| **Network bridge** | The local `dsdweb-bridge` program running with its upstream receiver | Start the source first, then enter the printed URL and input pairing token. |

### Bridge input

The bridge connects the browser to a receiver on this computer or your LAN:

- **rtl_tcp I/Q** — the bridge forwards the rtl_tcp stream; set the starting
  frequency in DSDWeb.
- **SDR++ PCM over TCP or UDP** — tune SDR++ to the channel first and send
  demodulated discriminator audio; optionally add rigctl for tuner control
  and trunk following.

In input mode, the bridge listens on loopback and relays one stream at a
time. Set the upstream address when starting the bridge. See the
[input bridge setup](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md#start-a-source).
The preview uses a separate bridge mode for [offline LAN invites](Sharing-a-Receiver).

## Decode modes

Modes in the Source panel: **Auto**, P25 Phase 1, P25 Phase 2, DMR, NXDN48,
NXDN96, D-STAR, YSF, dPMR, M17, EDACS, ProVoice, and TETRA. TETRA needs an
I/Q-capable input (I/Q replay, RTL-SDR or bridge) and is disabled for WAV and
microphone inputs.

Start a fresh session when you change the decode mode.

## Trunking

With a trunked system, DSDWeb follows voice grants using:

- **Channel maps** — edited in the app or imported as dsd-neo CSV.
- **Talkgroup lists** — you can follow only listed talkgroups, and skip or
  mute encrypted calls.

**In-band follow** moves to voice channels inside the captured span without
retuning the dongle; a span planner picks the tuner centre and sample rate
from the channel map and the grants heard. Channels outside the span still
retune. In-band follow settings apply the next time the decoder starts. See
[Trunking and lists](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TRUNKING_AND_LISTS.md)
for setup and policies.

## Audio and recordings

Decoded voice plays through the browser audio output, with volume and mute in
the Audio panel. Decoded calls can be recorded as WAV files in browser
storage, then played back or downloaded from the Recordings tab. The preview
can also share host recordings with permitted clients. See
[Accounts, Keys and Privacy](Accounts-Keys-and-Privacy).
