# XIMOD Translator

**XIMOD Translator** is a desktop tool for translating mods of Bethesda games — Morrowind, Oblivion (and Oblivion Remastered), Skyrim (LE and SE/AE), Fallout 3, Fallout: New Vegas, Fallout 4, Fallout 76 and Starfield — on Windows, Linux and macOS. It is the companion of **XIMOD Architect**, written in Rust with the egui user interface, and its interface is available in 33 languages, Arabic included.

Current version: **0.6.0** (4 December 2026). See [What's New in 0.6.0](What's-New-in-0.6.0).

## What it does

- Opens plugins (`.esp`, `.esm`, `.esl`), STRINGS files, localized plugins, interface files (MCM, INI, JSON, XML, text formats) and the dictionaries of other tools (xTranslator `.sst`/`.xml`, ESP-ESM Translator `.eet`, Dynamic String Distributor).
- Shows every translatable text in a grid with a **status** (To translate, Validated, Pending, By similarity, Modified proposal, Custom, Ignored), filters, counters, a review column, a history and unlimited undo; a Perso column, per-character variants (two published translations of one mod, each to its output) and tags to organise the work.
- Pre-fills the translation from a **stack of dictionaries**: the game's own translation (vanilla base), dictionaries of other mods, your personal dictionary and the mod's own working dictionary. Offline assistants (glossary, patterns, derivations) and online services (DeepL, Azure, Google, any OpenAI-compatible server including local models) complete it.
- Exports a full plugin, an override patch, STRINGS files, a DSD file for SKSE or a translated text file, checks the result (tags, numbers, lengths, encodings), writes a manifest and packages everything with a FOMOD installer for the mod managers.
- Does all of it without a window too: **ximod-cli** scripts every step, in batches, for continuous integration.

## Pages

| Page | Content |
|---|---|
| [Getting Started](Getting-Started) | Install, first launch, the basic path from a plugin to an exported translation |
| [Key Concepts](Key-Concepts) | Documents, the dictionary stack, the mod dictionary, statuses, output modes |
| [Supported Games](Supported-Games) | The games, where their files live, which outputs each game accepts |
| [Dictionaries and Auto-Translation](Dictionaries-and-Auto-Translation) | Vanilla bases, mod bases, personal dictionary, assistants, online services |
| [The Grid, Filters and Review](The-Grid-Filters-and-Review) | Editing, statuses and colours, filters, unique lines, review, history |
| [Export and Packaging](Export-and-Packaging) | Output modes, which statuses are exported, quality checks, manifest, FOMOD package |
| [Command Line](Command-Line) | ximod-cli: commands, batch files, return codes, API keys |
| [Configuration](Configuration) | Portable or per-user mode, `Config.ini`, data folders, where nothing secret is stored |
| [Building from Source](Building-from-Source) | Rust toolchain, system dependencies, features, CI and release workflows |
| [What's New in 0.6.0](What's-New-in-0.6.0) | The 0.6.0 release and the earlier ones |

## Manuals

The complete user manual ships with the application in `Manuals/` (French and English, PDF and Word), about a hundred pages with screenshots. The wiki summarizes it; the manual stays the reference. Inside the application, **F1** opens it.

## Licence and credits

XIMOD Translator is distributed under the licence in the repository's `LICENSE` file. The translation memory engine descends from `xmod_tm`; the format knowledge of xTranslator and ESP-ESM Translator files comes from reading those tools' outputs, not from their code. Fonts are Noto (SIL Open Font License); flags are shared with XIMOD Architect.
