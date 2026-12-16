# DSDWeb

Welcome to the DSDWeb wiki!

DSDWeb is a browser-based digital voice decoder, in the spirit of DSDPlus and
DSD-FME. The [dsd-neo](https://github.com/arancormonk/dsd-neo) decoder is
compiled to WebAssembly and runs in a browser worker on your own machine — the
live site target is desktop Chrome or Edge, first on Windows 10/11.

Try it at <https://dsdweb.lazim99.workers.dev>. No account is needed: the app
works without one and keeps its data in the browser. Decryption keys and
recordings never leave the device.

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
| **Privacy** | Works without an account; keys and recordings stay on this device — see [Accounts, Keys and Privacy](Accounts-Keys-and-Privacy) |
| **License** | GNU GPL v3.0 or later — see [LICENSE](https://github.com/ilazim/DSDWeb/blob/main/LICENSE) and [THIRD_PARTY_NOTICES.md](https://github.com/ilazim/DSDWeb/blob/main/THIRD_PARTY_NOTICES.md) |

## Where to go next

- [Getting Started](Getting-Started) — browser requirements and your first decode
- [Inputs and Decoding](Inputs-and-Decoding) — every input source, decode mode and trunking option
- [Troubleshooting](Troubleshooting) — browser isolation, WebUSB, microphone and bridge problems
- [Accounts, Keys and Privacy](Accounts-Keys-and-Privacy) — what stays on the device and what optional sync covers
- [Status, Preview and Planned Features](Status-and-Roadmap) — what is deployed, what is preview-only, and what is planned
- [Building and Contributing](Building-and-Contributing) — build commands, repo layout and contributor links
- Repository [README](https://github.com/ilazim/DSDWeb/blob/main/README.md) and [issues](https://github.com/ilazim/DSDWeb/issues)

## Status snapshot

Deployed today on `main`: the browser decoder, all five inputs above, trunking
with channel maps and talkgroup lists, recordings, local key profiles, themes
and the Heard tab.

Built in but **not yet enabled on the live site**: optional account sign-in and
sync. Sharing a receiver with other users (remote access) is planned, not
deployed functionality. See [Status, Preview and Planned Features](Status-and-Roadmap)
before relying on either.

Receiving and decoding radio traffic is regulated differently in each country.
Check your local laws.
