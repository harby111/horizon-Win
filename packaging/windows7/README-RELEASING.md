# Windows 7 release process

This folder and `.github/workflows/windows7-release.yml` produce the per-user Windows 7 x64 installer and the public release archive.

## Release files

A tagged release publishes two assets:

- `horizon-windows7-x64-release.zip`: the complete end-user package.
- `SHA256SUMS-RELEASE.txt`: the SHA-256 checksum for the ZIP archive.

After extracting the ZIP, users will find:

- `Horizon-Setup.exe`: the end-user installer.
- `README-FIRST-RUN.txt`: first-run requirements and troubleshooting.
- `SHA256SUMS.txt`: SHA-256 checksums for the package files.
- The standalone client, preparer, Windows 7 `combase.dll` shim, pinned `research-lock.json`, official Minecraft 26.4.1 version manifest and `horizon-facts-26.4.1.zip` used by the installer.

The installer does not contain Mojang's client/server JARs, textures, sounds or other game assets. A player must already have Minecraft Java Edition 26.4.1 installed and started once in a compatible launcher. On first run, setup locates the launcher's `versions\` and `assets\` directories, assembles Horizon's resources from the player's own files, verifies the result, and creates Desktop and Start Menu shortcuts.

## Test a build without publishing

1. Open Actions → Windows-7-Build.
2. Select Run workflow and choose the branch to build.
3. The workflow builds the Windows 7 x64 package and uploads an Actions artifact named `horizon-windows7-x64-build`, containing the release ZIP and its SHA-256 checksum. It does not create or modify a GitHub Release.

The build has separate jobs for pinned facts preparation and the Windows 7 x64 client build. The facts archive is transferred between jobs as a short-lived artifact; its SHA-256 is checked again before the installer is built. The final package ZIP is also created and checksummed during the build.

## Publish a version without local Git commands

After merging the tested changes into `main`, the maintainer can publish from GitHub's web interface:

1. Open the repository's **Releases** page and choose **Draft a new release**.
2. In **Choose a tag**, enter a new version such as `win7-v0.1.0`, then choose **Create new tag**.
3. Set **Target** to `main` and enter a release title.
4. Publish the release. Do not upload package files manually.

The workflow listens for the published-release event, builds the facts and Windows 7 x64 binaries from that tag, creates `Horizon-Setup.exe` and `horizon-windows7-x64-release.zip`, then attaches the ZIP and `SHA256SUMS-RELEASE.txt` to the release you published. The release page may appear before the build finishes; the two download assets are added when the workflow completes.

To retry or rebuild an existing release without local Git commands:
1. Open Actions → Windows 7 release → Run workflow.
2. Select `main` as the branch.
3. Enter the existing tag in the `release_tag` field, for example `win7-v0.1.0`.
4. Run the workflow. It checks out that tag, rebuilds its package, and uploads or replaces the two release assets on the existing GitHub Release.

A manual run without `release_tag` is only a build test and creates an Actions artifact. Do not reuse a published tag for a new version; increment the version for each new release.

## Build contents and licensing

The facts archive contains computed Horizon preparation tables only. It must not be used to redistribute Minecraft code, JARs, textures, sounds or assets. The upstream project documents that public distribution of prepared facts is a maintainer decision; the repository maintainer has chosen to include the prepared facts in this community package, and should review that upstream policy before each public release.

The Windows binaries are an unofficial community build, not affiliated with Mojang or Microsoft. The installer is currently unsigned, so Windows may display an unknown-publisher warning. Download it only from this repository's Releases.

## Important implementation details

- Target: `x86_64-win7-windows-msvc`.
- The build uses YY-Thunks and the local `combase.dll` compatibility shim.
- The workflow checks both executables for a list of known Windows APIs unavailable on Windows 7.
- Resource generation uses Java 25 only on the GitHub Actions runner. End users do not need Java 25 because the prepared facts are included.
- First-run setup uses Windows PowerShell 2-compatible APIs and the Windows Forms folder picker when it cannot find a standard Minecraft folder.
- Saves and settings are kept separately at `%APPDATA%\Horizon\game`; uninstalling Horizon does not remove that folder.
