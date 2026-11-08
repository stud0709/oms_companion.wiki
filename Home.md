# omsCompanion Wiki

See [OMS v1 transition](Protocol-Transition) for the coordinated upgrade, legacy compatibility and new output formats.

Welcome to the **omsCompanion** documentation!

**omsCompanion** is the supplementary desktop companion software for [OneMoreSecret](https://github.com/stud0709/OneMoreSecret). Its primary purpose is to securely bridge the **Air Gap** between your desktop PC and the OneMoreSecret application on your smartphone, enabling seamless cryptographic operations without exposing sensitive private keys to your computer or the network.

---

## 🌟 Key Features

- 🔐 **Air Gap Security**: Encrypt and decrypt data using high-speed optical QR code sequences between PC and smartphone, keeping master private keys isolated on your phone.
- ⚡ **Nostr Connection**: Zero-configuration, firewall-traversing device pairing over decentralized Nostr relays for automated key exchange.
- 📋 **Clipboard Automation**: Automatically monitor the clipboard to encrypt text/credentials or detect decoded `%OMS-` markers or legacy `oms00_` messages and render QR codes on the fly.
- 🎬 **Animated GIF Export**: Save QR code sequences as animated `.gif` files or Base64 data URIs for embedding directly into Markdown, HTML documents, or notes.
- 📁 **File Encryption & Decryption**: Secure files of any size using hybrid RSA + AES-256 encryption (`.oms` output, `.oms00` imports) and decrypt them over the air gap.
- 🔄 **FileSync**: Maintain an encrypted mirror of folders in the cloud while retaining complete privacy and hash-based incremental synchronization.
- 🎲 **Password Generator**: Generate cryptographically strong passwords with customizable character classes, similarity exclusions, and instant encryption.

---

## 📚 Documentation Index

| Guide | Description |
| :--- | :--- |
| **[Setting Up](Setting-Up)** | System requirements (Java 17+), launch configurations, background operation, and tray menu basics. |
| **[Key Management](Key-Management)** | Generating RSA master keys, backup HTML documents, phone import sequences, and managing public keys. |
| **[Passwords & TOTP](Passwords-and-TOTP)** | Encrypting clipboard data, decrypting secrets via QR popups, GIF generation, and password generation. |
| **[File Encryption & Decryption](File-Encryption-and-Decryption)** | Encrypting files (`.oms` output; legacy `.oms00` imports), air-gap file decryption architecture with single-use transport keys. |
| **[FileSync](FileSync)** | Setting up encrypted directory mirrors, profile controls, inclusion/exclusion wildcard rules, and status monitoring. |
| **[Nostr Connection](Nostr-Connection)** | Pairing omsCompanion with OneMoreSecret over Nostr relays for fast, automated encrypted communication. |

---

## 🔗 Related Projects & Resources

- **[OneMoreSecret Repository](https://github.com/stud0709/OneMoreSecret)**: The Android app that holds your private keys and manages secure credentials.
- **[omsCompanion Source Repository](https://github.com/stud0709/oms_companion)**: Source code, releases, and issue tracker.
- **[Report an Issue / Request Feature](https://github.com/stud0709/oms_companion/issues)**: Open a GitHub issue for bugs or enhancements.
