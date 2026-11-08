# Passwords and TOTP Tokens

*omsCompanion* makes it effortless to encrypt passwords, credentials, and TOTP (time-based one-time password) authentication tokens on your desktop and decrypt them via your smartphone using optical QR codes.

---

## Encrypting Data

Whenever you want to encrypt a password, TOTP secret URI (`otpauth://...`), or plain text note:

1. Copy the text to your clipboard.
2. Double-click the *omsCompanion* system tray icon (or select **Encrypt Clipboard Content**).
3. The encryption dialog appears:

[[/images/encrypting.png|alt=Encrypting Data]]

### Options in the Encryption Dialog

- **Public Key Selection**: Choose which public key to use. Selecting **Default** remembers this key for future operations.
- **Output Formats**:
  - **Encrypted text (bare OMS v1 Base64)**: Copies the ciphertext directly back to your clipboard.
  - **Animated GIF File (`.gif`)**: Generates an animated `.gif` containing the multi-frame QR sequence.
  - **Base64 Data URI**: Generates `data:image/gif;base64,...` format suitable for embedding inside Markdown notes, HTML files, or documentation.

---

## Decrypting Passwords and TOTP Secrets

### Automatic Clipboard Monitoring

By default, *omsCompanion* continuously monitors the clipboard for encrypted data.
- You can enable or disable this feature at any time by toggling **Monitor Clipboard** in the system tray menu.

### Decryption Workflow

1. Copy OMS v1 Base64 or legacy `oms00_` ciphertext on your PC (from a document, password manager, or note).
2. *omsCompanion* detects the ciphertext and displays the **QR Code Pop-up**:

[[/images/QR_pop_up.png|alt=QR pop-up]]

3. Point the **OneMoreSecret** QR scanner on your smartphone at your computer monitor.
4. OneMoreSecret decodes the stream, decrypts the payload with your private key in the Android Keystore, and can automatically type it into your active field (via Bluetooth/USB keyboard emulation) or display it securely.

> [!TIP]
> Right-clicking the QR pop-up window reveals context actions to save the current sequence as an animated `.gif` file or inspect raw data.

---

## Password Generator

*omsCompanion* includes a built-in password generator that produces cryptographically strong, random passwords and lets you encrypt them in a single step.

Open the generator from the tray menu: **Password Generator**.

[[/images/password_generator.png|alt=Password Generator]]

### Features

- **Character Sets**:
  - `A...Z`: Upper-case letters
  - `a...z`: Lower-case letters
  - `0...9`: Digits
  - `!"&#...`: Special symbols and punctuation
  - **Exclude Similar**: Filters out easily confused glyphs (e.g., `1`, `I`, `l`, `|` and `0`, `O`).
- **Length Slider**: Adjust password length from short PINs to long passphrases.
- **Interactive Editing**: You can manually adjust the generated password directly in the preview box.
- **Direct Encryption**: Click the encryption action to encrypt the result with your chosen public key and copy it straight to your clipboard.

## Current text format

New clipboard/QR ciphertext is bare Base64 whose decoded bytes begin with `%OMS-` and version 1. The `oms00_` notation in older examples denotes legacy artifacts, which remain readable. Existing stored secrets need no conversion. See [OMS v1 transition](Protocol-Transition).
