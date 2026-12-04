# The Grid, Filters and Review

## The grid

One row per translatable text. Columns: **St** (status glyph and colour, `≠` for an ambiguous line, `[!]` for a quality anomaly), **GRUP** (record signature), **Field**, **EDID**, **Source**, **Translation** (edited in place), and the optional columns of *Options ▸ Columns*: status buttons, **Review**, **Provenance**, **Comment**, and **File** in the *All mods* tab. The grid is virtualized: a document of 60 000 lines scrolls like a short one.

**Sorting**: a click on a column header sorts the view (ascending, descending, back to the file order); the status column sorts by the work left to do. The order is a snapshot — editing a line does not move it — and exports keep the order of the file. **Marks**: a bar in the left margin takes the colour of the line's gravest mark (red: error such as a lost tag or number; orange: warning such as a length over the limit or extra spaces; violet: a word the spell checker flagged); the St cell shows the nature of the line (dialogue ❝, book ▤, script ⚙, message ✉); the Source and Translation tooltips show the identity, the whole text, the length against the field's limit and the marks (*Options ▸ Columns ▸ Rich tooltips*).

Editing: click in the Translation cell and type; `Enter` opens the **edit window** (source and translation side by side, the Vocabulary tab with the dictionaries' candidates and the concordance, instant translation `F9`, special characters shown on request, `Alt+→` / `Alt+←` to move between lines). `Ctrl+↓` validates the line and moves to the next one; `Ctrl+F8` copies the source; `Ctrl+C` / `Ctrl+V` copy and paste a translation (or paste into every selected line).

Selection: click, `Ctrl`+click, `Shift`+click; the row menu (right click) applies to the selection — status, apply the dictionaries, add to the personal dictionary, propagate to the same source, translate online, concordance, history, filter on this record, this source or this speaker, book preview.

## Statuses and colours

| Key | Status |
|---|---|
| `F5` | Validated |
| `F6` | Pending |
| `F7` | Custom |
| `F8` | Ignored |

A line you type becomes *Validated* when you leave the cell; an automatic fill you edit becomes *Modified proposal*; an erased translation goes back to *To translate*. The colours are chosen in *Options ▸ Status colors…*; the status bar shows a counter per status (click one to filter on it).

## Filters

The filter bar combines, with AND: a text filter (in source, translation, EDID, signature or comment; regular expressions with `.*`), the status toggles, record and field lists, provenance, length bounds, *Anomalies*, *Ambiguous*, *Unique lines*, and per-column filters (`Ctrl+Shift+F`, a filter row under the headers). The **= source** button (three states) keeps the lines whose translation is the source text, or the others. Chips remember a filter set from the row menu (this record, this speaker, this source). *Advanced search* (`Ctrl+Alt+F`) adds six combined criteria with regular expressions and captured groups compared between source and translation, with saved presets.

The **Unique lines** view shows one line per distinct source text; what you translate there propagates to the duplicates. The status bar counts total, shown, unique and remaining lines.

## Transform the text

*Tools ▸ Transform* (and the row menu): upper case `Ctrl+Shift+U`, lower case `Ctrl+Shift+L`, title case `Ctrl+Shift+T`, first letter in capitals, trim the spaces, add or remove a prefix or a suffix. Only the translation changes; tags, numbers, `%s` and line breaks stay as they are. Title case leaves the small words of the target language in lower case (`assets/data/text/title_case.json`, editable in *Settings ▸ Advanced*). In the edit window the shortcuts act on the selection.

## Find and replace

`Ctrl+H`: plain or regular-expression replacement in the document, the view or the selection, with a preview; the **replacement matrices** (*Tools ▸ Data ▸ Replacement matrices…*) apply a whole set of substitutions per target language in one go. Every run is one undo step.

## Review

The optional **Review** column is a second translation, for a reviewer, or for a translation you want to compare with yours (*Load into the review…* fills it from another dictionary or plugin). *Translation = Review* (`Ctrl+Shift+R`) accepts the review as the translation (status Validated, provenance "review"); *Review = Translation* and *Clear the review* complete the set. The dialogue window (`F10`) and the book preview help the reviewer read in context.

## History and undo

- **Undo / redo** (`Ctrl+Z`, `Ctrl+Y`): every operation — a typed line, a status change, a dictionary application on 2 000 lines, an online batch — is one step; depth and memory bound are configurable.
- **History** (*History…*, `Ctrl+Alt+Z` for the previous version of a line): a timestamped, append-only record of each line's successive translations, written next to the mod dictionary (`.ximhist`); from it you can bring back a line's earlier value or see what changed in a session.
- **Autosave and backups**: periodic backups in `autosave/`, resumed after an abnormal exit; timestamped copies of the files the application rewrites (*Settings ▸ Advanced*).

## Quality checks

`F12` (*Quality checks…*): tags and aliases (`<Alias=…>`, `<mag>`, `<dur>`…), numbers, maximum lengths per field, forbidden line breaks, characters the target encoding cannot write, script strings, and the exclusion rules. Each finding is a line in the report; *Fix* restores aliases and numbers from the source where it can; the grid marks the lines with `[!]`. The same checks run from the command line (`ximod-cli check`) and gate an export with `--strict`.

## Scripts and VMAD

Script property strings (VMAD) are listed with the rest but **locked** by default: *Scripts ▸ Translate the VMAD strings of this file* unlocks them for a document, and each line can be locked or unlocked by hand. *Scripts ▸ Mod scripts…* shows the Papyrus sources shipped with the mod and the strings they display; `papyrus_rules.json` says which ones are translatable.

## Perso, variants and tags

- **Perso** (*Options ▸ Columns ▸ Perso*): your own version of a line beside the shared translation. *Perso ▸ Use the Perso column* sends it to the game instead of the translation, which stays untouched; a *Perso:* filter finds those lines.
- **Variants** (*Tools ▸ Document variants…*): up to eight named alternative translations, each with its column, its edit-window field and its output folder — Sim Settlements 2 for Nate and for Nora. *Dictionaries ▸ Load into a variant…* fills one from a translated file; ⚠ marks a variant whose translation changed since; *Variant:* filters.
- **Tags** (line menu *Tags ▸*, *Tools ▸ Document tags…*): coloured names, several per line, and the reserved *Awaiting answer* tag with its question. The *Tags* filter includes or excludes each tag; *Dictionaries ▸ Export by tag…* and *Take back a partial dictionary…* share part of the work with a collaborator.

All three are saved in the mod dictionary (format 5) and are undoable.

## Right-to-left languages and Chinese

A document whose source or target language is written right to left (Arabic, Persian, Urdu, Hebrew…) is shown in its visual order, letters joined and right-aligned, in the grid, the edit window, the concordance, the history and the checks; tags, parameters and numbers keep their place. Typing happens in logical order; in the edit window a *Preview* line above the field shows the result. Files always keep the logical order. The interface itself can be shown in Arabic (*Settings ▸ General ▸ Interface language*), in reading order, without mirroring the layout. For Chinese, *Tools ▸ Transform ▸ Simplified ↔ traditional Chinese…* converts the selection, the view or the document (standard, Taiwan, Hong Kong, and back) in one undo step; the export dialog can convert the output alone.

## Shortcuts

Every shortcut can be changed in *Settings ▸ Shortcuts* (click, press the new combination; Backspace removes it; conflicts are shown with a *Replace* button). If a shortcut does nothing, another program may take it for the whole system — the manual's appendix "Keyboard shortcuts" explains how to find which one (`XIMOD_KEY_LOG=1`).
