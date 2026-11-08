# Key Management

*omsCompanion* and *OneMoreSecret* use asymmetric RSA cryptography (RSA-4096 / RSA-2048). Your **Private Key** resides exclusively on your smartphone (or secure offline backup) and is required for decryption. Your **Public Key** can be shared freely and is used by *omsCompanion* to encrypt data.

---

## Creating a Private Key

You can generate a new master keypair directly on your desktop PC using omsCompanion or on your smartphone using the OneMoreSecret app.

To generate a key in omsCompanion:

1. Right-click the system tray icon and navigate to **Cryptography... &rarr; New Private Key**.
2. Complete the key generation form:

[[/images/new_private_key.png|alt=New Private Key]]

- **Alias**: A friendly name to identify the keypair (e.g., `Personal`, `Work`).
- **Key Size**: RSA key length (typically 2048 or 4096 bits).
- **Transport Password**: Encrypts the private key inside the backup document and during QR transmission.
- **Store Public Key for later use**: When checked, automatically exports and registers the public key into omsCompanion's `./public` directory so you can immediately begin encrypting data on this PC.

> [!IMPORTANT]
> **Store the generated HTML backup file securely or print it out**. Memorize or securely record your **Transport Password**. If you restore your key on a new phone in the future, you will need this password.

### Importing the Generated Key into Your Phone

1. After clicking **Create**, omsCompanion renders a dynamic sequence of QR codes on your screen.
2. Open the **OneMoreSecret** app on your phone and open the QR scanner.
3. Point your camera at the screen to scan the complete animated sequence.
4. When prompted on your phone, enter the **Transport Password** to finalize importing the private key into Android Keystore.

---

## Importing an Existing Public Key into omsCompanion

If you generated your keypair on your phone or restored it from a physical backup, you must import the **Public Key** into *omsCompanion* so it can encrypt secrets for you.

1. On your phone in **OneMoreSecret**, navigate to **Key Management**, select your key, and choose **Share / Export Public Key**.
2. In *omsCompanion*, right-click the tray icon and select **Cryptography... &rarr; Import Public Key**.

[[/images/public_key_import.png|alt=Import Public Key]]

3. Paste or Auto-Type the BASE64 encoded public key string into the **Key Data (BASE64)** field.
4. Provide an **Alias** for this key and click **Save**.

The public key file (`<alias>.x.509`) will be saved in the `./public` subfolder of omsCompanion.

---

## Managing Public Key Files

- To view, backup, or delete public keys stored on your PC, select **Cryptography &rarr; Public Key Folder** from the tray menu.
- Any valid `.x.509` public key placed in this directory will automatically appear in omsCompanion's encryption key selectors.
- You can mark one key as **Default** in the encryption dialog so it is pre-selected for quick operations.

New backups use a v1 password envelope and a 32-bit PBKDF2 iteration count. Phone import validates the RSA pair before replacement and can recover the known historical 600000-iteration default overflow. Existing public/private keys and legacy backups stay valid. See [OMS v1 transition](Protocol-Transition).
