# OneForAll

**One calm place for study notes, code, your journal and your ideas, in [Obsidian](https://obsidian.md).**
A theme and a companion plugin. It uses what Obsidian already does well, makes it look good, and adds
only what was missing.

Free to use. Works offline: no network access, no tracking.

![The home screen: greeting, calendar, recent notes and open tasks](media/home.png)

## Start where you left off

Every new tab is a home screen: **Today**, **New note**, a calendar of your daily notes, the notes you
were last in and your unfinished tasks.

![The home screen in light mode](media/home-light.png)

## Notes that are easy to read

Coloured headings, calm code blocks, callouts for definitions and exam tips, and ten task statuses.
Copying a `$ command` block gives you the commands only.

![A study note with a code block, callouts and tasks](media/notes.png)

## Arabic and English together

Each line, task and callout starts from the side of its first letter. Nothing to switch.

![A note mixing Arabic and English](media/arabic.png)

## Diagrams on Canvas

Flowchart shapes and sticky notes from a bar or a library, right-angle arrows that go round cards,
quick connect, and cards that grow to fit their text.

![A flowchart on a Canvas board](media/canvas.png)

## Folders your way

**New note** asks for a name and suggests the folders you already have. Pasted screenshots are named
after the note, and pictures follow a note that moves.

![The New note pane](media/new-note.png)

## Install

Back up your vault first. Download `OneForAll-<version>.zip` from the
[latest release](https://github.com/v0rttex/OneForAll-Obsidian/releases/latest) and unzip it.

**Linux and macOS**, in the unzipped folder:

    bash install.sh "/path/to/your/vault"

**Windows** (PowerShell), in the unzipped folder:

    powershell -ExecutionPolicy Bypass -File .\install.ps1 -Vault "C:\path\to\your\vault"

**By hand:** copy `plugins/oneforall` and `themes/OneForAll` into the vault's hidden `.obsidian`
folder (create `plugins` and `themes` if needed).

Then reopen Obsidian and:

1. **Settings → Community plugins:** allow community plugins and turn on **OneForAll**.
2. **Settings → Appearance → Themes:** choose **OneForAll**.
3. For the calendar, keep the core plugin **Daily notes** switched on.

The **Guide** in the OneForAll menu explains everything else.

To update, install the newer version over the old one; your settings are kept.
To remove it, turn it off and delete the two folders.

## Requirements and testing

Obsidian 1.15 or newer. Tested on Linux with Obsidian 1.15.1. Windows, macOS, iOS and Android have
not yet been tested on real devices. The home screen and Canvas tools rely on parts of Obsidian
without an official API and may need an update after a new Obsidian release.

Found a problem? [Open an issue](https://github.com/v0rttex/OneForAll-Obsidian/issues). Please leave
private note contents out of it.

## License

Free to use; not to be redistributed or modified for distribution. See [LICENSE.md](LICENSE.md).

OneForAll is an independent project, not affiliated with or endorsed by Obsidian.
