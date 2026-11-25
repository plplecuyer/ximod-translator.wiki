# Getting Started

## Download and install

Each release on the [Releases](../releases) page ships:

| System | File | Install |
|---|---|---|
| Windows x64 | `XIMOD-Translator-<version>-setup.exe` | Installer (Program Files or per user, shortcuts, optional `.ximdb` association). Uninstalling never touches `%APPDATA%\XIMOD Translator`. |
| Windows x64 | `XIMOD-Translator-<version>-windows-x86_64.zip` | Portable: unzip anywhere and run `ximod-translator.exe`. |
| Linux x64 | `XIMOD-Translator-<version>-linux-x86_64.tar.gz` | Extract and run `ximod-translator`; a `.desktop` file is included. |
| macOS (Apple Silicon and Intel) | `XIMOD-Translator-<version>-macos-universal.dmg`, `…-macos-universal.app.zip` | One universal bundle for both architectures, as a disk image (with the README, licence and command-line examples) or as the bare bundle zipped: drag *XIMOD Translator.app* to Applications. The bundle is not signed: on first launch, right-click the application ▸ Open, then confirm. |

Every package contains the interface `ximod-translator` and the command line `ximod-cli` (a link under Linux and macOS, a small console launcher under Windows), the assets (languages, the fonts the data cite, data, spelling dictionaries; the game book fonts are not shipped, put your own in `assets/fonts/books`), the manuals in `Manuals/` and the command-line examples in `docs/cli/`. **No vanilla game base is shipped**: you build them from your own game files (below).

## Portable or per user

If a `Config.ini` sits next to the executable, the application is **portable** and writes everything there. Otherwise it uses a per-user folder: `%APPDATA%\XIMOD Translator` on Windows, `~/.config/ximod-translator` on Linux, `~/Library/Application Support/XIMOD Translator` on macOS. See [Configuration](Configuration).

## First launch

The first start asks for the interface language (33 available) and offers to detect the installed games (Steam, GOG Galaxy, Epic, Xbox, Heroic, Lutris; by registry, library files or well-known folders). Each detected game gets its path in *Dictionaries ▸ Detect installed games…*; *Add a game…* adds one by hand. This path is what lets the application find the game's STRINGS files and build its vanilla base.

## Build the game base once

*Dictionaries ▸ Build a dictionary from a game…* reads the game's master files and STRINGS in the source and target languages and writes a **game base** (`assets/bases/jeux/<Game>/<Game>_<SRC>-<DST>.ximdb`). A Skyrim SE base takes a few seconds; a base of a million lines (Starfield, Fallout 76) is indexed in about ten seconds in a release build. The base is then applied automatically to every mod of that game. A mod that reuses vanilla text (item names, places, factions) comes out largely pre-translated.

## The basic path

1. Pick the **Target** language in the toolbar (by country). The **Game** and the **Source** are read from the file when it opens.
2. Open the mod's plugin (*File ▸ Open…*, recent files, or drag and drop). The lines known to the game base, to the mod's own dictionary and to your personal dictionary are pre-filled.
3. Click in the **Translation** column and type, line by line. A line you type becomes **Validated**; `Ctrl+Z` undoes; `Ctrl+↓` validates and moves to the next line. Filter on *To translate* to see what remains; review the pre-filled lines (*By similarity*, *Pending*) and validate them with `F5`.
4. Check the spelling of the translation — and of the source if you wish (*Options ▸ Spell checker…*, column *Source*) — and run the quality checks (`F12`: tags, numbers read in each language's own writing, lengths, line breaks, encoding).
5. Choose the **Output** mode the game accepts — see [Export and Packaging](Export-and-Packaging) — then *File ▸ Export translation…*. Only Validated lines are exported by default; the dialog lets you include other statuses.
6. Optionally *Tools ▸ Package a translation…* to produce a ZIP with a FOMOD installer and the manifest for Mod Organizer 2 or Vortex.

The mod's working dictionary (`<mod>_<SRC>-<DST>.ximdb`, format 4) is saved automatically next to the mod bases: reopening the plugin — or a newer version of it — restores your work, with its statuses, provenance and history.

## Where to go next

- [Key Concepts](Key-Concepts) for the vocabulary used everywhere else.
- The full manual in `Manuals/` (French and English), or **F1** in the application.
