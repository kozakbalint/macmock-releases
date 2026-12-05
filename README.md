# MacMock

MacMock is a Mac app that mocks the location of iOS Simulators, physical iOS devices and Android emulators. This repo holds its release builds and [changelog](CHANGELOG.md).

## Requirements

- A Mac with Apple Silicon
- macOS 26 or later
- Xcode, for iOS Simulators and physical iOS devices

## Install

Run this in Terminal:

```bash
curl -fsSL https://github.com/kozakbalint/macmock-releases/releases/latest/download/install.sh | bash
```

The script downloads the latest `MacMock.dmg`, checks its checksum, and installs `MacMock.app` into `/Applications`. Then open MacMock from Applications or Spotlight.

If `/Applications` isn't writable for your user, the script doesn't use `sudo`. It saves the DMG to `~/Downloads` and opens it in Finder. Drag MacMock onto Applications and enter an administrator's password when Finder asks.

> [!IMPORTANT]
> Install with the command above, not by downloading the DMG in a browser. The builds aren't notarized, so macOS blocks an app downloaded in a browser. `curl` doesn't mark the download that way, so the app opens without a warning.

## Update

Click **Update** in MacMock's toolbar when a new version is available, or run the install command again.

## Install a specific version

```bash
curl -fsSL https://github.com/kozakbalint/macmock-releases/releases/latest/download/install.sh | bash -s -- --version 0.1.0
```

To go back to an older version, use the same command. The script asks before downgrading, because data migrated by a newer version may not open in an older one.
