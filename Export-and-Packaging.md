# Export and Packaging

## Save or export?

- **Save as…** (`Ctrl+S`) writes a *dictionary*: `.ximdb` (XIMOD), `.sst` / `.xml` (xTranslator), `.eet` / `.eet.xml` (ESP-ESM Translator), `.dsd`, JSON pivot or CSV — the translation memory, to keep, share or convert. *Save a part…* writes a subset (the selection, the view, one status).
- **Export translation…** (`Ctrl+Shift+E`) writes what the *game* loads: the **output** chosen in the toolbar.
- The **mod dictionary** is written automatically at each save and export (and on request with *Dictionaries ▸ Save the mod dictionary*); it is what restores your work when the plugin is reopened.

## Output modes

| Mode | What it produces | Games |
|---|---|---|
| **Full plugin** | A standalone, fully translated `.esp` / `.esm`; a localized plugin gets its strings reinjected (de-localization). | All |
| **Override patch** | A patch plugin with only the translated records, loading after the original (it depends on it). | All but Morrowind |
| **STRINGS** | `.strings`, `.dlstrings`, `.ilstrings` in the target language, next to the localized plugin. On a plain Skyrim SE, Fallout 4 or Starfield plugin, becomes *STRINGS (localize the plugin)*: the plugin is localized and its STRINGS written. | Skyrim and later |
| **Hybrid** | STRINGS written from an open plugin (record and field context). | Skyrim and later |
| **DSD (SKSE)** | A Dynamic String Distributor JSON, injected at launch by SKSE without redistributing the mod. | Skyrim SE / AE |
| **Text file** | The translated interface file (MCM, INI, JSON…), in the target language next to the source file. | Text documents |

The list offers only what the document's game accepts; the others are greyed with a tooltip. Each entry's tooltip says in one sentence what it produces, and the entry that usually suits the open document is marked *(usual)* — STRINGS for a localized plugin, otherwise Override patch, otherwise Full plugin (Morrowind) — without being chosen for you. Before writing, the application asks once whether this is the right output for this game and mod (a dialog you can silence), and keeps a timestamped copy of any file it overwrites (*Settings ▸ Advanced ▸ Outputs*, *File ▸ Open the export backups folder*).

## Which lines are exported

The export dialog lists the statuses with their counts. By default **only Validated lines** are written; Pending, By similarity, Modified proposal and Custom can be added with a check box. For lines that are not exported, *Copy the source* writes the original text so that the game shows no empty field. The dialog also warns about lines the target encoding cannot write, forbidden line breaks, VMAD strings and the localization choice, and refuses to write while an error remains. The same policy is available to `ximod-cli export --statuses`. Each exported translation takes the line endings of its source (CRLF or LF); the mod dictionary keeps the text as typed.

**Perso and variants**: a line that uses its Perso exports the Perso (option *Write the shared translation (without Perso)*, `--no-perso`). When the document has variants, an *Outputs* group writes the common translation and each variant, each under its usual file name in its own folder; a line with a variant text writes it whatever its status (except Ignored). `ximod-cli export --variants common|all|<names>`.

**In-game debugging**: *Prefix each text with its identifier* writes every displayed line — its exported translation, or else its source — preceded by `[FormID]`, `[REC:FLD]` or both, cut to the field's limit after the prefix. The document is never changed and the export is noted in the log; never publish such a file. The dialog also counts the exported lines whose translation already starts with an identifier and shows them on request. `ximod-cli export --ids formid|sig|both` does the same.

## Quality before shipping

`F12` runs the checks (tags, numbers, lengths, line breaks, encodings, scripts, exclusion rules) and the grid marks each anomaly; `ximod-cli check` produces the same report as CSV and returns 1 when errors remain. Generated comments (EET, XML) can be exported for the tools that read them.

## Manifest

Every export folder can carry a `manifest.json` (format 1): the input plugin with its CRC-32, the stack applied, the counts per status, and each output with its size and CRC-32. `ximod-cli manifest` writes it; the package embeds it as `fomod/manifest.json`; a continuous-integration script compares it with the previous one to know whether anything changed.

## Packaging for the mod managers

*Tools ▸ Package a translation…*: from an export folder, a ZIP with a **FOMOD** installer (`fomod/info.xml`, `ModuleConfig.xml`) that Mod Organizer 2 and Vortex understand — name, version, author, description, the outputs grouped by option (STRINGS, patch, DSD) and the manifest. *Tools ▸ Translate a FOMOD…* translates an existing installer's texts; *Tools ▸ Translate the interface…* handles the mod's MCM and interface files.

Command line: `ximod-cli package <folder> --name … --version … --author … -o <zip>`.

## Encodings and STRINGS naming

Games before Skyrim SE use a code page per language (`assets/data/codepages.json`); the export converts and lists what cannot be converted. STRINGS files are named `<plugin>_<Language>.strings` (English name: `_French`) for Skyrim and Fallout 4, `<plugin>_<xx>.strings` (ISO 639-1) for Starfield; *Settings* lets you add a language the game does not ship (manual, chapter 19).
