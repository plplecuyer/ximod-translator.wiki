# Command Line

`ximod-cli` is the command line shipped with the interface: under Linux and macOS a link to `ximod-translator`, which runs as the command line when it is started under that name; under Windows a small console launcher, `ximod-cli.exe`, which starts `ximod-translator.exe` in its console and returns its code (redirections, pipes and `Ctrl+C` work as with any console program). It uses the same library, the same `Config.ini` (or the one in the folder given to `--config`, never written), the same dictionary stack, the same statuses and the same writers: what it produces is byte for byte what the interface would produce with the same settings. It opens no window, so it runs on a server or in a continuous-integration job.

```
ximod-cli <command> [options]
```

| Command | Does |
|---|---|
| `info <file>` | Game, detected languages, lines per record type, mod dictionary state, interface files found. |
| `import <file> --format <id> [-o <ximdb\|json>]` | Opens a text, JSON or XML file with a text format and writes the pivot or the dictionary. |
| `apply <file> [--write-dict] [--variant <name> --load <file> [--match record\|text]] [--return <dictionary>]` | Opens the file, applies the dictionary stack, reports what each level filled; `--write-dict` saves the mod dictionary; `--variant … --load` fills a variant from a translated file; `--return` takes back a partial dictionary. |
| `assist <file> [--glossary] [--patterns] [--derive] [--overwrite …] [--write-dict]` | Applies the offline assistants to the whole document (lines become Pending). |
| `translate <file> --service <id> --max-chars <n> [--scope untranslated\|document] [--write-dict]` | Translates online within a budget of characters; refuses without `--max-chars`. |
| `check <file> [--fail-on error\|warning] [--tag <names>] [--report <csv>]` | The quality checks, one line per finding; code 1 on errors (or on warnings with `--fail-on warning`). |
| `export <file> [--output strings\|hybrid\|override\|full\|dsd] [--statuses …] [--strict] [--no-esl] [--ids formid\|sig\|both] [--convert s2t\|s2tw\|s2hk] [--no-perso] [--variants common\|all\|<names>] -o <folder>` | Writes an output from the mod dictionary; without `--output`, the output set for the game (`[Game.<id>]`); `--ids` writes a debugging export with identifiers; `--convert` converts simplified Chinese translations to traditional (standard, Taiwan, Hong Kong) in the output only. |
| `manifest <folder> [--input <plugin>…] [-o <manifest.json>]` | Describes the outputs of a folder: sizes, CRC-32, lines, stack. |
| `compare <A> <B> [--mode record\|text] [--fold] [--report <csv>] [--merge <ximdb> --prefer a\|b]` | Compares two dictionaries or translations, by record or by text; optional merge. |
| `scan <folder> [--no-subdirs] [--scripts] [--report <csv>]` | What the stack would translate of every file in a folder. |
| `convert <input> [--tag <names> [--split [--format …]]] -o <output>` | Dictionary conversions (EET, SST, XML, pivot, `.ximdb`); `--tag` keeps the lines carrying those tags, `--split` writes one file per tag. |
| `package <folder> [--name …] [--version …] [--author …] [--website …] [--description …] [--plugin <esp>] [--no-info] [-o <zip>]` | Packages the outputs with a FOMOD installer. |
| `batch <batch.json>` | Chains the commands described in a batch file. |

Common options: `--game <id>`, `--from <iso3>`, `--to <iso3>` (defaults: the file's header, then `Config.ini`, the settings of the game first), `--json` (one JSON object on stdout, messages on stderr), `--quiet`, `--verbose` (the session log on stderr), `--log <file>` (the session log appended to a file), `--lang <iso3>` (language of the messages, 33 available), `--no-color`, `--config <folder>`, `--help`. `ximod-cli <command> --help` prints the command's options.

## Return codes

| Code | Meaning |
|---|---|
| 0 | Done. |
| 1 | Done with reservations: check found errors, untranslated lines with `--strict`, `translate` stopped by `--max-chars`. |
| 2 | Not done: file not found, unknown option, invalid format, service unreachable, write refused. Nothing was written. |

## API keys

The interface keeps keys in the system keyring. The command line reads them from the environment: `XIMOD_KEY_<SERVICE>` — the service id in capitals, non-alphanumeric characters replaced by `_`: `XIMOD_KEY_DEEPL`, `XIMOD_KEY_AZURE`, `XIMOD_KEY_GOOGLE`, `XIMOD_KEY_OPENAI_LOCAL` for the profile `openai:local`. A key never appears on stdout, on stderr, in `--json` output or in a log, even with `--verbose`.

## Batch files

A batch file (format 1) sets the defaults (game, languages, output folder, `stopOnError`) and a list of jobs, each on one file or a glob pattern, with ordered steps; a step is a command name or an object with the command's options. The whole file is validated before anything runs (code 2 on an invalid step, nothing written). A failing check gives a final code of 1 and the batch goes on unless `stopOnError` is true.

```json
{
  "format": 1,
  "game": "SkyrimSE", "from": "eng", "to": "fra", "out": "out/",
  "stopOnError": false,
  "jobs": [
    { "file": "mods/Apocalypse - Magic of Skyrim.esp",
      "steps": [ "apply", { "assist": { "derive": true } }, "check",
                 { "export": { "output": "dsd", "statuses": ["validated", "pending"] } },
                 { "export": { "output": "override", "statuses": ["validated", "pending"] } },
                 "manifest", { "package": { "version": "9.45", "author": "Patrice" } } ] },
    { "files": "mods/patches/*.esp",
      "steps": [ "apply", "check", { "export": { "output": "dsd" } }, "manifest" ] }
  ]
}
```

## Examples

```
ximod-cli info "Apocalypse - Magic of Skyrim.esp"
ximod-cli --to fra apply "Apocalypse - Magic of Skyrim.esp" --write-dict
ximod-cli check "Apocalypse - Magic of Skyrim.esp" --report check.csv
ximod-cli export "Apocalypse - Magic of Skyrim.esp" --output dsd --statuses validated,pending -o out
ximod-cli manifest out --input "Apocalypse - Magic of Skyrim.esp"
ximod-cli package out --name "Apocalypse" --version 9.45 --author Patrice -o Apocalypse-FR.zip
XIMOD_KEY_DEEPL=… ximod-cli translate Mod.esp --service deepl --max-chars 50000 --write-dict
ximod-cli --json batch batch.json
```

`docs/cli/` in the repository and in every package holds `rebuild.sh` and `rebuild.ps1` (rebuild a published translation from its plugin and mod dictionary), `batch-example.json` and `github-actions.yml` (rebuild the outputs at each update of the mod dictionary, fail if `check` finds errors). The manual's chapter 18 describes everything in detail.
