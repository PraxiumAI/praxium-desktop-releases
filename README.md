# Praxium desktop releases

Official signed Windows installers and Squirrel.Windows update packages for Praxium.

This is the public distribution repository for Praxium desktop. The channel is prepared; no production release has been published yet, so the download links become available after the first stable release.

Once the first stable release is published, download **Praxium-Setup.exe** from [the latest release](https://github.com/PraxiumAI/praxium-desktop-releases/releases/latest).

The release assets are:

- `Praxium-Setup.exe`: signed Windows x64 installer.
- `praxium_desktop-VERSION-full.nupkg`: complete application update package, including Electron.
- `RELEASES`: the Squirrel.Windows update feed for that version.
- `praxium-win32-x64.json`: version, release notes, download size and required disk space.

Praxium checks for updates without a GitHub account or an embedded credential from this public repository. Downloads require an explicit user action; applying an update offers an explicit restart.

Application source code, build credentials, patient data and private build logs do not belong in this repository. Releases are prepared as drafts, reviewed, and published explicitly. Never replace assets of an already published version; issue a new version instead.

Published releases use GitHub immutable releases: assets and version tags are locked after publication. Prepare and review drafts first; corrections require a new version.
