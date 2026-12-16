# DSDWeb

DSDWeb is a browser-based digital voice decoder, in the spirit of DSDPlus and
DSD-FME. The [dsd-neo](https://github.com/arancormonk/dsd-neo) decoder is
compiled to WebAssembly and runs in a browser worker on your device.

**[Open DSDWeb](https://dsdweb.inteser.xyz/)** in desktop Chrome or Edge.
Windows 10/11 is the first target. No account is needed to decode.

> **New here?** Start with [Getting Started](Getting-Started) and the
> [user guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md).
> See the [repository README](https://github.com/ilazim/DSDWeb/blob/main/README.md)
> for project documentation.

## At a glance

| | |
| --- | --- |
| **Inputs** | [WAV file, I/Q replay, microphone, RTL-SDR (WebUSB), or network bridge](Inputs-and-Decoding) |
| **Decoding** | Auto plus P25 Phase 1/2, DMR, NXDN48/96, D-STAR, YSF, dPMR, M17, EDACS, ProVoice and TETRA (I/Q only) presets |
| **Trunking** | Follows voice grants with channel maps and talkgroup lists, including in-band follow inside the captured span |
| **Monitor** | System and site readout, calls, event/decoder logs, spectrum and waterfall, signal quality, map, and a Heard tab for systems, talkgroups and radio IDs heard |
| **Privacy** | Decoding and storage are local by default; see [Accounts, Keys and Privacy](Accounts-Keys-and-Privacy) |
| **License** | GNU GPL v3.0 or later — see [LICENSE](https://github.com/ilazim/DSDWeb/blob/main/LICENSE) and [THIRD_PARTY_NOTICES.md](https://github.com/ilazim/DSDWeb/blob/main/THIRD_PARTY_NOTICES.md) |

## Where to go next

- [Getting Started](Getting-Started) — browser requirements and your first decode
- [Inputs and Decoding](Inputs-and-Decoding) — every input source, decode mode and trunking option
- [Sharing a Receiver](Sharing-a-Receiver) — pair with one invite on the preview, online or on an offline LAN
- [Troubleshooting](Troubleshooting) — browser isolation, WebUSB, microphone and bridge problems
- [Accounts, Keys and Privacy](Accounts-Keys-and-Privacy) — what stays on the device and what optional sync covers
- [Status, Preview and Planned Features](Status-and-Roadmap) — what has shipped and what still needs testing
- [Building and Contributing](Building-and-Contributing) — build, hosting and contributor guides

## Status snapshot

Production (`main`) includes the Heard tab and the newer dark themes.
[Hosted preview](https://dsdweb-preview.lazim99.workers.dev) (`remote-access`)
is where you can try receiver sharing and optional account sync.

Receiving and decoding radio traffic is regulated differently in each country.
Check your local laws.
