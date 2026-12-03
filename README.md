# Gangway releases

Gangway lets you work with FTP, FTPS, SFTP and SSH servers from one app, on macOS, Windows or Linux. It's simple to use and easy on the eyes, with light and dark themes. Moving from FileZilla, WinSCP or MobaXterm? Import your servers and carry on where you left off.

## Download

Get the file for your system from the [latest release](https://github.com/pthanhtrung92/gangway-releases/releases/latest):

- Mac with Apple chip (M1 or newer): `Gangway-<version>-mac-arm64.dmg`
- Mac with Intel chip: `Gangway-<version>-mac-x64.dmg`
- Windows: `Gangway-<version>-win-x64.exe`
- Ubuntu, Debian: `Gangway-<version>-linux-amd64.deb`
- Other Linux: `Gangway-<version>-linux-x86_64.AppImage`

## Install

The app isn't signed, so macOS and Windows will warn you the first time you open it.

**macOS:** open the dmg and drag Gangway to Applications. If macOS won't open it, go to System Settings › Privacy & Security and click Open Anyway. Or run:

```bash
xattr -dr com.apple.quarantine /Applications/Gangway.app
```

Keep the app in Applications, otherwise it can't update itself. After an update macOS may ask for keychain access; click Always Allow.

**Windows:** run the exe. You don't need admin rights. If SmartScreen blocks it, click More info › Run anyway.

**Linux:**

```bash
sudo apt install ./Gangway-<version>-linux-amd64.deb
```

Or use the AppImage:

```bash
chmod +x Gangway-<version>-linux-x86_64.AppImage
./Gangway-<version>-linux-x86_64.AppImage
```

On Ubuntu 24.04 and newer the AppImage may not start because of AppArmor. Use the deb there. Saving passwords needs GNOME Keyring or KWallet.

## Updates

Gangway checks for updates once a week. To check now, or to turn the weekly check off, go to Settings › About.

When a new version is out, it shows up in the status bar. Click Download, then Restart Now. With the deb, Ubuntu asks for your password first. If you run the Mac app from the dmg, or have an old deb, Download opens the installer in your browser and you install it by hand.

Your servers and settings stay as they are.

## Data and logs

Data is in `~/Library/Application Support/Gangway` on macOS, `%APPDATA%\Gangway` on Windows and `~/.config/Gangway` on Linux. Logs are in Settings › About › Logs.

## Maintainers

GitHub Actions uploads the releases from the source repo, so don't upload anything by hand. Never delete the `latest*.yml` or `.blockmap` files from a release, or installed apps won't find updates.
