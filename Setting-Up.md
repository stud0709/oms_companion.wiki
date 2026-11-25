# Setting Up omsCompanion

This guide covers system requirements, installation, starting the application, and navigating the system tray interface.

---

## System Requirements

- **Java Runtime Environment (JRE) / JDK**: Version 17 or higher is required.
- **Operating System**: Windows, Linux, or macOS. Desktop mode requires a graphical environment (JavaFX / System Tray); CLI encryption runs without a desktop UI.

---

## Installation & First Run

1. Download the latest release `.zip` or `.jar` from the [omsCompanion Releases](https://github.com/stud0709/oms_companion/releases) page.
2. Extract the archive into a dedicated directory (for example, inside your user directory: `C:\Users\<username>\omscompanion` or `~/omscompanion`).

### Launch Options

Depending on your environment, choose one of the following methods to start *omsCompanion*:

- **Direct Jar Execution**:
  If Java 17+ is associated with `.jar` files on your system, simply double-click `omscompanion.jar`.

- **Command Line / Batch Script (`oms.cmd`)**:
  If Java is available in your system `PATH`:
  ```cmd
  java -jar omscompanion.jar
  ```

- **Custom Java Path (`omscompanion.cmd`)**:
  If you have multiple Java versions installed or Java is not on your `PATH`, specify the full binary path:
  ```cmd
  "C:\Program Files\Java\jdk-17\bin\java" -jar omscompanion.jar
  ```

- **Silent / Background Execution (No Console Window)**:
  To launch omsCompanion without keeping a command prompt window open on Windows, use `javaw`:
  ```cmd
  start javaw -jar omscompanion.jar
  ```

---

## One-shot CLI encryption

Requires a build containing the CLI feature; the previously published v1.1 binaries do not include it.

Run `java -jar omscompanion.jar encrypt --key "My key" "C:\Documents\report.pdf"` to create `C:\Documents\report.pdf.oms` and exit. This mode needs no desktop UI and can run alongside the tray application. It does not touch the clipboard, desktop preferences, temporary files, remote-action listener, or Nostr connections.

Keys default to the current directory's `public` folder. Use `--key-dir "C:\path\to\omscompanion\public"` when running from another directory, `--output "C:\Backups\report.oms"` to choose the destination, and `--force` to replace an existing output. The source and public key cannot be overwritten. `oms.cmd` forwards these arguments too. Run `java -jar omscompanion.jar --help` for usage. Exit codes: 0 success/help, 1 file/encryption error, 2 invalid arguments.

## System Tray Integration

After launch, *omsCompanion* runs quietly in your **system tray** (notification area).

### Tray Icon Interactions

- **Double-Click (Left Mouse Button)**:
  Triggers clipboard processing:
  - If the clipboard contains plain text, it prompts to **encrypt** it with a chosen public key.
  - If the clipboard contains encrypted text (decoded `%OMS-` marker or legacy `oms00_` prefix), it opens the **QR Code Pop-up** sequence for scanning with OneMoreSecret.
  - If the clipboard contains files, it initiates **file encryption** or **file decryption**.

- **Right-Click (Context Menu)**:
  Provides access to all application modules and settings:
  - **Cryptography**: Generate new private keys, open the public keys folder, import public keys.
  - **Monitor Clipboard**: Toggle automatic background monitoring for encrypted payloads.
  - **FileSync**: Open the encrypted folder mirror manager.
  - **Nostr Pairing...**: Connect or disconnect pairing with your smartphone via Nostr relays.
  - **Password Generator**: Open the random password generator utility.
  - **Exit**: Safely terminate omsCompanion.

---

## Configuration & Storage

*omsCompanion* creates an `omscompanion.properties` file in its working directory to persist preferences, such as:
- Preferred Nostr relay list (`nostr_relays`)
- Request timeout settings (`request_timeout_s`)
- Default encryption keys and clipboard monitoring preferences

Public keys used for encryption are stored in the `./public` subfolder.

---

## Disclaimer

> [!NOTE]
> *omsCompanion* is provided under the Apache 2.0 License. Always ensure you keep secure physical or printed backups of your private master keys generated during setup.

Clipboard recognition accepts new bare Base64 whose decoded bytes begin with `%OMS-` and legacy `oms00_` text. Update the phone before using new output; see [OMS v1 transition](Protocol-Transition).
