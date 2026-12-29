# Smooth for Windows 10 and 11

An independent Windows x64 build curated by Sunny, based on the Smooth project by Smooth contributors. This is not an official Smooth release. The app keeps its original project identity and GPL-3.0 license notice; this build adds Windows 10/11-specific naming and compatibility work.

## Downloads

Use the [latest release](https://github.com/mailsunny2007/by-sunny-windows-10-and-above/releases/latest):

- **Smooth for Windows 10 and 11** — download `Smooth-for-Windows-10-and-11-x64.zip` and start with `Start Smooth.cmd`. It includes the needed Microsoft runtime. The portable launcher disables update checks initially; if enabled in Settings → About, this build checks this By Sunny repository, not the original Smooth repository.
- **RustyFiles 1.3.5** — optional separate download, locally compiled from the unmodified upstream source. It does not enable Explorer replacement or experimental shell mode.

RustyFiles preview (opened on a clean demo folder with sample files):

![RustyFiles demo folder](screenshots/rustyfiles-main-window.png)

Both builds target Windows x64. Smooth normal mode can take over the taskbar; use `Start Smooth.cmd --try` to test without takeover. RustyFiles supports Windows 10, though upstream says it is less tested there. These are not installers.

## Feature previews

These are clean rendered previews from the build work, not screenshots of the live desktop. The About preview shows the new display name and disabled update-check setting.

![About and version](screenshots/about.png)

![Smooth bar](screenshots/bar-preview.png)

![Start menu](screenshots/start-preview.png)

![Quick settings](screenshots/quick-settings-preview.png)

![Appearance and transparency](screenshots/appearance-preview.png)

![App menu](screenshots/app-menu-preview.png)

## Source and licenses

- Smooth is GPL-3.0. The release includes the corresponding modified source archive, Windows 10 patch, and build notes. Product credits remain with Smooth contributors.
- RustyFiles is MIT-licensed. The release includes the unmodified RustyFiles 1.3.5 source snapshot and license.

SHA-256 checksums are attached to the release. Defender was enabled during local testing, and the tested bundles had no detections.

