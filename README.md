# LinuxMintXFCE ProfileManager

**Author:** Krzysztof Wojciechowski

A lightweight graphical profile manager for Linux Mint XFCE. Initial test platform: Linux Mint 22.3 XFCE.

## Status
In development. No stable release has been published. Current development code is on the [`develop`](https://github.com/ykrisw/LinuxMintXFCE-ProfileManager/tree/develop) branch, with package version `0.1.0~preview20`. The release remains pending further validation. Do not use development builds as production releases.

## Requirements
- Named profiles with separate save and activation actions.
- Native application menu entry; optional tray icon and interface autostart, disabled by default.
- System theme by default, light and dark overrides; Polish and English UI.
- Power profiles ordered performance, balanced, power-saver; only supported options selectable.
- Display only installed, verified optional services, with green active and red inactive indicators and binary switches. Untouched switches in new profiles leave services unchanged.
- Detect installation and removal of supported services; refresh before activation. Never expose arbitrary or critical services.
- Validate dependencies and operations, verify results, attempt rollback and report failures.
- Persist active profile independently of the GUI.
- Use existing system mechanisms; no kernel modifications or replacement power manager.
- Target DEB package and clean uninstall.

Implementation and allowlist require validation on Linux Mint before release.

## Support
Use [GitHub Issues](https://github.com/ykrisw/LinuxMintXFCE-ProfileManager/issues) for feedback, bug reports and feature requests.

## License
[MIT](LICENSE).
