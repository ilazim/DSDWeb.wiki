# Operating the Monitor

**Monitor** is the desktop decoder console. Start with a [public P25 replay](Getting-Started#your-first-decode-iq-replay) if you want to identify the panels without using a radio. For particular settings see the [repository Monitor guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/OPERATING_MONITOR.md).

## Read the session

| Panel | What to look for |
| --- | --- |
| **Source** and **Decode** | Select the input, set tuner or file options, and choose the protocol. **Start decode** starts a replay; **Connect** opens a live source; **Stop** ends it. |
| **System readout** | Frequency and decoded protocol, system and site identifiers where the signal provides them. Check this before assuming you selected the right site. |
| **Calls** | Group and source information, slot and call state when available. A visible grant, encrypted call or completed call is not proof that there is audible speech now. |
| **Quality** | Look at SNR, error correction (FEC) and, for relevant input, Auto-PPM lock or tracking. Look for a stable trend; a single reading is not a pass/fail threshold across protocols. |
| **Link** | With RTL-SDR, compare requested and reported center frequencies and check dropped bytes and reopen count. A rising drop count points to an input/processing problem worth checking before changing protocol settings. |
| **Event log** | Filter by event type (voice, data, control, status, system), text, aliases or GPS as appropriate. Switch to **Decoder log** for errors and raw decoder messages. |
| **Map** | Shows decoded position reports when a mode and signal supply them; it is not a map of all local transmitters. |

For an overview of observed systems, talkgroups and radio IDs, open [Heard](Trunking-Lists-and-Heard#heard-and-excel-export). Use the **Recording** panel and **Recordings** tab to [capture and play calls](Audio-and-Recordings#record-calls-in-the-browser).

## Read the signal plots

Use **Plots** in the status bar to toggle the display. Which plots update depends on the input and decode; use a matching I/Q replay or live I/Q to see the RF span.

- **Spectrum:** signal power across the captured frequencies at a moment in time. Use control/voice markers to distinguish the channel being decoded from other carriers and see if a voice channel falls in the span.
- **Waterfall:** successive spectrum rows over time. A steady line can indicate a continuous control carrier; shorter bursts may be traffic. A visible carrier does not mean it has synced or decoded.
- **Constellation:** clusters of symbol samples can show a clean signal; smeared clusters are a clue to check tuning, signal strength or modulation. Interpretation depends on the mode.
- **Eye diagram:** overlays portions of the symbol waveform. A clear opening can indicate a useful timing margin; compare with successful events and quality statistics instead of diagnosing solely by shape.

## Controls and shortcuts

- The top bar switches tabs and themes. **System** follows OS appearance; Graphite is the production dark default. The [screenshot gallery](https://github.com/ilazim/DSDWeb/blob/main/README.md#screenshots) compares themes.
- **Space** starts/stops or connects the selected input, **M** mutes, **+ / −** changes volume by 5%, and **?** shows shortcuts.
- In a suitable trunking session, **H** holds the first active group call and **S** skips it. Use **Release hold** when you want normal following again. [Trunking controls and lists](Trunking-Lists-and-Heard) explains their scope.

If the plots and events look normal but you hear no audio, start with [audio checks](Troubleshooting#no-audio-or-choppy-audio).
