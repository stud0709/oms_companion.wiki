# Nostr Connection & Device Pairing

**Nostr Connection** connects *omsCompanion* on your desktop PC with the *OneMoreSecret* app on your smartphone over decentralized Nostr relays, enabling seamless, zero-configuration cryptographic data exchange across any network.

Once paired, cryptographic requests (such as requesting the AES key for file decryption) are dispatched as Nostr events over the relay pool instead of the QR code sequence you are familiar with.

---

## Why Nostr?

Traditional local network pairing required both your PC and phone to reside on the same Wi-Fi subnet without firewall barriers. Nostr pairing leverages lightweight, decentralized WebSocket relays to provide:

- 🌐 **Global Reach**: Works across cellular 4G/5G, corporate networks, guest Wi-Fi, and VPNs without configuration.
- 🔒 **End-to-End Security**: Payloads exchanged over relays are protected using asymmetric cryptography. Relays act solely as blind message routers and cannot inspect the contents.
- ⚡ **Instant Response**: File decryption keys and cryptographic requests are transferred in milliseconds without manual camera scanning or keyboard typing.
- 🛡️ **Ephemeral & Private**: Each pairing session generates a single-use Schnorr keypair (BIP-340) and a randomized 32-byte session topic hex.

---

## Pairing Procedure

### Step 1: Open Nostr Pairing in omsCompanion

Right-click the *omsCompanion* system tray icon and select **Nostr Pairing... &rarr; Connect**.

[[/images/nostr_pairing.png|alt=Nostr Pairing Configuration Dialog]]

- **Request Timeout (seconds)**: Duration *omsCompanion* will wait for a response from the phone before timing out (default: 120s).
- **Relay URLs**: List of WebSocket relay endpoints used for message exchange.
  - *Default Relays*:
    - `wss://relay.damus.io`
    - `wss://nos.lol`
    - `wss://relay.snort.social`
    - `wss://nostr.mom`
  - You can add private or custom relays and click **Reset to Defaults** if needed.

---

### Step 2: Display Pairing Prompt

Click **Start** in the dialog. *omsCompanion* connects to the relay pool, subscribes to the session topic, and displays the **Nostr Pairing QR Code Sequence** and the Nostr topic prefix (a part of the unique ID of the communication channel being established between *omsCompanion* and your phone).

---

### Step 3: Scan with OneMoreSecret

1. Open the *OneMoreSecret* app on your phone, scan the pairing code and decrypt handshake data.
2. Make sure the prefix matches. Accept pairing.

[[/images/nostr_pairing_1.png|alt=Scanning Pairing Code]]

3. OneMoreSecret parses the topic and relay list, connects to the relay pool, and transmits a `ping` handshake event.
4. *omsCompanion* receives the ping, sends a `pong` reply, and automatically closes the QR dialog.
5. The tray menu updates to display: **Nostr Pairing ✓**.
6. OneMoreSecret displays the Nostr pairing badge:

[[/images/nostr_pairing_2.png|alt=Pairing Active]]

---

## Daily Operation with Nostr Pairing

With pairing active, optical QR scanning is bypassed in favor of encrypted relay communication. *OneMoreSecret* receives the event in the background and shows the fingerprint dialog.

- **File Decryption**: When you decrypt a `.oms00` file, *omsCompanion* transmits the key request over Nostr. *OneMoreSecret* receives the event in the background, shows the fingerprint dialog and sends the response containing the file key back via Nostr within a second.
- **Passwords & Tokens**: The follow-up procedure remains exactly the same.

---

## Disconnecting & Session Management

- **Manual Disconnect**: Right-click the tray icon and select **Nostr Pairing... &rarr; Disconnect**. *omsCompanion* broadcasts a disconnect event and closes all WebSocket connections.
- **Automatic Cleanup**: When *omsCompanion* exits, the active session is terminated automatically.
- **Disconnect in OneMoreSecret**: Tap `Clear` to the right of the Nostr badge.
- **Reconnecting**: Simply repeat the pairing procedure at any time to establish a new session.

---

## Troubleshooting & Best Practices

| Issue | Solution |
| :--- | :--- |
| **Relay Connection Timeout** | Verify your internet connection. If certain relays are blocked in your network, add custom relays in the pairing configuration dialog. |
| **Pairing Drops After Reopening App** | Pairing sessions are deliberately ephemeral for maximum security. Re-pair your devices when starting a new session. |
| **Firewall / Proxy Restrictions** | Ensure outbound WebSocket (`wss://` port 443) connections are allowed in your local environment. |
