# DSDWeb Wiki

DSDWeb is a browser-based digital voice decoder, in the spirit of DSDPlus and
DSD-FME. The [dsd-neo](https://github.com/arancormonk/dsd-neo) decoder is
compiled to WebAssembly and runs in a browser worker on your device.

**[Open the production app](https://dsdweb.inteser.xyz/)** in desktop Chrome or Edge.
Windows 10/11 is the primary target. No account is needed to decode or share a receiver.

## Find what you need

| I want to… | Start here |
| --- | --- |
| **Try decoding without a radio** | [Replay the P25 sample](Getting-Started#your-first-decode-iq-replay) or [open a WAV recording](Getting-Started#decode-a-wav-file) |
| **Set up live reception or trunking** | [Choose an input and decode mode](Inputs-and-Decoding) or [set up trunk following](Inputs-and-Decoding#trunking) |
| **Share a receiver or listen from a phone** | [Create an internet invite](Sharing-a-Receiver#over-the-internet), [pair on an offline LAN](Sharing-a-Receiver#on-a-lan-without-internet), or [join from an invite](Sharing-a-Receiver#joining-from-either-kind-of-invite) |
| **Fix a decode or connection problem** | [Troubleshoot the input, browser or invite](Troubleshooting) |
| **Check what gets saved or shared** | [Accounts, keys and privacy](Accounts-Keys-and-Privacy) |
| **Check what's shipped and verified** | [Production, preview and known limits](Status-and-Roadmap) |
| **Build or host the app** | [Build and hosting instructions](Building-and-Contributing) |

## At a glance

| | |
| --- | --- |
| **Inputs** | [WAV file, I/Q replay, microphone, RTL-SDR (WebUSB), or network bridge](Inputs-and-Decoding) |
| **Decoding** | Auto plus P25 Phase 1/2, DMR, NXDN48/96, D-STAR, YSF, dPMR, M17, EDACS, ProVoice and TETRA (I/Q only) presets |
| **Trunking** | Voice grants, channel maps, talkgroup lists and opt-in simultaneous trunking on compatible RTL-SDR modes |
| **Desktop console** | Responsive Monitor layout, signal plots, calls, event logs, map and recordings. [Heard](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/HEARD.md) lists systems, talkgroups and radio IDs |
| **Themes** | Pick a theme in the top bar; Graphite is the default for System dark. See the [Monitor theme gallery](https://github.com/ilazim/DSDWeb/blob/main/README.md#screenshots) |
| **Remote** | Account-free, role-based invitations for direct internet or offline LAN sharing. The mobile app view is for listening and other permitted remote actions; decoding stays on the host |
| **License** | [GNU GPL v3.0 or later](https://github.com/ilazim/DSDWeb/blob/main/LICENSE) and [third-party notices](https://github.com/ilazim/DSDWeb/blob/main/THIRD_PARTY_NOTICES.md) |

## Project resources

- [Repository README](https://github.com/ilazim/DSDWeb/blob/main/README.md) — project overview, screenshots and build commands.
- [Operating guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md) — detailed controls, inputs, lists and browser requirements.
- [Separate preview app](https://dsdweb-preview.lazim99.workers.dev/) — used for release testing.

Receiving and decoding radio traffic is regulated differently in each country.
Check your local laws.
