# Dictionaries and Auto-Translation

Everything that fills a translation for you goes through the **Dictionaries** menu and the **Apply** commands, and every fill leaves a provenance on the line. Nothing is written in your place without being visible and reversible.

## The stack

| Level | Where | What it is |
|---|---|---|
| Mod dictionary | `assets/bases/mods/<Game>/<mod>_<SRC>-<DST>.ximdb` | The mod's own working file (format 5): translations, statuses, provenance, history, Perso, variants and tags. Written automatically. |
| Personal dictionary | `dict/` in the configuration folder | Your own vocabulary, across mods and games of the same language pair. `Ctrl+M` adds the current line; the editor (*Dictionaries ▸ My personal dictionary…*) lets you correct it. |
| Mod bases | `assets/bases/mods/<Game>/` | Other mods' dictionaries: an earlier version, a dependency, a translation you received. Converted from xTranslator or ESP-ESM Translator files if needed. |
| Game base | `assets/bases/jeux/<Game>/` | The vanilla translation, built from your own game files, by identity (record and field) then by text only. |
| Text-only bases | any `.ximdb` | A dictionary applied by text only, whatever the record — useful for glossaries and shared terminology. |

*Dictionaries ▸ Manage dictionaries…* shows the tree, with a check box and an order per level; the report after opening says how many lines each level filled, how many were **normalized** (matched after trimming spaces, case or punctuation differences) and how many are **ambiguous**. *Apply dictionaries…* re-applies the stack to a selection, the view or the document, with the policy of your choice (fill empty lines only, or overwrite automatic fills).

## Ambiguities

When two dictionaries give different translations for the same source, the line takes the highest-priority candidate, becomes *Pending* and shows `≠`; the *Vocabulary* tab of the edit window lists the candidates, and the *Ambiguous* filter gathers all such lines. The provenance records `|amb:<n>`.

## Propagation and duplicates

A text that appears several times (the same source on several records) can be translated once: the *Unique lines* view shows one line per distinct source, and translating it propagates to its duplicates; the application proposes the propagation at each typed line when you want it (*Settings ▸ General*), and `Ctrl+F6` applies a translation to every line with the same source, across the open files if asked.

## Offline assistants

*Tools ▸ Data ▸ Glossary, patterns and derivations…* and *Dictionaries ▸ Apply assistants…*:

- **Glossary** (`assets/data/assist/glossary_<SRC>-<DST>.json`): fixed terms that a dictionary would miss (one word in a long text).
- **Patterns** (`patterns_<SRC>-<DST>.json`): parametrized templates — "Scroll of %A%" → "Parchemin - %A%" — where `%A%` is itself translated by the stack.
- **Derivations** (`derive_<Game>.json`): rules per game that derive a translation from a known one (the scroll from the spell, the enchanted weapon from its base).
- **Replacement matrices** (*Tools ▸ Data ▸ Replacement matrices…*): systematic substitutions per target language (typography, quotes, non-breaking spaces), applied by *Find and replace* or on export.
- **Exclusion rules** (`assets/data/rules/exclusions.json`): patterns that must never be translated (tags, variables, sorting prefixes); a rule can be generalized from a line you fix.

Lines filled by an assistant are *Pending*, with the assistant's name in their provenance.

## Online services

*Settings ▸ Online*. Services: **DeepL**, **Azure Translator**, **Google Cloud Translation**, and any number of **OpenAI-compatible profiles** — `api.openai.com`, Mistral, Groq, or a local server (Ollama, LM Studio, vLLM) through `http://localhost:11434/v1`. A profile is a JSON file (`assets/data/online/profiles/<id>.json`, user copy wins) with the endpoint, the model, the system prompt (`%lang_source%`, `%lang_dest%`, `%game%`), the answer format and its own sampling settings and limits.

- **Keys** are stored in the system keyring (Windows Credential Manager, macOS Keychain, Secret Service on Linux), never in `Config.ini`, profiles, logs or exports. The command line reads them from `XIMOD_KEY_<SERVICE>` environment variables.
- **Guard rails**: characters per request, lines per batch, requests per minute, a warning threshold per session, a timeout and a proxy; tags, numbers and line breaks are protected by placeholders and checked when the answer comes back. A whole document can be sent (`Ctrl+Shift+G`), interrupted at any time, and undone in one `Ctrl+Z`.
- **Cache**: every answer is cached per service and language pair (`cache/online/`), so that the same text is never paid twice.
- Translations received online are *Pending* and marked with the service in their provenance; they are not exported until you validate them.
- **Without a service**, `Ctrl+G` opens the page chosen in *Settings ▸ Online*: Google Translate (default) or DeepL with the line, or an assistant — ChatGPT, Claude, Perplexity — with a translation instruction followed by the line, also copied to the clipboard. A text longer than the page translates at once (5,000 characters for Google Translate, 1,500 for free DeepL) goes in parts cut after a line break or a sentence: `Ctrl+G` again on the same line opens the page with the next part. The assistants' address formats are not documented by their publishers and may change.

## Looking things up

- **Concordance** (`Ctrl+K`): how a word or phrase is translated across all loaded dictionaries, from the current line.
- **Dictionary viewer** (*Dictionaries ▸ View a dictionary…*): browse and search any `.ximdb`, including game bases of a million lines.
- **Compare two dictionaries** (*Dictionaries ▸ Compare two dictionaries…*): differences, by record and by text, with a CSV report and an optional merge.
- **Analyse a folder** (`File ▸ Analyse a folder…`): what the stack would translate of every plugin and text file in a folder, before opening anything.
