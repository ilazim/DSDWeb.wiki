# Trunking, Lists and Heard

Trunking uses assignments received on a control channel to find voice traffic. Start with a tunable live source: RTL-SDR, `rtl_tcp` via the bridge, or a compatible PCM bridge with rigctl. Replay is useful for checking decoded control events; it can't tune a live system. See the [repository trunking guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/TRUNKING_AND_LISTS.md) for control details.

## Follow a system

1. Select the correct mode and tune to the system's control channel. Verify the identity in **Monitor**. Use the control-channel frequency, not an arbitrary voice frequency.
2. Under **Trunking**, select a channel map and group list as needed, then **Apply lists**. Select **Enable trunking**. Normal transitions are **Acquiring control**, **Monitoring control**, and **Following voice** when a suitable grant occurs.
3. Check the **Voice channel** readout and path. For an active group call, **Hold** stays with the group, **Skip** moves on, and **Release hold** returns to normal following. If the readout shows control but no voice, check [grant and policy troubleshooting](Troubleshooting#control-channel-decodes-but-voice-does-not-follow).

| Follow mode | What happens |
| --- | --- |
| **In-band follow** | One decoder moves to a voice channel inside the captured span without retuning; an out-of-span channel still retunes. The setting applies on restart. |
| **Simultaneous trunking** | An opt-in compatible RTL-SDR mode for DMR or P25 Phase 1/2: the tuner stays fixed, a decoder stays on control and other decoders follow in-span voice. Out-of-span grants aren't followed. Set the control frequency and manual PPM before starting; for P25 Phase 1 select C4FM or CQPSK/simulcast as appropriate. |

**Simultaneous trunking** cannot turn one captured span into several independently tunable bands. Use the span plan to check whether the wanted channels fit. See [what was verified on air and in replay](Status-and-Roadmap#what-was-verified).

## Channel maps and talkgroup lists

- **Channel maps** bind system channel references to frequencies for setups that need them. Create an empty map or import a dsd-neo CSV; edit the rows and use the span plan before applying. You can also rename, export or delete maps.
- **Talkgroups** describe names and follow policy. On production, use **New group list**, enter a list name and first talkgroup ID, optionally name it, and save. Or import a dsd-neo CSV and edit or filter entries in the app. Group rows can be **Allow**, **Block** or **Encrypted lockout**. Export CSV when moving the library to another profile.
- **Follow listed** restricts following to the active group list. **Skip encrypted** skips encrypted calls without a key; **Mute encrypted** controls encrypted audio and is on by default. Set these policies before starting the decoder; changes take effect on the next start.
- A remote client's receive selection is separate from the host's trunk following. It can narrow what that client receives only within its granted role and what the receiver is decoding. See [roles and receive preferences](Sharing-a-Receiver#roles-talkgroups-and-revocation).

## Heard and Excel export

On production, **Heard** summarises observations from the decode. Choose a system to view protocol, site, frequencies and first/last heard, then inspect its talkgroups, aliases and encryption metadata, or radio IDs and associated calls. You can add an observed talkgroup to a group list from here.

**Export to Excel** downloads `dsdweb-heard.xlsx` without clearing the observations. It contains **System Details**, **Observed Talkgroup Details**, and a radio-ID sheet for each observed system/talkgroup pair. Identically numbered talkgroups on different systems stay separate; the per-radio call counts are system totals. Use **Clear** to remove the Heard data when you want to start fresh. Workbook export is separate from channel/group CSV and [WAV recording downloads](Audio-and-Recordings).

The [Heard guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/HEARD.md) describes the workbook. [Production and preview](Status-and-Roadmap) differ here.
