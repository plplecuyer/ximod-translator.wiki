# Building from Source

## Toolchain

- **Rust 1.97 or later** (edition 2024; `rust-version` in `Cargo.toml`). `rustup update stable`.
- Linux build dependencies (Debian / Ubuntu): `sudo apt-get install libgtk-3-dev libxkbcommon-dev libwayland-dev libasound2-dev libssl-dev pkg-config` — for egui/glow, the native file dialogs (rfd), audio (rodio) and TLS.
- Windows: the MSVC toolchain (`x86_64-pc-windows-msvc`). macOS: Xcode command-line tools.

## Build and run

```bash
cargo build --release                 # target/release/ximod-translator and ximod-cli
cargo run                             # the interface
cargo run -- MyMod.esp                # opens one or more files at start
cargo run --bin ximod-cli -- --help   # the command line
cargo test --workspace                # unit and integration tests (real plugins in tests/fixtures)
cargo clippy --all-targets --workspace -- -D warnings
cargo fmt --check
```

The workspace has the main crate plus `ximod-games` (game and field tables), `ximod-fomod` (FOMOD reading and writing), `esm-explorer`, `bsa-explorer` and `swf-explorer` (readers for plugins, archives and Flash interface files). The feature `gog-galaxy` (`--features gog-galaxy`) compiles the SQLite reader of the GOG Galaxy and Lutris databases; the shipped binaries include it.

Release builds take several minutes: `ximod-translator` embeds the 75 language-detection models (about 320 MB). `ximod-cli` is built too: under Linux and macOS it is the full command line, used by the tests (the packages ship a link to `ximod-translator` instead, made by `packaging/stage.sh`); under Windows it is the small console launcher that starts `ximod-translator.exe --ximod-cli`.

## Tests

About 570 tests (`cargo test --workspace`): the translation memory codecs (byte-exact EET rewrite, SST, DSD, XML dialects), the plugin parser and writer on real plugins of every game, the dictionary stack, statuses and provenance, the assistants, the exporters, the command line (`tests/cli.rs`), the 33 locales (`tests/no_hardcoded_text.rs` forbids any user-visible text in the code: every label goes through Fluent) and the stage-1 compatibility of old working files. Tests marked `#[ignore]` need the real mods of the acceptance material and environment variables (`XIMOD_RECETTE_D06`, `XIMOD_E1_BASE`).

## Conventions

- No user-visible string in Rust code: everything is a Fluent key in `assets/locales/<code>/main.ftl`, translated in all 33 languages at delivery; placeholders are written `{ $name }`.
- No API key in `Config.ini`, profiles, logs or outputs.
- Every operation on lines is one undo step and leaves a provenance.
- Data files are shipped read-only and overridden by a user copy, never edited in place.
- `cargo clippy -D warnings` and `cargo fmt` clean at every commit; the CI runs them on Ubuntu, Windows and macOS.

## Repository layout

```
src/            the library (tm, plugin, games, dict stack, export, online, i18n, cli…) and ui/
src/bin/cli/    ximod-cli (the Windows console launcher; the full command line elsewhere)
ximod-games/ ximod-fomod/ esm-explorer/ bsa-explorer/ swf-explorer/   workspace crates
assets/         locales, data, fonts, dictionaries (Hunspell), icons, images; bases/ stays empty on GitHub
tests/          integration tests and fixtures
examples/       small tools (dump a plugin, preview a dialog, benchmarks)
tools/          i18n helpers, fixture makers, the online simulator used by the tests
docs/cli/       scripts and examples for the command line
packaging/      stage.sh, Windows installer (Inno Setup), macOS bundle, Linux desktop file
Manuals/        the user manuals shipped in every package
.github/        ci.yml and release.yml
```

Not in the repository (`.gitignore`): `target/`, the game and mod bases (`assets/bases/*/*`, the game's own text), the portable-mode folders the application writes next to the executable (`Config.ini`, `autosave/`, `cache/`, `data/`, `dict/`, `logs/`), and the maintainer's `Archives/`.

## Continuous integration and releases

- `.github/workflows/ci.yml`: build, `clippy -D warnings`, tests and the `gog-galaxy` build on Ubuntu 22.04, Windows and macOS 14, at every push and pull request.
- `.github/workflows/release.yml`: on a tag `vX.Y.Z` that matches `Cargo.toml` (`packaging/check-version.sh`), builds Windows x64, Linux x64 and a universal macOS bundle (Apple Silicon and Intel, both compiled on the Apple Silicon runner and joined with `lipo`), stages the packages with `packaging/stage.sh` (both executables, assets without any base, manuals, `docs/cli/`), produces the ZIP and the Inno Setup installer, the tar.gz, the `.app` bundle as `.dmg` and `.app.zip`, and publishes the GitHub Release whose body is the matching section of `CHANGELOG.md` (`packaging/changelog-section.sh`).

The macOS bundle is not signed or notarized (right-click ▸ Open on first launch).
