# CleanMyMac CLI

Terminal-first cleanup tool for developers on macOS.

Clean Docker artifacts, Xcode caches, build outputs, package manager junk, and other developer clutter without leaving the Terminal.

## Key Features

- **Developer Cleanup**: Clears caches, build artifacts, and system junk across common developer tools (see [Commands](#commands))
- **Artifact Purging**: Removes old build artifacts using age-based selection
- **Disk Analysis**: Reports on disk usage to show what is consuming storage
- **Interactive Review**: Prompts for confirmation before deletion; protected system locations; cleanup logic shared with CleanMyMac
- **Terminal-Based**: Scriptable commands intended for command-line workflows
- **Privacy Controls**: No source code or personal files are uploaded; analytics can be disabled via configuration
- **Optimization**: Runs quick performance tasks from the command line

## Requirements

- macOS 11 or later

## Installation

```bash
brew install --cask macpaw/taps/cleanmymac-cli
```

## Quick Start

Clean developer junk:

```bash
cleanmymac clean
```

Purge project artifacts:

```bash
cleanmymac purge
```

Analyze disk usage:

```bash
cleanmymac analyze
```

## Commands

| Command | Description |
|---|---|
| `clean` | Runs all clean categories at once: system junk, dev-tools junk, and trash |
| `clean dev-tools` | Clears cached packages and build files left by developer tools: Homebrew, npm, Yarn, pnpm, pip, Cargo, Go, CocoaPods, Docker, VS Code, JetBrains, Maven, Gradle, Poetry, uv, Bun, Deno, and mise |
| `clean junk` | Clears user logs, Xcode DerivedData, Device Support, Module Cache, Documentation Cache, and other Xcode-related junk |
| `clean trash` | Empties the system trash and mounted-volume trash bins |
| `clean --force` | Deletes immediately, skipping the confirmation prompt |
| `purge` | Scans developer folders (`~/Projects`, `~/Code`, `~/dev`, `~/GitHub`, `~/Workspace`) and lists removable build artifacts grouped by project for review. Detects `node_modules`, `.next`, `.turbo`, `target`, `.build`, `.venv`, `venv`, `pycache`, `Pods`, `DerivedData`, `vendor`, and `cmake-build-*`. Artifacts older than 7 days are preselected; newer ones are shown unchecked |
| `purge <path>` | Scans a specific folder for removable project artifacts |
| `analyze` | Opens an interactive disk usage explorer |
| `analyze <path>` | Explores disk usage within a specific folder |
| `optimize` | Frees RAM and purgeable disk space in one command |
| `optimize ram` | Releases inactive memory (no sudo required) |
| `optimize purgeable` | Clears space macOS has marked as purgeable but not yet released |
| `config` | Opens CLI settings, including the analytics toggle |
| `ignore add <path>` | Adds a path to the ignore list so it never appears in `clean`, `purge`, or `analyze` results |

## Safety

CleanMyMac CLI is designed to avoid destructive cleanup actions. By default, every command shows what it will remove and asks for confirmation before deleting. Safety features include:

- Interactive review before deletion (the default for all commands)
- An ignore list to permanently protect specific paths from `clean`, `purge`, and `analyze` (`cleanmymac ignore add <path>`)
- Protected system locations
- Age-based artifact selection — only items older than 7 days are preselected during purge
- Cleanup logic shared with CleanMyMac

The `--force` flag skips the confirmation prompt and deletes immediately. Use it with care.

## Privacy

Disable analytics:

```bash
cleanmymac config
```

No project source code or personal files are uploaded.

## Beta

CleanMyMac CLI is currently an experimental developer preview focused on terminal-first cleanup workflows.

## Feedback & Support

We'd love to hear from you. For bugs and feature requests, open an issue on the [issue tracker](https://github.com/macpaw/cleanmymac-cli/issues).

For other questions, contact [MacPaw Support](https://support.macpaw.com).

## License

CleanMyMac CLI is proprietary software owned by MacPaw Way Ltd.
© 2026 MacPaw Way Ltd. All rights reserved.
The use of this software is subject to the terms and conditions set forth in the End User License Agreement [LICENSE](LICENSE) attached to this repository and [Privacy Policy](https://macpaw.com/legal/cleanmymac-privacy-policy) available at https://macpaw.com/legal/cleanmymac-privacy-policy. By using this software, you agree to be bound by the terms of that license and the Privacy Policy.
