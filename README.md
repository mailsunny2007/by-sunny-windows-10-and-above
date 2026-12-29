# By Sunny — Windows 10 and above

Independent Windows x64 build downloads curated by Sunny. This is a distribution page for two separate upstream applications, not a fork that replaces their names or claims to be their official release.

## Downloads

Open the Releases page and download the ZIP for the app you want. Keep all files in each ZIP together after extraction.

- **Smooth 0.6.0 — Windows 10 build** (`Smooth-Windows10-x64.zip`): includes the locally built Smooth app and required Microsoft runtime. Start with `Start Smooth.cmd`. This portable launcher has update checks disabled. Use `Start Smooth.cmd --try` to test without normal taskbar takeover.
- **RustyFiles 1.3.5** (`RustyFiles-1.3.5-Windows-x64.zip`): locally compiled from the unmodified RustyFiles 1.3.5 source, with required companion files. Start with `Start RustyFiles.cmd`; Explorer replacement and experimental shell mode are not enabled.

Both bundles target Windows x64. Smooth normal mode can take over the taskbar; use `--try` first on another PC. RustyFiles supports Windows 10, though upstream notes it is less tested there. These are not installers.

## Upstream credits and source

These are independent builds, not official releases of either project. The applications retain their upstream product names and license notices.

- Smooth is GPL-3.0. `Smooth-Windows10-source.zip` contains the corresponding modified source, Windows 10 patch, and build notes.
- RustyFiles is MIT-licensed. `RustyFiles-1.3.5-source.zip` contains the unmodified 1.3.5 source snapshot and license.

Release checksums are in `SHA256SUMS.txt`. Defender was enabled during local testing; the tested bundles had no detections.
