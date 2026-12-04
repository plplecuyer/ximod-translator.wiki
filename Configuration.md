# Configuration

## Portable or per user

The application writes its configuration, your personal dictionaries, backups, modified data files and logs to a **configuration folder**:

| Mode | Folder |
|---|---|
| **Portable** | The executable's folder, as soon as a `Config.ini` is in it (the mode of an unzipped archive). |
| **Per user** | Windows `%APPDATA%\XIMOD Translator`, Linux `~/.config/ximod-translator`, macOS `~/Library/Application Support/XIMOD Translator` (the mode of an installation in Program Files or Applications). |

Inside: `Config.ini`, `data/` (your copies of the data files, which take precedence over the shipped ones), `autosave/`, `dict/` (personal dictionaries), `cache/` (online answers, plugin name tables), `logs/` (`ximod.log`, rewritten at each start; `ximod_startup.log` only when something went wrong at startup). *Settings ▸ Advanced* switches between the two modes; the configuration is copied and the change applies at the next start. A read-only folder does not stop the application: it starts with a read-only configuration and says so.

## Config.ini

A plain INI file, written atomically, readable and editable by hand (the application rereads it at start). Main sections:

| Section | Holds |
|---|---|
| `[General]` | Interface locale and country, theme, font size, number of recent files, toasts, translator name |
| `[Translation]` | Source and target languages, output mode, default game, personal dictionary by default |
| `[Window]` | Size and position of the main window and of every independent window |
| `[Bases]`, `[Dictionaries]`, `[Games]` | Folders of the game and mod bases, the stack per language pair, detected game paths (locked or not), detection at startup (`AutoDetectGames`) |
| `[Editing]`, `[Columns]`, `[Statuses]` | Undo depth, propagation, column filters, optional columns (`ShowPerso`, `ShowVariants`, `ShowTags`…), status colours |
| `[Export]`, `[Output]`, `[Backup]`, `[History]` | Export options, copies of overwritten outputs, autosave, mod dictionary autosave, history |
| `[Online]` | Service, endpoints, limits (characters, lines, requests per minute), protections, proxy, timeout, the page `Ctrl+G` opens without a service (`BrowserSite`) — **never a key** |
| `[Confirmations]` | The answers remembered for good (*Remember my choice*) |
| `[Game.<id>]` | The settings a game keeps of its own (source and target languages, output, open and export folders, source STRINGS, keep the original); absent = the common values (*Settings ▸ Settings for*) |
| `[Shortcuts]` | The shortcuts you changed (`transform_upper=Ctrl+Alt+U`, `none` for a removed one); absent = the originals |
| `[Spell]` | The dictionary chosen per language (`Dict_eng=en_GB`), for the source and the translation |
| `[Update]` | The daily check for a newer version on GitHub (`CheckUpdates`), the date of the last check, the Nexus page shown as a second link |
| `[Quality]`, `[Fuzzy]`, `[Rules]`, `[Replace]`, `[Scan]`, `[Import]`, `[Scripts]`, `[Dialogues]`, `[Personal]`, `[Tools]` | The other features' settings |
| `[RecentFiles]` | The recent files |

The manual's chapter 17 lists every key. The command line reads the same file (or `--config <folder>`) and never writes it.

## Per-document settings

Target language, output mode and the dictionary stack can be fixed **per document**: they are remembered in the mod dictionary and restored when the plugin is reopened, without changing the global settings.

## Data files

Shipped read-only in `assets/data/`, each with a user copy in `data/` of the configuration folder that takes precedence: games (`games/`), translatable fields (`fields/`), text formats (`text_formats.json`), code pages, glossaries, patterns and derivations (`assist/`), replacement matrices (`matrices/`), exclusion rules (`rules/`), online profiles (`online/profiles/`), search presets, the country and language reference tables shared with XIMOD Architect. Each has an editor under *Tools ▸ Data*, and the interface languages themselves can be completed from *Tools ▸ Translate the interface…*.

## Secrets

API keys live in the system keyring (Windows Credential Manager, macOS Keychain, Secret Service on Linux); when no keyring is available they go to `secrets.json` in the configuration folder, restricted to the user. They are never written to `Config.ini`, to a profile, to a log, to a dictionary or to an export, and the command line only reads them from environment variables.

## Interface languages

33 languages in `assets/locales/<iso639-3>/main.ftl` (Fluent); the English file is the fallback. A missing or incomplete file degrades to English, never to a blank label. Arabic is offered since 0.6.0: the labels are shown in reading order (the layout is not mirrored); documents are shown right to left since 0.5.0.
