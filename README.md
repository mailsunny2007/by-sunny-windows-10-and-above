# Smooth and RustyFiles — Windows x64 builds

Independent, locally built Windows x64 downloads prepared on 2026-12-29. These are not official releases of either upstream project.

## Downloads

Get the ZIP files from the Releases page. Keep each app's files together after extracting.

- **Smooth-Windows10-x64.zip** — Smooth 0.6.0 Windows 10 build, including its required Microsoft Visual C++ runtime DLL. Start with `Start Smooth.cmd`; update checks are disabled in this portable launcher. Use `Start Smooth.cmd --try` for a non-takeover test.
- **RustyFiles-1.3.5-Windows-x64.zip** — RustyFiles 1.3.5 with its companion executables and DLL. Start with `Start RustyFiles.cmd`; it does not enable Explorer replacement or experimental shell mode.

Both builds target Windows x64. Windows 10 support for RustyFiles is less tested upstream. Smooth normal mode can take over the taskbar; use `--try` before normal mode on a new PC. Neither package is an installer.

## Source and licenses

- Smooth is GPL-3.0. `Smooth-Windows10-source.zip` contains the corresponding modified source, Windows 10 patch, and build notes.
- RustyFiles is MIT-licensed. `RustyFiles-1.3.5-source.zip` contains the unmodified 1.3.5 source snapshot and license.

Checksums are listed in each app ZIP and on the release page. Defender was enabled during local testing and reported no detections for the prepared desktop bundles.
