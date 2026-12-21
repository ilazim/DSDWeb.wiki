# Sharing a Receiver

Use the [production app](https://dsdweb.inteser.xyz/) in desktop Chrome or Edge
to host a receiver. Start a decode in **Monitor**, open **Share**, and turn on
**Share this receiver**. Keep the host tab open and awake. Neither the host
nor the recipient needs an account in either sharing mode.

## Over the internet

**Across different networks, plan for at least one peer to have a publicly
reachable IP address.** A public IP alone doesn't guarantee a connection.
WebRTC can sometimes find a direct route through NAT with STUN, but when
neither peer is reachable, such as behind restrictive NAT or carrier-grade
NAT, sharing isn't reliable. Production has no TURN relay (coturn). The
separate preview can also offer optional TURN candidates to operator-approved
receivers alongside direct candidates, preferring a direct pair when
available; see the [preview relay notes](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md#relay-turn-on-a-dedicated-vm)
and the [known routing limitation](https://github.com/ilazim/DSDWeb/issues/116).

1. In **Share → Invite link or key**, enter a name and select
   **Register this receiver** the first time. Keep using that browser profile
   to manage the receiver.
2. When **Ready for invites** appears, choose the role, validity and number
   of uses, then select **Create invite link**.
3. Send the link, QR code or invite key. This mode can also work on the same
   LAN when both devices can reach the public Supabase signaling backend.

## On a LAN without internet

Offline LAN pairing needs no public IP or hosted backend. Both devices must
be able to reach the bridge and each other on the local network.

1. Run the [local HTTPS pairing bridge](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md#one-step-lan-invites)
   on the LAN. The bridge address must match a certificate trusted by both
   devices. Use `-lan-app` to serve the built app locally, and open that local
   HTTPS address on both devices.
2. On the host, choose **Share → LAN without internet** if a mode selector
   is shown. Enter the **Bridge address** and **Host token**, then select
   **Connect LAN bridge**.
3. When **LAN bridge ready** appears, fill in the role, receiver name and
   invite limits, then select **Create invite**. Send the link, QR code or
   invite key. Keep the bridge running and its host token private.

## Joining from either kind of invite

Open the link, scan the QR code, or paste the invite key or link into
**Connect with an invite** in **Remote**. The connection starts automatically.
On mobile the app opens directly in the **Remote client** view, with **Live**
open by default; the other tabs shown depend on the role and bandwidth mode.
No sign-in, host approval or return pairing code is needed. If **Enable audio**
appears after connecting, select it to start playback.

Both modes send radio data and audio over encrypted WebRTC between the
browsers. Production uses direct paths only; the preview can also offer
optional TURN relay candidates alongside direct candidates for
operator-approved receivers, preferring a direct pair when available. Internet
invitations use hosted signaling, and offline invitations use the bridge to
exchange connection details.

## Roles, talkgroups and revocation

Choose a role for what the recipient should see, hear or control. For
example, the built-in **Listener** role gets live data and audio; **Monitor**
gets live data and plots without audio. For the full list, see
[host-enforced permissions](https://github.com/ilazim/DSDWeb/blob/main/docs/remote-access.md#permissions).

When connected, use **Talkgroups → Receive → Selected only**, add groups,
then select **Apply receive preferences**. On mobile, **Receive preferences**
is in **Listen**; **Controls** holds permitted receiver controls. A selection
cannot grant access outside the role.

To invalidate an invite and disconnect sessions using it, select **Revoke**
under **Issued invites** (internet) or **Open invites** (LAN) in **Share**.
For a single internet client, use **Invite devices → Revoke**.

For detailed controls, lists and new features, see the maintained
[operating guide](https://github.com/ilazim/DSDWeb/blob/main/docs/guide/README.md).
See [invite troubleshooting](Troubleshooting#a-receiver-invite-doesnt-connect)
and [release verification](Status-and-Roadmap#what-was-verified).
