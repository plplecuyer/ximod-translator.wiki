# Key Concepts

## Document

Whatever you open becomes a **document** in its own tab: a plugin (`.esp`, `.esm`, `.esl`), a set of STRINGS files, a localized plugin with its STRINGS, an interface file read through a *text format* (MCM `.txt`, `.ini`, JSON, XML, CSV…), or a dictionary from another tool. A document is a list of **lines**: each line is one translatable text with its identity (record signature such as `WEAP`, field such as `FULL`, FormID, editor ID), its source text, its translation, its status, its provenance, an optional review text and a comment. Several documents open at once; the *All mods* tab shows them together.

## Game

The game decides the record and field tables (which texts are translatable), the text encoding, the STRINGS naming, the outputs that make sense and the base dictionaries. It is read from the plugin's header when the file opens; a file that does not say its game (a text file, lone STRINGS) takes the game chosen in the toolbar, and the application asks if none is chosen. See [Supported Games](Supported-Games).

## The dictionary stack

When a document opens, its lines are filled from a **stack** of dictionaries, in order of priority:

1. the **mod dictionary** — this mod's own working file, with everything you did on it;
2. your **personal dictionary** (`Ctrl+M` adds the current line to it);
3. the **mod bases** — dictionaries of other mods for the same game (`assets/bases/mods/<Game>/`), for example a translation of a mod's previous version or of a mod it depends on;
4. the **game base** — the vanilla translation, built from the game's own files (`assets/bases/jeux/<Game>/`), in two tiers: by identity (same record and field) and by text only.

*Dictionaries ▸ Manage dictionaries…* shows the tree, lets you reorder, enable and disable each level, and reports after each opening how many lines each level filled. A text that two dictionaries translate differently is **ambiguous**: the line is marked `≠`, set to *Pending*, and the candidates are shown in the Vocabulary tab of the edit window.

## The mod dictionary

The file `<mod>_<SRC>-<DST>.ximdb` (format 5, JSON) is the memory of your work on one mod. It is written automatically when you save or export (configurable), records each line's translation, status, provenance and history (`.ximhist`, append-only), and recognizes the plugin by its CRC-32 so that opening a newer version of the mod restores what still applies and flags what changed (*Dictionaries ▸ Mod update…*). It also keeps the Perso column, the variants and the tags. Files written by older versions (formats 2 to 4) open without loss and are upgraded at their first save; a format 4 file is first copied to `backups/` (a 0.5.x version that rewrites a format 5 file loses the variants, the Perso and the tags).

## Statuses

| Status | Meaning | Exported by default |
|---|---|---|
| **To translate** | No translation yet | no |
| **Validated** | Reviewed by you — a line you type becomes Validated | **yes** |
| **Pending** | Filled by a dictionary or a service and waiting for your review; also ambiguous lines | no |
| **By similarity** | Filled by text-only matching (the same source text elsewhere) | no |
| **Modified proposal** | An automatic fill you have edited | no |
| **Custom** | A translation you want to keep as is (a deliberate choice, not to be overwritten by a dictionary) | no |
| **Ignored** | Must not be translated (script names, internal keys) | no |

Statuses are set with `F5`–`F8`, the optional status buttons of the grid, or the row menu; the export dialog chooses which statuses are written. Colours are configurable in *Settings*. See [The Grid, Filters and Review](The-Grid-Filters-and-Review).

## Provenance

Every filled line remembers where its translation came from — typed, which dictionary, which service, which assistant, propagated from a duplicate, taken from the review column — and shows it in the optional *Provenance* column and in the status tooltip. Nothing is changed silently.

## Output modes

What *Export translation…* writes, chosen in the toolbar: **Full plugin**, **Override patch**, **STRINGS**, **Hybrid**, **DSD (SKSE)** or **Text file**. The list only offers what the document's game accepts. See [Export and Packaging](Export-and-Packaging).

## Formats

| Role | Formats |
|---|---|
| Documents | `.esp` `.esm` `.esl` (TES3 and TES4 containers), `.strings` `.dlstrings` `.ilstrings`, interface files through text formats (`assets/data/text_formats.json`, editable in *Tools ▸ Data ▸ Text formats…*) |
| Dictionaries | `.ximdb` (XIMOD), `.sst` and `.xml` (xTranslator), `.eet` and `.eet.xml` (ESP-ESM Translator), `.dsd`/`.json` (Dynamic String Distributor), JSON pivot, CSV |
| Outputs | plugins, STRINGS, DSD, translated text files, manifest `manifest.json`, package ZIP with FOMOD |

*Dictionaries ▸ Convert…* converts between dictionary formats; `ximod-cli convert` does the same from a script.
