# Glossary

| Term | Meaning in DSDWeb |
| --- | --- |
| **Discriminator audio** | Demodulated digital radio signal before voice decoding. Use this for WAV, line-in or PCM bridge input. Ordinary speech WAVs are an output, not decoder input. |
| **I/Q** | In-phase and quadrature samples representing a received band. For replay, use the matching JSON sidecar as well as the data file. |
| **WebUSB** | Browser API used by supported desktop browsers to access an authorized RTL-SDR. Remote clients don't need it. |
| **Gain / PPM / sample rate** | Gain amplifies incoming signal; PPM corrects tuner frequency error; sample rate affects the amount of spectrum captured. |
| **SNR / FEC** | Signal-to-noise ratio and forward error correction statistics; useful clues for reception quality alongside the decoded events. |
| **Control channel / grant / voice channel** | A trunked site's control carrier announces assignments (grants) that tell radios where to receive traffic on a voice channel. |
| **Talkgroup / radio ID / alias** | A numeric group destination, an identifier for an individual radio, or a human-readable name shown with a number. |
| **Slot** | One time slot used for traffic in a time-division protocol. Multiple slots on a carrier are different from several carriers inside a tuner span. |
| **Tuner span / in-band follow** | Range of frequencies captured around the current tuner center; an inside-span voice channel can be followed without a hardware retune. |
| **NAC / WACN / RFSS** | P25 identifiers: Network Access Code, Wide Area Communications Network and Radio Frequency Sub-System. Which identifiers appear depends on what the decoder receives. |
| **Host / Remote client** | The desktop browser that decodes and grants access, and the device that connects to view or listen. |
| **Signaling / WebRTC** | Signaling exchanges connection details. WebRTC carries the actual encrypted audio and radio data; successfully exchanging offers doesn't guarantee a media route. |
| **STUN / TURN / CGNAT** | STUN helps discover a direct route; TURN can relay encrypted traffic if configured and selected; carrier-grade NAT can restrict reachable routes. |
| **Role / revoke** | A role specifies allowed data, audio and actions. Revocation ends access under an invite or device grant. |
| **Origin / OPFS** | A site origin is its scheme, host and port. The Origin Private File System is browser file storage scoped to that origin and used for WAV recordings. |

See [Inputs and Decoding](Inputs-and-Decoding), [Trunking, Lists and Heard](Trunking-Lists-and-Heard) and [Sharing a Receiver](Sharing-a-Receiver) for workflows.
