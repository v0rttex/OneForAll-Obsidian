# OneForAll

A calm theme and a companion plugin for [Obsidian](https://obsidian.md), for study notes, code notes,
journals (including right-to-left languages) and Canvas diagrams.

* Titled code blocks, line numbers and insert tools
* Light and dark design with coloured headings
* Canvas card shapes (rounded, diamond, ellipse) and dashed, dotted or thick arrows
* Quiet, powerline or hidden status bar; zen mode; settings that behave well with vault sync
* **No network access and no tracking** — see [SECURITY.md](SECURITY.md)

## Install

Back up your vault first. Download `OneForAll-<version>.zip` from the **Releases** page and unzip it.

**Linux and macOS**, in the unzipped folder:

    bash install.sh "/path/to/your/vault"

**Windows** (PowerShell), in the unzipped folder:

    powershell -ExecutionPolicy Bypass -File .\install.ps1 -Vault "C:\path\to\your\vault"

**By hand:** copy `plugins/oneforall` and `themes/OneForAll` into the vault's hidden `.obsidian`
folder (create `plugins` and `themes` if needed).

Then reopen Obsidian and:

1. **Settings → Community plugins:** allow community plugins and turn on **OneForAll**.
2. **Settings → Appearance → Themes:** choose **OneForAll**.

On a phone, let your vault sync carry the files over, then do the two steps above.

To update, install the newer version over the old one; your settings are kept.
To remove it, turn it off and delete the two folders.

## Requirements and testing

Obsidian 1.4 or newer. Tested on Linux with Obsidian 1.15.1. Windows, macOS, iOS and Android have not
yet been tested on real devices. Canvas shapes rely on parts of Obsidian without an official API and
may need an update after a new Obsidian release.

## License

Free to use; not to be redistributed or modified for distribution. See [LICENSE.md](LICENSE.md).
