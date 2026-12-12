# Thrash Machine

[![license](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue)](LICENSE-APACHE) <img src="https://img.shields.io/github/repo-size/Bli-AIk/thrash-machine.svg"/> <img src="https://img.shields.io/github/last-commit/Bli-AIk/thrash-machine.svg"/> <img src="https://img.shields.io/github/v/release/Bli-AIk/thrash-machine.svg"/> <br>
<img src="https://img.shields.io/badge/Deltarune-001225?style=for-the-badge&labelColor=001225&logo=undertale&logoColor=ff0000" /> <img src="https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white" /> <img src="https://img.shields.io/badge/Kristal-FF6B35?style=for-the-badge&logo=love2d&logoColor=white" />

**Thrash Machine** — a Kristal template for getting work done: the utility packages I maintain (localization, object editor, debug tools...) are all wired up as submodules, so you can start building right away.

| English | 简体中文                |
| ------- | ----------------------- |
| English | [简体中文](./README.md) |

## Kristal Version Support

| `kristal`                                                                                                                     | `thrash-machine` |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/eeb62345937bb572561174d973d8e51f6327c869) (`eeb6234`, 2026-12-07) |                  |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/eaf9e0ef4472f2a8090a76fc8b6194230c3e30f7) (`eaf9e0e`, 2026-10-18) | v0.3.2           |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/8e592d84065263138d4e92593f0a4ab780d93822) (`8e592d8`, 2026-09-21) | v0.3.1           |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/f62afea63ccab02f468c24ac0d096bd8a2c9aa81) (`f62afea`, 2026-08-16) | v0.2.0 - v0.3.0  |
| [v0.10.0](https://github.com/KristalTeam/Kristal/commit/752bc0688ba97ca8a256ba9125b7e05a1ca6edbd) (`752bc068`, 2026-06-23)    | v0.0.0 – v0.1.0  |

## What's Inside

- **Utility libraries**: localization, object editor, battle debug launcher, terminal console — integrated as submodules, pruned per config (see the list below)
- **Build scripts**: .love for Linux, Windows executable and Android APK packaging, with automatic icon handling
- **GUI launcher**: `gui.cmd` opens a graphical launcher that fetches the release matching your engine version (SHA256-verified) and runs build tasks with one click
- **Automated releases**: via [release-please](https://github.com/googleapis/release-please) — merge the release PR and assets are packaged and uploaded automatically

### Library List

| Library                      | Purpose                                                                            | Note       |
| ---------------------------- | ---------------------------------------------------------------------------------- | ---------- |
| kristal-i18n                 | Localization, en/zh_hans built in, switchable in-game                              |            |
| kristal-object-selector-plus | Scene object editor (Blender-style G/R/S transforms)                               |            |
| terminal-cli                 | Terminal debug console (Linux/POSIX)                                               |            |
| kristal-debug-tools          | Battle debug launcher: jump into an encounter, wave, TP or mercy of your choice    |            |
| MagicalGlassRedux            | UT-style light world battle content pack (fork)                                    | (optional) |
| UndertaleMonstersRecreation  | UT monster content examples: Froggit, Moldsmal, a shop; requires MagicalGlassRedux | (optional) |
| .emacs / .helix              | Project-level editor config (LuaLS, Kristal paths)                                 |            |

## Optional Extensions

Want to build UT-style light world battles and monster content? MagicalGlassRedux (light world battles) and UndertaleMonstersRecreation (monster content examples: Froggit, Moldsmal, a shop; depends on the former) are optional extensions for exactly that — toggle them in the top-level `optionalLibraries` of `mod.json` (IDs come from each `lib.json`):

```jsonc
"optionalLibraries": {
    "magical-glass": true,
    "undertale_monsters_recreation": true
}
```

`undertale_monsters_recreation` depends on `magical-glass`: disabling MGR also disables UMR (even if UMR is still `true`); disabling UMR alone does not affect MGR. Initialize the submodules before use:

```sh
git submodule update --init libraries/MagicalGlassRedux libraries/UndertaleMonstersRecreation
```

Not ready to commit to a config change? Libraries can be toggled for a single launch, leaving `mod.json` untouched:

```sh
just run libs=mgr            # this launch includes MGR
just run libs=mgr,umr -w 3   # both packs, plus the usual debug arguments
just run libs=-umr           # this launch drops UMR
just run libs=-kristalI18n   # any library, not just the optional extensions
```

Name a library either by the `alias` its `lib.json` declares (MGR is `mgr`, UMR is `umr`) or by its full id. No prefix — or a `+` — forces it on; a `-` prefix forces it off. Enabling a library pulls in the libraries it depends on, so `libs=umr` enables MGR as well. An unknown name fails at startup and lists every valid name.

Writing `just libs=mgr run` (with `libs=` before the recipe name) or setting `THRASH_MACHINE_OPTIONAL_LIBS=mgr just run` is equivalent — the `run` recipe just reads the `libs=` that follows `run` out of its arguments, so you do not have to remember the order.

## Quick Start

**1. Get the template**

**Option 1: Direct download (quick)**

Download `thrash-machine-<version>-full-source.zip` (or `.tar.gz`) from the [Releases](https://github.com/Bli-AIk/thrash-machine/releases) page — the complete source with all submodules already checked out, ready to unpack.

**Option 2: Version control**

This is a **template repository**: click **Use this template** on the repo page to create your own copy (submodule references come along), then clone your own repo — your version history and releases stay yours. Cloning directly works too:

```sh
git clone --recurse-submodules https://github.com/Bli-AIk/thrash-machine.git
cd thrash-machine
```

**2. Make it yours**

Rename the cloned folder to your project name and run it directly — without `--name` the folder name is used automatically:

```sh
# Linux / Git Bash
./tools/start.sh --yes
./tools/start.sh --name "My Project" --yes
```

```powershell
# Windows (PowerShell; no Git Bash needed)
.\tools\start.ps1 --yes
.\tools\start.ps1 --name "My Project" --yes
```

The script renames the project ID and name and pulls all submodules (`--yes` skips prompts; see `./tools/start.sh --help` for details).

**3. Run it**

```sh
make test                                  # static assertions + syntax check
just run                                   # launch — Kristal engine found automatically
```

The launcher walks up from the project directory looking for the engine (a folder containing `main.lua` and `src/kristal.lua`) — putting the project under the engine's `mods/` (`<Kristal>/mods/<your-project>`) needs no setup at all. If the project is not inside an engine tree, the error tells you exactly what to do: `Kristal engine not found. Set KRISTAL_ROOT=/path/to/Kristal.`

```sh
# Linux: this command only
KRISTAL_ROOT=/path/to/Kristal just run
```

```powershell
# Windows: this session
$env:KRISTAL_ROOT = "C:\path\to\Kristal"; just run
```

For a permanent setup, add `KRISTAL_ROOT` to your environment (Windows system settings, Linux shell config).

Debug arguments pass straight to kristal-debug-tools: `just run --encounter` (jump straight into an encounter), `just run --wave 2 --tp 50` (pick the wave and starting TP), `just run --lang zh-hans` (startup language for this run). Libraries toggle the same way for a single launch — see `just run libs=...` under "Optional Extensions" above.

Prefer a GUI? Windows users can double-click `gui.cmd` (or `just gui` elsewhere) to open the graphical launcher — run items, debug arguments and chapter config are all visual, and build tasks work there too (see "Packaging → GUI packaging" below).

## Packaging

### Command line

Windows and Linux/CI use separate entry points, same output:

```powershell
# Windows: native PowerShell entry, no Git Bash needed
tools\build.cmd all      # everything (love + win + mod)
tools\build.cmd love     # .love package
tools\build.cmd win      # Windows x64 package
tools\build.cmd mod      # project ZIP ready for mods/
```

```sh
# Linux / CI
just build                # release/debug .love + Windows x64 (output in dist/)
just build-win            # Windows x64 only
just build-love           # .love only
just build-mod            # project ZIP (dev tools stripped)
```

Linux needs git, tar, unzip, curl, love (Arch: `sudo pacman -S love`); Windows needs Git, PowerShell, LÖVE 11.5.

### Android: two modes

- **Wrap build**: `just build-android-wrap`, no Android SDK/NDK needed — JDK 17, the official LÖVE shell APK and build-tools are fetched automatically; good for quick personal usage; the trade-off is a fixed package name/icon/app name, and no Google Play publishing.
- **Compile build**: `just build-android`, builds the APK from source with custom package name/icon; use this for real distribution.

On Windows, double-click `tools\build_android.cmd` and follow the prompts (arguments also work: `build_android.cmd wrap` / `build_android.cmd compile`); neither path needs Git Bash. JDK resolution order: `THRASH_MACHINE_ANDROID_JAVA_HOME` / `JAVA_HOME` (explicit) → a version-matching `java` on PATH → auto-downloaded portable Temurin 17 (`THRASH_MACHINE_FETCH_JDK=0` disables the download).

### GUI packaging

Double-click `gui.cmd` in the repo root on Windows (`just gui` elsewhere) to open the kristal-debug-tools graphical launcher:

1. Expand "Run item list (advanced)" → **Project Build** group
2. Click `build` / `build-mod` / `build-android` — each task runs in a separate terminal window with live output

The launcher only downloads the fixed release matching the current engine version (SHA256-verified), never `latest`; retry later if the target release is not uploaded yet. The launcher itself needs no just / Rust / Node.

### Engine source

Builds pin the Kristal commit recorded in this repo's version table (shallow-cloned to `.build/Kristal`). To change the source: run `THRASH_MACHINE_KRISTAL_SOURCE=ask just build` in an interactive terminal and pick (local path / remote tag / full commit), or set environment variables:

- `THRASH_MACHINE_KRISTAL_SOURCE=local|path|tag|commit` — source type
- `THRASH_MACHINE_KRISTAL_DIR` / `KRISTAL_ROOT` — local path
- `THRASH_MACHINE_KRISTAL_REF` — tag or commit hash
- `THRASH_MACHINE_KRISTAL_REPO` — override the remote repository

### Automatic releases

GitHub checks that the project packages correctly on every push and merge; after merging a release PR, the Windows x64 package, the .love package and the compiled APK are uploaded to the GitHub Release page automatically. Tagged releases publish the compiled APK. Use local `just build-android-wrap` or CI test builds for wrapper APKs.

## Custom Icons (optional)

The build scripts read `assets/icon/` by directory convention, no configuration needed:

- `window_icon.png` — game window icon
- `win/` — Windows exe icon (a set of PNG sizes, or a ready-made `icon.ico`)
- `android/` — launcher icons per density; missing sizes fall back to the nearest

Missing tools (such as `rcedit`) are skipped with a warning and never break the default build.

## Commit Conventions

Write conventional commits (feat/fix drive release-please versions and changelogs):

    feat: add a new Lua battle wave
    fix: fix object events after map transition

## License

Repository-authored Lua source and docs are dual-licensed under MIT ([LICENSE-MIT](LICENSE-MIT)) or Apache-2.0 ([LICENSE-APACHE](LICENSE-APACHE)). Kristal and submodule license boundaries: [THIRD_PARTY.md](THIRD_PARTY.md).

### Android release signing and upgrades

Tagged compiled APK releases require four repository secrets:
`ANDROID_SIGNING_KEYSTORE_BASE64`, `ANDROID_SIGNING_STORE_PASSWORD`,
`ANDROID_SIGNING_KEY_ALIAS`, and `ANDROID_SIGNING_KEY_PASSWORD`. Set the public
repository variable `ANDROID_SIGNING_CERT_SHA256` to the signing certificate's
SHA-256 fingerprint. Each project must use its own persistent keystore; never
reuse the template's signing key in a derived project. Missing configuration or
a certificate mismatch stops the Android release before publication.

Release tags must be `vMAJOR.MINOR.PATCH`. The compiled APK uses
`major * 1000000 + minor * 1000 + patch` as its version code, with minor and patch
at most 999 and the result within `1..2100000000`. CI checks the APK's certificate,
package ID, version code, and version name before uploading it. Pull request
builds retain debug signing and do not access release secrets. Wrapper APKs keep
the official LÖVE shell's package identity and version, so they are for local
experiments and tests; tagged releases publish the compiled APK.

Older APK releases used different temporary signing keys. Android cannot install
a newly signed APK over an installation with another certificate. Export saves
before uninstalling that old installation, then install the new APK and restore
them. Future compiled releases signed with the same persistent key can upgrade
in place. Keep an encrypted offline backup of the keystore, alias, passwords, and
certificate fingerprint; losing the key prevents updates to existing installs.
