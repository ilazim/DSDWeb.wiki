# Inputs and Decoding

For your first decode, [replay the P25 sample](Getting-Started#your-first-decode-iq-replay).
See the [operating guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md)
for detailed controls and settings.

## Input sources

The Source panel offers five inputs:

| Input | Needs | Notes |
| --- | --- | --- |
| **WAV file** | A `.wav` recording of the digital signal | Use discriminator audio, for example. WAV replay decodes as fast as possible. |
| **I/Q replay** | A data file **and** its JSON sidecar | Use matching files. The web app paces I/Q replay in real time. |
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
Use the separate [HTTPS pairing bridge mode](Sharing-a-Receiver#on-a-lan-without-internet)
to share a receiver on a LAN without internet.

### Set up a live source

- **RTL-SDR:** plug in and authorize the dongle in **Source** with Chrome or Edge. Pick the device, tune to the intended channel, pick the mode, and select **Connect**. Start with automatic gain if you're unsure. If the frequency is offset, check PPM correction. Set sample rate before connecting; it affects the usable tuner span and the amount of data to process. Use bias tee only if your connected hardware calls for it. If the dongle is busy, close other tuner software and check the [USB troubleshooting steps](Troubleshooting#unsupported-browser--live-input-is-unavailable).
- **Microphone or line-in:** choose the physical or virtual device receiving the demodulated digital audio. Tune the upstream radio first, use discriminator audio without effects or de-emphasis, and check the input meter. If the meter is silent, check routing and permission; if it clips, lower input gain. The polarity control is useful for equipment with inverted audio. Choose a mode and select **Connect**.
- **Network bridge:** start the upstream first, then the matching bridge mode. Copy the address and input pairing token printed by the bridge into **Source → Network bridge**. For `rtl_tcp`, set the initial frequency in DSDWeb; for PCM, tune the upstream receiver first. See [bridge setup](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md#start-a-source) and [connection symptoms](Troubleshooting#network-bridge-input-problems).

## Decode modes

Modes in the Source panel: **Auto**, P25 Phase 1, P25 Phase 2, DMR, NXDN48,
NXDN96, D-STAR, YSF, dPMR, M17, EDACS, ProVoice, and TETRA. TETRA needs an
I/Q-capable input (I/Q replay, RTL-SDR or an `rtl_tcp` bridge) and is disabled for WAV and
microphone inputs.

Start a fresh session when you change the decode mode. Choose the specific preset when the signal is known; **Auto** is a starting point for an unknown signal. A voice preset alone doesn't make a system trunk-followable, decode encrypted traffic, or recover audio from a weak signal. Trunk following needs a tunable live source and the appropriate system setup. [Check tested combinations and limits](Status-and-Roadmap#what-was-verified).

## Trunking

With a trunked system, DSDWeb follows voice grants using:

- **Channel maps** — edited in the app or imported as dsd-neo CSV.
- **Talkgroup lists** — you can follow only listed talkgroups, and skip or
  mute encrypted calls.

**In-band follow** in the single-decoder mode moves to voice channels inside
the captured span without retuning. Channels outside the span still retune.
Apply changes on the next decoder start. See the
[trunking and lists guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TRUNKING_AND_LISTS.md#in-band-follow)
for channel maps, follow policies and span planning.

**Simultaneous trunking** is a separate opt-in setting for the main RTL-SDR
receiver in DMR, P25 Phase 1 and P25 Phase 2 modes. Set the control channel
and use manual PPM correction before connecting. The tuner stays fixed: a
decoder stays on control while other decoders follow voice grants inside the
captured span. This mode does not follow grants outside that span. See the
[live DMR, synthetic overlap and P25 verification status](Status-and-Roadmap#what-was-verified).

For setup from control channel through grant and voice, see [Trunking, Lists and Heard](Trunking-Lists-and-Heard).

## Audio and recordings

Decoded voice plays through the browser audio output, with volume and mute in
the Audio panel. Decoded calls can be recorded as WAV files in browser
storage, then played back or downloaded from **Recordings**. A host can also
share eligible recordings with permitted Remote clients. See
[replay, playback and recording controls](Audio-and-Recordings) and [recording storage and sharing](Accounts-Keys-and-Privacy#recordings).
