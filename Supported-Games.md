# Supported Games

The games are described in `assets/data/games/<Game>.json` and their translatable fields in `assets/data/fields/<Game>.json` (*Tools ▸ Data ▸ Translatable fields by game…*); a copy of either file in the user data folder takes precedence over the shipped one. The game of a plugin is read from its header (`TES4`/`TES3` record, version, masters); it can be forced with the toolbar's **Game** list, and `ximod-cli --game <id>` does the same from a script.

| Game | Id | Container | Texts | Outputs offered |
|---|---|---|---|---|
| The Elder Scrolls III: Morrowind | `Morrowind` | TES3 | In the plugin | Full plugin |
| The Elder Scrolls IV: Oblivion | `Oblivion` | TES4 | In the plugin | Override patch, Full plugin |
| The Elder Scrolls IV: Oblivion Remastered | `OblivionRD` | TES4 | In the plugin (`LOC_*` keys locked) | Override patch, Full plugin |
| The Elder Scrolls V: Skyrim (Legendary) | `Skyrim` | TES4 | Plugin or STRINGS (`<plugin>_French.strings`) | STRINGS, Hybrid, Override patch, Full plugin |
| The Elder Scrolls V: Skyrim Special Edition / Anniversary Edition | `SkyrimSE` | TES4 | Plugin or STRINGS | STRINGS, Hybrid, Override patch, Full plugin, DSD (SKSE) |
| Fallout 3 | `Fallout3` | TES4 | In the plugin | Override patch, Full plugin |
| Fallout: New Vegas | `FalloutNV` | TES4 | In the plugin | Override patch, Full plugin |
| Fallout 4 | `Fallout4` | TES4 | Plugin or STRINGS | STRINGS, Hybrid, Override patch, Full plugin |
| Fallout 76 | `Fallout76` | TES4 | STRINGS inside the game's BA2 archives | STRINGS, Hybrid, Override patch, Full plugin |
| Starfield | `Starfield` | TES4 | Plugin or STRINGS (`<plugin>_fr.strings`, ISO 639-1 codes) | STRINGS, Hybrid, Override patch, Full plugin |

## Where the application looks

- **Game path**: detected at first launch (Steam, GOG Galaxy, Epic, Xbox, Heroic, Lutris, registry, well-known folders) or set by hand in *Dictionaries ▸ Add a game…*. A locked path is never changed by detection.
- **STRINGS**: in `Data/Strings/` of the game, or inside its BSA / BA2 archives — the application reads the archives directly (`bsa-explorer` crate) and extracts nothing to disk unless asked. For Fallout 76, everything is in archives: the game is in the registry today, and the reading of its STRINGS and vanilla bases straight from the game's BA2 is planned for stage 3 (lot 5).
- **Encodings**: Morrowind, Oblivion, Skyrim (Legendary), Fallout 3 and New Vegas use a code page per language (`assets/data/codepages.json`: Windows-1252 for Western languages, 1250 for Central Europe, 1251 for Cyrillic, Shift_JIS, GBK…); Skyrim SE, Fallout 4, Fallout 76 and Starfield use UTF-8. Export refuses a line that the target code page cannot encode and lists those lines; the encoding of a file can also be forced when it opens.
- **Localized plugins**: a plugin flagged *localized* (Skyrim SE, Fallout 4, Starfield) keeps its texts in STRINGS; the application opens the plugin with its STRINGS, and can localize a plain plugin or de-localize a localized one at export (see [Export and Packaging](Export-and-Packaging)).

## Scripts and special fields

- **VMAD** (Papyrus script properties) are shown and locked by default; they are editable per line, and the quality checks warn when a script string is changed.
- **Books and notes** (`BOOK:DESC`) have a preview with the game's markup; **dialogues** have their own window (`F10`) that follows the grid and shows the conversation around a line, with the voice file name when available.
- **Message boxes**, **terminals**, **quest stages**, **perks**, **MCM menus** are covered by the field tables; a field missing from a table can be added in the editor without rebuilding the application.

## Game bases

A vanilla base is built from the game's own files (*Dictionaries ▸ Build a dictionary from a game…*), per pair of languages, and stored in `assets/bases/jeux/<Game>/`. Bases are never shipped and never pushed to the repository: they contain the game's text. The repository keeps the folders with a README, and the application writes into them.
