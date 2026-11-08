# Nostr Connection & Device Pairing

Nostr pairing sends secrets and key requests between omsCompanion and OneMoreSecret through WebSocket relays.

## Pairing

1. Right-click the system tray icon and choose **Nostr Pairing → Connect**.
2. Select the request timeout and relay URLs, then click **Start**.
3. Scan and decrypt the QR sequence with the updated OneMoreSecret app.
4. Compare the displayed topic prefixes and accept pairing.
5. The encrypted acknowledgment closes the QR dialog and the tray menu shows the active pairing.

[[/images/nostr_pairing.png|alt=Nostr pairing configuration]]

## Daily use and disconnection

Copy a `.oms` or legacy `.oms00` file and start decryption as usual. With pairing active, the key exchange goes over Nostr; authorize the request on your phone. Password and OTP workflows also use the paired transport.

Select **Nostr Pairing → Disconnect** to close the connection, or tap **Clear** beside the phone's pairing badge. Companion keeps no resumable pairing across process restarts; pair again after exiting.

## Transport and compatibility

Pairing is an RSA-encrypted application-10 envelope containing a random topic, 256-bit PSK, transport version, relay list, request timeout and session cleanup TTL. A configured RSA public key is required. Update both peers and recreate old pairings. OneMoreSecret sends one encrypted `paired` acknowledgment; there is no ping/pong handshake.

Kind-25000 events carry PSK-encrypted, versioned payloads. AES-GCM authenticates the topic, signed sender public key and timestamp. Event signatures are checked, and the accepted timestamp window is now−60 through now+30 seconds. Authenticated UUID message IDs prevent duplicate operations. Key responses must match a pending request; a raw paired AES key is accepted only inside authenticated transport for that request. Secret messages remain RSA-encrypted inside the transport.

The default request timeout is 120 seconds. The separate 24-hour session expiry clears stale pairings on use/resume; it is a convenience feature. Android and the PWA persist replay state before dispatch; Companion holds it for the lifetime of its active pairing. Relays can observe topics, timing and signed sender keys, and can delay or drop delivery.

See the [wire specification](https://github.com/stud0709/OneMoreSecret/blob/master/docs/protocol-v1.md) and [OMS v1 transition](Protocol-Transition).
