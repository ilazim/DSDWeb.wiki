# Sharing a Receiver

Receiver sharing is available on the [hosted preview](https://dsdweb-preview.lazim99.workers.dev).
Use desktop Chrome or Edge for the host and keep its tab open. Start a decode
in **Monitor**, then go to **Share** and turn on **Share this receiver**.

## Over the internet

1. The host signs in from the status bar. Under **Share → Invite link or key**,
   register the receiver if this is the first time.
2. Set the invite's role, validity and uses, then select **Create invite link**.
3. Send the link, QR code or invite key to the recipient. This also works on
   the same Wi-Fi when both devices have internet access.

## On a LAN without internet

1. Run the [HTTPS pairing bridge](https://github.com/ilazim/DSDWeb/blob/remote-access/bridge/README.md#one-step-lan-invites)
   on the same LAN. Both devices must trust its certificate, and the address
   must match the certificate. The bridge can also serve the built preview
   app so both devices can open it locally without internet access.
2. On the host, choose **Share → LAN without internet** (if a mode selector
   is shown). Enter the bridge's HTTPS address and host token, then select
   **Connect LAN bridge**. The host can stay signed out.
3. When the bridge is ready, create an invite and send its link, QR code or
   invite key. Keep the bridge running and keep its host token private.

## Joining from either kind of invite

Open the link, scan the QR code, or paste the invite key or link once in
**Remote → Connect with an invite**. The connection starts automatically.
The recipient does not sign in, wait for host approval, or pass any pairing
codes back to the host. The host controls what the recipient can see, hear
and change, and can revoke access in **Share**.

Radio data goes straight between the browsers over WebRTC. Internet invites
use hosted signaling; offline invites use the bridge for signaling. TURN
relay is deferred, so internet sharing needs a working direct connection.

See the [preview README](https://github.com/ilazim/DSDWeb/blob/remote-access/README.md)
for feature details and [Status, Preview and Planned Features](Status-and-Roadmap)
for what has been verified.
