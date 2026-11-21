# Simple Media Server Basic

Download the Mac DMG or standalone Windows x64 EXE from Releases.

Basic uses a simple video list and one physical output up to UHD 4K.
Mac requires Apple Silicon and macOS 13 or later. Windows requires Windows 10 x64 or later.

Both apps automatically check this repository for updates once per day when opened. Use Updates to check manually. Downloads are SHA256 verified. Installing requires confirmation and stops playback. Mac opens the verified DMG for replacement in Applications; Windows replaces its EXE and restarts, retaining a .previous backup.

These are initial local builds. Windows execution, physical 4K output, and update installation on a second version have not been validated on target hardware. The Mac build is ad-hoc signed, not notarized.

For future releases, increment the build number and upload both installers plus mac-stable.json and windows-stable.json to the latest stable release. Manifests include version, build, platform, architecture, minimumOS, downloadURL, sha256, and notes. Never point Basic manifests at the full app releases repository.
