> [!WARNING]
> This is an unofficial community fork. It is not affiliated with the original Horizon developers, Mojang or Microsoft.
>
> The goal of this fork is to return local account play with **YOUR** Minecraft assets without Microsoft profile authentication.
>
> The Windows 7 x64 package is a community build maintained in this repository, not an official Horizon release. Download it from this repository's [Releases](https://github.com/harby111/horizon-Win7/releases/latest).
>
> Lower part of this README is based on the original Horizon project.

## Windows 7 x64 community build

[**Download the latest Windows 7 x64 package**](https://github.com/harby111/horizon-Win7/releases/latest)  
The release asset is `horizon-windows7-x64-release.zip`.

This is an unofficial community build intended for **64-bit Windows 7**. It is separate from the official Horizon downloads linked later in this README.

### Requirements

- 64-bit Windows 7.
- Your own copy of Minecraft: Java Edition **26.4.1**.
- Minecraft 26.4.1 must have been started at least once in a compatible launcher, and the launcher must have finished downloading its game files, libraries and assets.
- You do not need to install Java 25 separately. Java 25 is used by the build pipeline; the prepared data needed by the installer is included in the release package.

The installer does not include Mojang's Minecraft client/server JARs, textures, sounds or other game assets. It uses the files from your own Minecraft installation.

### Installation

1. Open this repository's [latest Releases page](https://github.com/harby111/horizon-Win7/releases/latest).
2. Download `horizon-windows7-x64-release.zip`.
3. Extract the ZIP file to a folder of your choice.
4. Run `Horizon-Setup.exe`. Administrator rights are not required.
5. The setup checks common locations for your Minecraft game folder, including:
   - `%APPDATA%\.tlauncher\legacy\Minecraft\game`
   - `%APPDATA%\.minecraft`
6. If the game folder is not detected, a folder-selection window appears. Select the **Minecraft game folder itself**. It must contain:
   - `versions\26.4.1\26.4.1.jar`
   - `assets\indexes\<asset-index-id>.json`
   - The `assets` directory with the downloaded asset objects.
7. Let setup assemble the Horizon resources, prepare sounds and run its resource checks.
8. When setup finishes, launch Horizon from the Desktop or Start Menu shortcut.

The installer is currently unsigned, so Windows may show an unknown-publisher warning.

### Saves, settings and uninstalling

Your Horizon saves and settings are stored separately in `%APPDATA%\Horizon\game`. Uninstalling Horizon removes the installed program and prepared resources but intentionally keeps this user data.

For repair, run `Horizon-Setup.exe` again and select the same installation folder.

---

<br><br><br><br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/readme/title-dark.png">
    <img src="docs/media/readme/title-light.png" alt="Horizon" width="320">
  </picture>
</p>

<p align="center">
  <b>Minecraft 26.4.1, rewritten from scratch in Rust.</b><br>
  Play on existing worlds and servers.
</p>

<p align="center">
  <a href="https://playhorizon.dev/download"><img src="docs/media/readme/download-button.png" alt="Download the Horizon launcher for Windows, macOS and Linux" width="400"></a><br>
  <sub>You need your own copy of Minecraft: Java Edition. The download button links to the official upstream Horizon site. This fork's separate Windows 7 x64 community package is available from this repository's <a href="https://github.com/harby111/horizon-Win7/releases/latest">Releases</a>. See the <a href="docs/security.md#official-download-sources">upstream official download sources</a> for the official project.</sub>
</p>

<p align="center">
  <a href="https://playhorizon.dev/docs/install"><b>Install guide</b></a> ·
  <a href="https://playhorizon.dev/docs/"><b>Docs</b></a> ·
  <a href="https://playhorizon.dev/mods"><b>Mods</b></a> ·
  <a href="#official-smp"><b>SMP</b></a> ·
  <a href="https://discord.gg/playhorizon"><b>Discord</b></a>
</p>

<p align="center">
  <b>Official SMP:</b> <code>play.playhorizon.dev</code><br>
  <sub>Running on Horizon's Rust server. Join with Horizon or any Minecraft: Java Edition 26.3 client.</sub>
</p>

<p align="center">
  <img src="docs/media/readme/hero-lookout.webp" alt="A player's view from a wooden lookout over a village: a friend in diamond armour sneaks at the edge while a creeper flashes white behind her, another friend rides a horse between the houses below, and forest, snowy peaks and the sea run to the horizon" width="100%">
</p>

<p align="center">
  <img src="docs/media/readme/signs.webp" alt="Three wooden signs: 3.5x faster start than modded Java, 38 percent more FPS than Java with Sodium, and a mod API to port your mods to Rust" width="100%">
</p>

<p align="center">
  <sub>*Against Java Edition with Sodium, Lithium, FerriteCore and ImmediatelyFast on a Ryzen 7 9800X3D with an RTX 5080. More computers on the <a href="https://playhorizon.dev/benchmarks">benchmarks page</a>.</sub>
</p>

<h2 align="center">Official SMP</h2>

<p align="center">
  Our community survival server at <code>play.playhorizon.dev</code> runs on Horizon's own Rust server.<br>
  Everyone is welcome with Horizon or any Minecraft: Java Edition 26.3 client, no mods required. Say hi on <a href="https://discord.gg/playhorizon">Discord</a>.
</p>

<h2 align="center">What you get</h2>

- **Vanilla Minecraft:** survival, creative and hardcore in every dimension, with the same terrain, mobs, villagers and redstone. Your saves open as they are.
- **Multiplayer:** play on vanilla and Horizon servers or over LAN, or share your world with friends by invite code. You can [host a server](https://playhorizon.dev/docs/hosting) too.
- **Mods:** Horizon's own mod system, with mods like zoom and a minimap, and shader packs. Browse the [catalogue](https://playhorizon.dev/mods) or [make a mod](https://playhorizon.dev/docs/make-a-mod).
- **Beyond vanilla:** terrain up to 1,024 chunks away, HDR, controller support, graphics presets and dynamic lights.
- **Dedicated server:** Server software for high performance, low memory usage, and near instant startup. See [the server benchmark](docs/performance/server-benchmarks.md).

<h2 align="center">What you need</h2>

- **Your own copy of Minecraft: Java Edition.** Horizon ships no Minecraft files. It builds them from the game you bought, so install version 26.4.1 and start it once.
- **Windows, macOS or Linux:** Windows on x64 or ARM64, macOS 12 or later, Linux on x86-64.

<h2 align="center">Made by the Horizon Team</h2>

<table align="center">
  <tr>
    <td align="center" width="140"><a href="https://github.com/kacpherek"><img src="https://github.com/kacpherek.png?size=160" width="80" alt="Kacper"><br><b>Kacper</b></a></td>
    <td align="center" width="140"><a href="https://github.com/Online5277"><img src="https://github.com/Online5277.png?size=160" width="80" alt="Cosmic"><br><b>Cosmic</b></a></td>
    <td align="center" width="140"><a href="https://github.com/levzzz5154"><img src="https://github.com/levzzz5154.png?size=160" width="80" alt="levzzz"><br><b>levzzz</b></a></td>
    <td align="center" width="140"><a href="https://github.com/rdbtCVS"><img src="https://github.com/rdbtCVS.png?size=160" width="80" alt="rdbt"><br><b>rdbt</b></a></td>
    <td align="center" width="140"><a href="https://github.com/dezer-x"><img src="https://github.com/dezer-x.png?size=160" width="80" alt="Anthony S"><br><b>Anthony S</b></a></td>
    <td align="center" width="140"><a href="https://github.com/NikitaMGrimm"><img src="https://github.com/NikitaMGrimm.png?size=160" width="80" alt="Nikita"><br><b>Nikita</b></a></td>
    <td align="center" width="140"><a href="https://github.com/ludovic111"><img src="https://github.com/ludovic111.png?size=160" width="80" alt="Ludovic Marie"><br><b>Ludovic Marie</b></a><br><sub>Founder</sub></td>
  </tr>
</table>

<p align="center">
  <sub>and everyone who has contributed</sub><br><br>
  <a href="https://github.com/horizon-rust/horizon/graphs/contributors">Everyone who has contributed to Horizon</a>
</p>

<p align="center">
  <sub>Sponsored by</sub><br><br>
  <a href="https://blacksmith.sh"><img src="docs/media/readme/blacksmith.png" alt="CI powered by Blacksmith" width="280" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://coderabbit.link/horizon">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/media/readme/coderabbit-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="docs/media/readme/coderabbit-light.png">
      <img src="docs/media/readme/coderabbit-light.png" alt="Code reviews by CodeRabbit" width="260" align="middle">
    </picture>
  </a>
</p>

<p align="center">
  <a href="docs/native-client.md#run-from-a-checkout"><b>Build guide</b></a> ·
  <a href="docs/README.md"><b>Developer docs</b></a> ·
  <a href="CONTRIBUTING.md"><b>Contributing</b></a> ·
  <a href="GOVERNANCE.md"><b>Governance</b></a> ·
  <a href="https://opencollective.com/horizonrust"><b>Sponsor</b></a>
</p>

<sub>Horizon is released under the [GNU LGPL, version 3 or later](LICENSE), for the project's original work. Code merged before the move from MIT stays available under the [MIT licence](LICENSES/MIT.txt). Dependencies keep their own licences, see the [notices](THIRD_PARTY_NOTICES.md). Founded by [Ludovic Marie](https://lu4ovic.com) and built by the Horizon Team and [its contributors](https://github.com/horizon-rust/horizon/graphs/contributors) (GitLab period: [credits](docs/gitlab-period-credits.md)). You can support it on [Open Collective](https://opencollective.com/horizonrust) (fiscally hosted by [Open Source Collective](https://opencollective.com/opensource)), where every income and expense is public.</sub>

<sub>NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. Minecraft is a trademark of Mojang Synergies AB; its code and assets belong to Mojang and Microsoft under the [Minecraft EULA](https://www.minecraft.net/en-us/eula).</sub>
