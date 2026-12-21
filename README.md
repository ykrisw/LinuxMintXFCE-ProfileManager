# LinuxMintXFCE ProfileManager 1.0.0

A lightweight graphical profile manager for Linux Mint XFCE, based on the accepted Preview 20 implementation. Target platform: Linux Mint 22.3 XFCE.

## Features

- Named profiles with separate save and activation actions.
- Native application menu entry; optional tray icon and interface autostart, disabled by default.
- System theme by default, light and dark overrides; Polish and English UI.
- Power profiles: performance, balanced, power-saver; only supported options are selectable.
- Discovers installed, verified optional services and displays their status. Supports selected network, radio and USB settings with input-safety protections.
- Validates dependencies and operations, verifies results, attempts rollback, and reports failures or skipped unavailable settings.
- Persists the active profile independently of the GUI and uses existing system mechanisms, without kernel modifications or replacing the system power manager.

## Installation

Download the DEB and its SHA-256 checksum from [Releases](https://github.com/ykrisw/LinuxMintXFCE-ProfileManager/releases).

Verify the downloaded package against its checksum. Install using Linux Mint's package installer or:

```sh
sudo apt install ./LinuxMintXFCE-ProfileManager_1.0.0_all.deb
```

Open the application from the system menu. Start with a profile that does not change networking or input devices on a remote or gateway system. Only change services you understand; keep a local recovery path.

To remove the package, use the system package manager or:

```sh
sudo apt remove linux-mint-xfce-profile-manager
```

## Development

The owner has accepted the Preview 20 implementation as the basis for version 1.0.0. The project remains open to future improvements and maintenance. Automated tests exercise simulated backends and package integration; real GTK, Polkit, hardware and networking behavior varies by system. See [development and build instructions](docs/DEVELOPMENT.md).

Use [GitHub Issues](https://github.com/ykrisw/LinuxMintXFCE-ProfileManager/issues) for support, bug reports and feature requests.

## License

[MIT](LICENSE) — Krzysztof Wojciechowski.
