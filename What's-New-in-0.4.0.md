# What's New in 0.4.0

Full details, in French, in `CHANGELOG.md`; the GitHub Release page of each tag carries its section.

## 0.4.0 — 12 November 2026 (stage 3, lot 1: the grid and everyday editing)

- **Session log.** *Help ▸ Log…* (`Ctrl+Shift+J`) and a *Log* button in the status bar, shown after the first operation, counting unread warnings and errors. It keeps each opening, the dictionary stack level by level, target and output changes, checks, every exported file and every message; filters by level, document and text; *Show the lines* puts the lines behind a filter chip; copy and save as tab-separated text. Each entry also goes to `logs/ximod.log`. `ximod-cli --verbose` prints it on stderr, `--log <file>` appends it to a file, `--json` adds it to the answer object. No key and no text sent online ever enters the log.
- **Remembered choices.** Eight confirmation dialogs have a *Remember my choice* box, for the session or for good (`[Confirmations]` in `Config.ini`); *Settings ▸ General ▸ Remembered questions* lists them and asks them again.
- **Sort by column.** A click on a header sorts the view (ascending, descending, file order); status sorts by the work left to do; case and accents do not separate texts; the order is a snapshot, editing a line does not move it. Exports keep the order of the file.
- **"= source" filter.** A three-state button after the statuses: lines whose translation is the source, or the others; `ximod-cli check` reports them (`sameAsSource`).
- **Marks in the grid.** A margin bar per line coloured by its gravest mark (red error, orange warning, violet spelling), an icon for the nature of the line (dialogue, book, script, message), and a rich tooltip on the Source and Translation cells: identity, the whole text, the length against the field's limit, the marks. *Anomalies* lists the marked lines.
- **Transform the text.** *Tools ▸ Transform*: upper case (`Ctrl+Shift+U`), lower case (`Ctrl+Shift+L`), title case (`Ctrl+Shift+T`, with per-language exceptions in `title_case.json`), first letter, trim, add or remove a prefix or suffix. Tags, numbers, `%s` and line breaks are never touched; one undo step per command.
- **Debugging export.** In the export dialog, *In-game debugging ▸ Prefix each text with its identifier* — `[FormID]`, `[REC:FLD]` or both — writes every displayed line with its identifier, so that a text seen in the game leads to its line. The document is never changed. The dialog also warns about lines whose translation already starts with an identifier. `ximod-cli export --ids formid|sig|both`.
- **Outputs explained.** Each entry of the *Output* list has a one-sentence tooltip, repeated in the export confirmation; the entry that usually suits the open document is marked "(usual)". Nothing is preselected.
- **Line endings at export.** Each exported translation takes the line endings of its source (CRLF or LF): a book typed or pasted with plain line feeds no longer changes the plugin's form. The mod dictionary keeps the text as typed.
- **`Ctrl+G` to the site you choose.** Without an online service, `Ctrl+G` opens Google Translate (default), DeepL, ChatGPT, Claude or Perplexity (*Settings ▸ Online*); an assistant receives a translation instruction (languages, the line's tags and numbers to keep, answer only) followed by the line, also copied to the clipboard.
- **Fixed in the acceptance test.** Skyrim's magic placeholders `<mag>`, `<dur>` and `<area>` are now checked tags: a translation that loses one is an error in the grid, the *Anomalies* filter and `ximod-cli check`, and they are protected in online translation.


## 0.3.1 — 29 October 2026

The two decisions of the stage-2 acceptance test, both for the "basic path" of a first-time user:

- **Status of a typed translation.** When you leave the cell — grid or edit window — a line that had no translation becomes **Validated**; an automatic fill you retouched (By similarity, Pending) becomes **Modified proposal**; Validated and Custom do not change; an erased translation goes back to To translate. The status is set in the same undo step as the typing, duplicates of the Unique lines view included. The lines you type are therefore exported without any setting; automatic fills still wait for your review.
- **Opening without a game chosen.** *File ▸ Open…*, the recent files and drag and drop are no longer greyed while the Game list is empty: a plugin opens with the game of its header, which goes into the list for the next files; a file that does not say its game (text, lone STRINGS) takes the game of the list, and when the list is empty a message asks you to choose one.

## 0.3.0 — 29 October 2026 (end of stage 2, "enrichment")

The 34 requirements of stage 2 done in five lots. Two executables from now on: the interface `ximod-translator` and the command line `ximod-cli`. Working files of stage 1 (mod dictionaries of format 2, pivots) open without loss and move to format 4 at their first save.

**Lot 1 — grid, statuses and review.** Provenance on every line; timestamped history with rollback (`.ximhist`); optional columns (*Options ▸ Columns*): Review, Provenance, Comment, status buttons; counters per status in the status bar; per-column filters; ambiguous lines marked `≠`; character-by-character diff in the edit window; the "unique lines" view propagates to duplicates.

**Lot 2 — search and several files.** Advanced search with six combined criteria and presets; concordance in the dictionaries (`Ctrl+K`); partial save; the original is backed up at export; the mod dictionary is recognized by the plugin's CRC-32; propagation across open files and the *All mods* tab; common lines between files.

**Lot 3 — scripts and encodings.** Code pages per language with forcing (thirteen pages); localize a plugin (write its STRINGS) or de-localize it; VMAD script strings, locked by default and translatable on request; compiled Papyrus scripts and the strings they display; scripts of the older games and Papyrus sources; the Output list follows the game.

**Lot 4 — offline assistants.** Glossary of terms by group, patterns with variables ("%A% of %B%"), object derivation rules per game (the scroll from the spell), exclusion rules with generalization from a line, replacement matrices, normalized matching of the dictionaries, personal dictionary editor, mod update by CRC.

**Lot 5 — automation and exchanges.** Country / language reference window (*Options ▸ Properties…*); OpenAI-compatible profiles in JSON files (OpenAI, Mistral, a local Ollama server…), each with its prompt, limits and key; whole-document online translation with interruption; generic importer for text, XML and JSON files through editable text formats; *Analyse a folder* and *Compare two dictionaries* with merge; the command line with batch files, return codes, JSON output and a manifest of the outputs.

**Fixed in the acceptance test.** Country names in the country picker follow the interface language.

## 0.2.0 — 23 October 2026 (end of stage 1)

The first complete version: all games from Morrowind to Starfield, STRINGS and localized plugins, the dictionary stack with game bases built from the game files, statuses and colours, filters and counters, the edit window, the spell checker, online translation (DeepL, Azure, Google, OpenAI) with guard rails and keys in the keyring, the six output modes, quality checks, FOMOD packaging, 33 interface languages, portable or per-user configuration, autosave, installers for the three systems.

## What comes next — stage 3

"Comfort and special cases", in six lots: everyday grid and editing commodities (sorting, identical-to-source filter, row icons and margin bars, text transformations, a session journal, remembered dialog choices); right-to-left display (Arabic back in the interface), per-game preferences, per-field spell checking, an egui update and smaller binaries; translation variants per character and tags on lines; dictionary editing and two memory assistants; Fallout 76 archives, archive output and sorting-tag headers; voices, a 3D viewer and the integrated help.
