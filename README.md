# RustDesk hide_cm revert — SYNTRIX update toolkit

**An automatic update and patch toolkit that restores RustDesk's hide Connection Manager (hide_cm) behavior and
builds the SYNTRIX edition for Windows x64. Maintained by michele-tn.**

RustDesk removed the option to keep the Connection Manager hidden during remote sessions
([background](https://x.com/rustdesk/status/1696509868818174390)). This toolkit restores it on top of any new RustDesk
release: it rebases a public patch onto the official source, provisions the toolchain, runs regression tests and
produces a verified portable executable.

[Overview](https://michele-tn.github.io/RustDesk-hide_cm-revert/) ·
[Field guide](https://michele-tn.github.io/RustDesk-hide_cm-revert/hide-cm-guide-en.html) ·
[Download the toolkit](https://github.com/michele-tn/RustDesk-hide_cm-revert/releases/latest) ·
[SYNTRIX builds](https://github.com/michele-tn/SYNTRIX-Remote-Desktop/releases/latest)

## Current state

| | |
| --- | --- |
| Toolkit release | `toolkit-20261209`, 9 December 2026 |
| Patch baseline | RustDesk 1.5.5, commit [`c8fcee54`](https://github.com/rustdesk/rustdesk/commit/c8fcee54fa301850cbe22190e0c2dc38ba4f67bf) |
| Validation | Automatic update to 1.5.5 in 41 minutes (90 for a cold build); hide_cm regression tests, payload verification and a manual test over a real remote connection passed |
| Requirements | Windows 10/11 x64; build tools are provisioned automatically |

## What the patch changes

- **hide_cm restored.** For eligible authorized sessions, the Connection Manager is not shown or focused
  automatically; the full manager opens on local request from the tray. Authorization requirements stay in force.
- **No session overlay.** The compact session indicator of earlier versions is removed.
- **Controller actions hidden by default.** View camera, Terminal and TCP tunneling (including RDP) are hidden in the
  session toolbar and in the connection menus; six separate options in *Settings > General > Other* show each action
  again. Based on the options introduced in [rustdesk/rustdesk#17442](https://github.com/rustdesk/rustdesk/pull/17442).
- **Branding and attribution.** SYNTRIX icons and name; modifications credited to michele-tn in the About page and in
  the executable's version information.

## Quick start

1. Download `SYNTRIX-Auto-Update-Fix.zip` from the latest release, check it against its `.sha256` file and extract it.
2. Double-click **`Update-SYNTRIX.cmd`**.

That is all. The script checks for a newer stable RustDesk release, downloads it, applies every SYNTRIX patch (hide_cm
fixes and hidden-by-default actions), builds and verifies the executable, and stores it in the `output\` folder. It
ends with a plain summary:

| Result | Meaning |
| --- | --- |
| **NEW VERSION READY** | The new EXE is shown in Explorer. Test it with a real remote connection before using it. |
| **ALREADY UP TO DATE** | The newest release is already built; nothing to do (takes a few seconds). |
| **UPDATE STOPPED** | Nothing was changed; the message says why and what to do (see below). |

The first run builds the current release and takes longer, because the toolchain is installed (Visual Studio Build
Tools, Rust, Flutter; administrator rights or a restart may be required). Options are passed through, for example
`Update-SYNTRIX.cmd -AcceptCmSites` or `Update-SYNTRIX.cmd -Force`. No RustDesk installation, service or tray icon is
modified.

Advanced use: `.\Update-Syntrix.ps1 -Plan` only shows the newest release; `.\Update-Syntrix.ps1 -Channel stable -Rebase`
runs the update without the summary; `python update_syntrix.py` (Python 3.11+) is the underlying entry point.

## How an update works

1. **Select.** Finds the newest upstream release (stable by default; prereleases and nightly builds are mapped to their
   exact CI source commits).
2. **Rebase.** Moves `syntrix.patch` to the new release with a three-way merge and overlays the icons from `branding/`.
   Conflicts where one side changed only comments or whitespace are resolved automatically.
3. **Bridge.** Uses verified Flutter bridge bindings, from the release commit or from a later commit with identical
   code-generation inputs.
4. **Check.** Refuses to build if the michele-tn attribution or the hidden-by-default options are missing, or if
   upstream added new code paths able to show the Connection Manager.
5. **Build and verify.** Provisions the toolchain, runs the hide_cm regression tests, builds the EXE and ZIP, verifies
   the payload and rewrites `profile.json` for the next update.

The update stops instead of guessing on a code conflict, a missing verified bridge or new Connection Manager paths.
After reviewing new paths, rerun with `-AcceptCmSites`.

### Performance

- Compiled Rust dependencies are cached in `%LOCALAPPDATA%\SyntrixUpdater\cargo-target` and reset when the Rust
  version changes (`-NoBuildCache` disables the cache).
- The Flutter app and the virtual display driver build in parallel with the Rust library.
- `pack_portable.py` compresses the portable payload in parallel and reuses unchanged files, with byte-identical output.

## Contents

| File | Purpose |
| --- | --- |
| `Update-SYNTRIX.cmd`, `Run-Update.ps1` | One-click update with a plain summary |
| `Update-Syntrix.ps1`, `update_syntrix.py` | Update engine: release selection, rebase, checks, orchestration |
| `Build-Syntrix.ps1`, `Prepare-Toolchain.ps1` | Toolchain provisioning and build |
| `verify_artifacts.py`, `pack_portable.py` | Artifact verification and fast portable packaging |
| `syntrix.patch`, `profile.json`, `bridge-baseline.zip` | SYNTRIX patch, baseline profile and verified bridge bindings |
| `branding/` | SYNTRIX icons |
| `index.html`, `hide-cm-guide-en.html` | Overview and field guide (GitHub Pages) |

## Validation history

- **9 December 2026:** automatic update to RustDesk 1.5.5. The only patch conflict (a comment-only change) was resolved
  automatically; regression tests and payload verification passed; 41 minutes. The same update also completed on a
  clean GitHub Actions runner.
- **7 December 2026:** the automatic rebase from 1.5.3 to 1.5.4 reproduced the manually verified source tree exactly.

**9 December 2026:** SYNTRIX 1.5.5 passed a manual test over a real remote connection.

## License

The toolkit scripts are distributed under the GNU General Public License v3.0 ([LICENSE](LICENSE)). The patch applies to RustDesk, which is
licensed under the GNU Affero General Public License v3.0; see [LICENCE-RustDesk](LICENCE-RustDesk). This project is
not affiliated with or endorsed by the RustDesk project.
