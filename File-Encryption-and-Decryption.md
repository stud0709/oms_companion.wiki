# File Encryption and Decryption

*omsCompanion* enables strong, hybrid asymmetric-symmetric encryption for local files, protecting large documents, archives, and media using RSA and AES-256 (`.oms` format).

---

## Cryptographic Architecture

Files cannot be encrypted directly with RSA due to size constraints. Instead, *omsCompanion* utilizes a hybrid encryption scheme:

1. A cryptographically secure, random **256-bit AES key** is generated for the file.
2. The file data is encrypted using authenticated AES-256-GCM chunk records.
3. The AES key is encrypted using your **RSA Master Public Key** and stored in the `.oms` file header along with initialization vectors and metadata.

---

## Encrypting Files

1. Select one or more files in your file manager (e.g., Windows File Explorer) and copy them to the clipboard (`Ctrl+C`).
2. Double-click the *omsCompanion* system tray icon.
3. Select your target public key from the dropdown.
4. Output handling:
   - **Single File**: The encrypted `.oms` file is placed in your clipboard, ready to paste anywhere.
   - **Multiple Files**: You will be prompted to select a destination directory where all `.oms` files will be saved.

> [!TIP]
> For continuous, automated directory mirroring and backup encryption, see the **[FileSync](FileSync)** utility.

---

## Encrypting from scripts or a terminal

Requires a build containing the CLI feature; the previously published v1.1 binaries do not include it.

```cmd
java -jar omscompanion.jar encrypt --key "My key" "C:\Documents\report.pdf"
java -jar omscompanion.jar encrypt --key "My key" --output "C:\Backups\report.oms" "C:\Documents\report.pdf"
```

The first command produces `report.pdf.oms` next to the source. Use an imported key alias, with or without its `.x.509` suffix. Keys are read from `./public`; `--key-dir` selects another key folder. Add `--force` to replace an existing output; the input and key file are always protected from replacement. Encryption streams into an encrypted staging file, then publishes the completed file. The plaintext source is retained. Output uses the same OMS v1 file format as desktop encryption and can be decrypted using the workflows below.

This command exits after encryption without starting the UI, clipboard watcher, remote execution listener, or Nostr. It prints the destination on success and errors to stderr. Exit codes are 0 (success/help), 1 (file or encryption failure), and 2 (invalid arguments). `java -jar omscompanion.jar --help` lists all options; `oms.cmd` also forwards command-line arguments.

## Decrypting Files Over The Air Gap

Because files are decrypted on your PC but the RSA private key never leaves your phone, *omsCompanion* uses an ephemeral **Transport Key Pair** mechanism:

```
[ PC: omsCompanion ]                             [ Phone: OneMoreSecret ]
  1. Generate Ephemeral RSA Transport Keypair
  2. Extract Encrypted AES key from .oms
  3. Show QR sequence: (Encrypted AES key + Transport PubKey)
             ────────────── Optical QR Scan ─────────────►
                                                   4. Decrypt AES key with Master Private Key
                                                   5. Re-encrypt AES key with Transport PubKey
                                                   6. Output Key Response (Base64)
             ◄─── Auto-Type into Text Box / Nostr ────────
  7. Decrypt Key Response with Transport PrivKey
  8. Decrypt .oms file on PC
```

### Step-by-Step Air Gap Decryption

1. Copy the encrypted `.oms` file to your clipboard.
2. Double-click the *omsCompanion* system tray icon.
3. omsCompanion displays a QR pop-up with a text entry box at the bottom:

[[/images/QR_pop_up_text_entry.png|alt=QR pop-up with text entry]]

4. Scan the QR code sequence using the **OneMoreSecret** app on your phone.
5. OneMoreSecret decrypts the AES key with your smartphone's private key, encrypts it with the ephemeral transport public key, and produces the **Key Response**.
6. Use OneMoreSecret's **Auto-Type** feature (or paste) to enter the Base64 Key Response into the text box below the QR code.
7. omsCompanion decrypts the response, recovers the original AES key, and outputs the decrypted file to your folder.

---

## High-Speed Decryption via Nostr Pairing

When paired with your phone via **[Nostr Connection](Nostr-Connection)**, you do not need to scan QR codes or type key responses manually:
- The key request and key response are exchanged automatically via encrypted Nostr relay events in sub-second time.
- File decryption completes instantly while maintaining end-to-end security.

## Compatibility and failure handling

Legacy `.oms00` files remain readable, including their original CBC/GCM algorithms. New files use `%OMS-` binary framing and `.oms`; renamed v1 files are detected by their marker. New key requests include a random request ID and target-format version. Paired responses carry the AES key inside authenticated Nostr transport; QR responses wrap it for the ephemeral public key. Responses must match the pending request. Decryption uses a sibling staging file, validates the final authenticated record and atomically publishes only on success. Cancellation or corruption preserves any existing destination.
