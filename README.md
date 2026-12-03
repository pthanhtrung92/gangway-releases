# Gangway releases

Installers for **Gangway**, a desktop FTP · FTPS · SFTP · SSH client for macOS, Windows and Linux.

Gangway keeps all your servers in one list. Open one and you get your local files next to the server's, side by side: drag files between them, and the transfer queue shows each file's progress. You can also open an SSH terminal on the same server, connect through a jump host, and import your servers from FileZilla, WinSCP, MobaXterm or `~/.ssh/config`. Passwords are stored encrypted by your system.

This repository holds only the release files. Gangway checks the [latest release](https://github.com/pthanhtrung92/gangway-releases/releases/latest) here for updates.

## Download

Open the [latest release](https://github.com/pthanhtrung92/gangway-releases/releases/latest) and pick the file for your computer under **Assets**:

| System | File |
|---|---|
| macOS, Apple silicon (M1 and later) | `Gangway-<version>-mac-arm64.dmg` |
| macOS, Intel | `Gangway-<version>-mac-x64.dmg` |
| Windows 64-bit | `Gangway-<version>-win-x64.exe` |
| Ubuntu / Debian | `Gangway-<version>-linux-amd64.deb` |
| Other Linux (x86_64) | `Gangway-<version>-linux-x86_64.AppImage` |

Not sure which Mac you have? Apple menu › **About This Mac**: "Chip Apple M…" means Apple silicon, "Processor Intel…" means Intel.

You don't need the other files (`.zip`, `.blockmap`, `latest*.yml`). Gangway uses them to update itself.

## Install

The builds are not code-signed, so the system may warn you the first time. This is expected.

### macOS

1. Open the dmg and drag **Gangway** to **Applications**.
2. Open Gangway from Applications. If macOS says it can't be opened, go to System Settings › **Privacy & Security**, scroll down and press **Open Anyway**. Or run:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Gangway.app
   ```

Run Gangway from **Applications**, not from inside the dmg, so it can update itself. macOS may ask for keychain access after an update; press **Always Allow**.

### Windows

Run the `.exe`. It installs for your user only and doesn't need admin rights. If SmartScreen shows "Windows protected your PC", press **More info** › **Run anyway**.

### Linux

- **deb** (Ubuntu, Debian):

  ```bash
  sudo apt install ./Gangway-<version>-linux-amd64.deb
  ```

- **AppImage**:

  ```bash
  chmod +x Gangway-<version>-linux-x86_64.AppImage
  ./Gangway-<version>-linux-x86_64.AppImage
  ```

  On Ubuntu 24.04 and later the AppImage may not start because AppArmor blocks the Chromium sandbox. Use the deb there.

Saving passwords needs a system keyring (GNOME Keyring or KWallet).

## Updating

Gangway checks for a new version once a week. To check now, go to Settings › About › **Check Now**, or use **Check for Updates…** in the menu. To turn the weekly check off, untick Settings › About › **Check for updates automatically**.

When a new version is out, the status bar shows `↑ Update <version>`. Nothing is downloaded until you press **Download**.

- **Windows, AppImage, macOS (installed in Applications) and deb:** Gangway downloads the update. Press **Restart Now** to install it and open the new version. On the deb, Ubuntu asks for your password first.
- **Otherwise** (for example macOS running from the dmg, or an older deb): **Download** opens the installer in your browser. Install it as above, replacing the old copy.

Your servers, settings and known hosts are kept when you update.

## Where Gangway keeps its data

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/Gangway` |
| Windows | `%APPDATA%\Gangway` |
| Linux | `~/.config/Gangway` |

Logs: Settings › About › **Logs**.

## For maintainers

Releases are built and uploaded by GitHub Actions from the source repository. Don't upload files by hand. Don't delete `latest.yml`, `latest-mac.yml`, `latest-linux.yml` or the `.blockmap` files from a release: without them, installed copies stop finding updates.
