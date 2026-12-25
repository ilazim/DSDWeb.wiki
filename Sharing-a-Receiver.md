# Sharing a Receiver

Use the [production app](https://dsdweb.inteser.xyz/) in desktop Chrome or Edge
to host a receiver. Start a decode in **Monitor**, open **Share**, and turn on
**Share this receiver**. Keep the host tab open and awake. Neither the host
nor the recipient needs an account in either sharing mode. **Invite link or key** and **LAN without internet** are separate ways of issuing an invite on both public sites. Each invite is enough to start its own connection.

## Over the internet

**Across different networks, plan for at least one peer to have a publicly
reachable IP address.** A public IP alone doesn't guarantee a connection.
WebRTC can sometimes find a direct route through NAT with STUN, but when
neither peer is reachable, such as behind restrictive NAT or carrier-grade
NAT, sharing isn't reliable. Production has no TURN relay (coturn). The
separate preview can also offer optional TURN candidates to operator-approved
receivers alongside direct candidates, preferring a direct pair when
available. [Routed/off-site browser acceptance is still open](Status-and-Roadmap#what-was-verified).

1. In **Share → Invite link or key**, enter a name and select
   **Register this receiver** the first time. Keep using that browser profile
   to manage the receiver.
2. When **Ready for invites** appears, choose the role, validity and number
   of uses, then select **Create invite link**.
3. Send the link, QR code or invite key. This mode can also work on the same
   LAN when both devices can reach the hosted signaling service. Send the invite privately to the intended recipient.

## On a LAN without internet

Offline LAN pairing needs no public IP or hosted backend. Both devices must
be able to reach the bridge and each other on the local network.

1. Run the [local HTTPS pairing bridge](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md#one-step-lan-invites)
   on the LAN. The bridge address must match a certificate trusted by both
   devices. Use `-lan-app` to serve the built app locally, and open that local
   HTTPS address on both devices. The certificate must match the address as used by both devices. Check that Wi-Fi or guest-network isolation isn't blocking device-to-device traffic. The bridge's app-serving option is separate from [Network bridge sample input](Inputs-and-Decoding#bridge-input).
2. On the host, choose **Share → LAN without internet** if a mode selector
   is shown. Enter the **Bridge address** and **Host token**, then select
   **Connect LAN bridge**.
3. When **LAN bridge ready** appears, fill in the role, receiver name and
   invite limits, then select **Create invite**. Send the link, QR code or
   invite key. Keep the bridge running and its host token private. For a fully offline test, open the local app and verify playback with a [short voice replay](Getting-Started#your-first-decode-iq-replay) before switching to a live input.

## Joining from either kind of invite

Open the link, scan the QR code, or paste the invite key or link into
**Connect with an invite** in **Remote**. The connection starts automatically.
On mobile the app opens directly in the **Remote client** view, with **Live**
open by default; the other tabs shown depend on the role and bandwidth mode.
No sign-in, host approval or return pairing code is needed. If **Enable audio**
appears after connecting, select it to start playback.

### Saved access and reconnect

After a successful join, return to **Remote** in the same browser profile and site. Select **Reconnect to** the saved receiver if the app hasn't reconnected automatically. A reconnect still needs the host, the appropriate signaling route, a working media path and valid access. **Disconnect** stops the current connection; **Forget** removes saved access from this client. Neither action revokes permission at the host. Opening the app in a new profile or on a different site does not carry over saved access. See [native Android reconnect](Mobile-and-Android#pair-and-reconnect-in-the-android-app) for the APK.

Both modes send radio data and audio over encrypted WebRTC between the
browsers. Production uses direct paths only; the preview can also offer
optional TURN relay candidates alongside direct candidates for
operator-approved receivers, preferring a direct pair when available. Internet
invitations use hosted signaling, and offline invitations use the bridge to
exchange connection details.

## Roles, talkgroups and revocation

Choose a role for what the recipient should see, hear or control. Start with the least access needed:

| Built-in role | Typical access |
| --- | --- |
| **Listener** | Live data and audio, without receiver controls or past event history. |
| **Monitor** | Live data and plots, without audio or past history. |
| **Feed** | Audio only for configured talkgroups; the built-in role starts with an empty allowlist. A custom role can apply a listener delay. |
| **Operator** | Live data, plots, encryption metadata, audio, event history, eligible host recordings, tuning and trunking actions. |
| **Owner** | Receiver administration and wide control access; use a narrower role for listening. |

Custom roles can scope receivers and set recording and control permissions. Encryption metadata and decrypted audio are distinct permissions. No built-in role, including Owner, grants decrypted audio by default; the host can explicitly grant it in a custom role. Keys never transfer. For details, see [host-enforced permissions](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md#permissions) and [recording permissions](Audio-and-Recordings#record-or-play-audio-from-a-shared-receiver).

When connected, use **Talkgroups → Receive → Selected only**, add groups,
then select **Apply receive preferences**. On mobile, **Receive preferences**
is in **Listen**; **Controls** holds permitted receiver controls. A selection
cannot grant access outside the role.

**Full** bandwidth is needed for available signal plots; **Low** reduces data, **Audio only** omits live data, and **Text only** omits audio. Available choices depend on the role. The web client can set local alerts on emergency flags, talkgroups, radio IDs or text when the allowed event stream includes that information.

To invalidate an invite and disconnect sessions using it, select **Revoke**
under **Issued invites** (internet) or **Open invites** (LAN) in **Share**.
For a single internet client, use **Invite devices → Revoke**.

On LAN, use **Members → Remove** to cut off a device's current access, or **Ban** when you need to block a member. Invite expiry and use count govern new claims; the **Guest** setting gives a time limit to the resulting access. When access must stop now, revoke it on the host rather than relying on the guest timer. Revocation does not delete files already downloaded.

## Manage the running host

- Use the Share dashboard to check connected clients, receiver health, connection type and the audit log. **Wake Lock** helps keep a visible host awake on supported browsers; a sleeping computer or throttled tab can still interrupt reception.
- Set up the first source in **Monitor**. Add another via **Share → Receivers → Add receiver**; the client can switch only among permitted receivers. Two-replay testing doesn't establish two-radio reliability.
- One controller can hold the control lock. Permission to tune or change trunking is different from permission to start/stop or change decode mode. To allow remote starts or mode changes, use **Monitor → Decode → Remote start** before starting. It needs host-selected replay files or an already-authorized RTL-SDR with a serial number. Use **Radio names** in the receiver dashboard to manage display labels for a decoded system; it does not change who is allowed to hear a call.

For detailed controls, lists and new features, see the maintained
[operating guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md).
See [invite troubleshooting](Troubleshooting#a-receiver-invite-doesnt-connect)
and [release verification](Status-and-Roadmap#what-was-verified).
