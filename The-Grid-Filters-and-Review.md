# The Grid, Filters and Review

## The grid

One row per translatable text. Columns: **St** (status glyph and colour, `≠` for an ambiguous line, `[!]` for a quality anomaly), **GRUP** (record signature), **Field**, **EDID**, **Source**, **Translation** (edited in place), and the optional columns of *Options ▸ Columns*: status buttons, **Review**, **Provenance**, **Comment**, and **File** in the *All mods* tab. The grid is virtualized: a document of 60 000 lines scrolls like a short one.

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

The filter bar combines, with AND: a text filter (in source, translation, EDID, signature or comment; regular expressions with `.*`), the status toggles, record and field lists, provenance, length bounds, *Anomalies*, *Ambiguous*, *Unique lines*, and per-column filters (`Ctrl+Shift+F`, a filter row under the headers). Chips remember a filter set from the row menu (this record, this speaker, this source). *Advanced search* (`Ctrl+Alt+F`) adds six combined criteria with regular expressions and captured groups compared between source and translation, with saved presets.

The **Unique lines** view shows one line per distinct source text; what you translate there propagates to the duplicates. The status bar counts total, shown, unique and remaining lines.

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
