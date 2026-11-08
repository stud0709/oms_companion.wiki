# FileSync: Maintain an Encrypted Mirror of Your Files

**FileSync** is a built-in utility in *omsCompanion* designed to mirror a local folder into an encrypted destination folder (such as a cloud sync directory) on the fly.

---

## Intended Use Case

Cloud storage providers frequently scan, index, and analyze user files. If you want to keep sensitive archives (e.g., personal documents, e-books, financial records) synchronized to the cloud without exposing plain text files, FileSync:

- Encrypts files individually using your RSA public key before copying to the cloud folder.
- Calculates and stores SHA-256 hashes of your local files to re-encrypt only modified or new files.
- Automatically removes deleted files from the destination mirror.

> [!IMPORTANT]
> **Do not modify files directly in the destination folder**. FileSync tracks state and hashes from the source folder; manual edits in the destination folder will corrupt mirror consistency.

---

## Interface & Configuration

Launch FileSync by right-clicking the system tray icon and selecting **FileSync**.

[[/images/filesync.png|alt=FileSync Main Window]]

---

### 1. Profile Management

[[/images/filesync_profile.png|alt=FileSync Profile Controls]]

From left to right:

- **Open Profile**: Load a previously saved synchronization configuration (`.properties`).
- **New Profile**: Clear current configuration and start fresh.
- **Save As**: Save current settings and file hashes to a new profile file.
- **Save**: Overwrite active profile.
- **Delete Profile**: Remove saved profile configuration.

---

### 2. Directory Settings

[[/images/filesync_directories.png|alt=FileSync Directory Settings]]

- **Source Directory**: The local folder containing your plaintext files.
- **Destination Directory**: The target folder where `.oms` encrypted files will be placed (e.g., your OneDrive, Dropbox, or Nextcloud local folder).

---

### 3. Source File List

[[/images/filesync_source.png|alt=FileSync Source Files]]

Columns displayed:

- **Depth**: Directory tree level.
- **Icon**: Folder or file indicator.
- **Mirror Status**: Indicates synchronization status (`New`, `Unchanged`, `Updated`, `Deleted`, `Error`).
- **Filename**: Relative path within the directory structure (hover to see full path tooltip).

---

### 4. Inclusion and Exclusion Rules

[[/images/filesync_include.png|alt=FileSync Inclusion and Exclusion]]

You can define granular filters using standard wildcard patterns:

- `*`: Matches any sequence of characters.
- `?`: Matches a single character.

**Pattern Examples**:

- `*.pdf`: Matches all PDF files in any folder.
- `archive\*.pdf`: Matches PDF files located specifically inside subfolder `archive`.
- `*\backup\*.zip`: Matches zip files in any `backup` subfolder throughout the tree.

> [!NOTE]
> If **Inclusion rules** are specified, only files matching at least one inclusion rule are evaluated. Afterwards, **Exclusion rules** are applied to filter out unwanted items (e.g., `desktop.ini`, `Thumbs.db`, `.DS_Store`).

---

### 5. Actions Workflow

[[/images/filesync_actions.png|alt=FileSync Actions]]

A typical synchronization cycle follows these steps:

1. Select **Source** and **Destination** directories.
2. Select your **Encryption Public Key**.
3. Click **Analyze Directory** (1st button): Scans the source directory and populates the file list with detected changes against stored hashes.
4. (Optional) Adjust **Inclusion / Exclusion rules**.
5. Click **Start Mirroring** (2nd button): Encrypts changed/new files, upgrades legacy-format mirrors and copies them to the destination directory, deleting obsolete mirror files.
6. Save your profile to preserve hash states for subsequent runs.

---

### 6. Status Bar Metrics

[[/images/filesync_status.png|alt=FileSync Status Bar]]

The status bar provides live progress indicators:

- **Error Count**: Files that failed to process (toggle to filter error items only).
- **Deleted Files**: Count of files removed from source and purged from mirror.
- **Unchanged Files**: Count of files with matching source hashes and current-format mirrors skipped during sync.
- **Mirrored Files**: Count of new or updated files encrypted and written.
- **Remaining Files & Size**: Live remaining queue count and total bytes.

## Legacy mirrors

On the first sync after upgrading, every included legacy mirror is regenerated from the plaintext source with the selected public key, even when its source checksum is unchanged. A legacy file renamed to .oms is still detected by its binary format. No decryption or phone key exchange is needed.

New ciphertext is staged and atomically published as .oms; its old .oms00 copy is removed only afterward. Failure or cancellation preserves the previous copies. Unrecognized future OMS versions are reported as errors rather than overwritten with an older format.

This is a one-time migration per file. Later syncs skip unchanged current-format mirrors; an interrupted run resumes without rewriting files already upgraded and matched by the saved source checksum. Changing the selected RSA recipient or source contents still triggers encryption as usual. Keep any independent historical backups outside the managed mirror directory.
