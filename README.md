<div align="center">

# CleanMyMac CLI

**Clean, analyze, and optimize your Mac from the terminal.**

</div>

<p align="center">
  <img
    width="2172"
    alt="CleanMyMac CLI showing cleanup, disk analysis, and optimization workflows"
    src="https://github.com/user-attachments/assets/d31aa939-cd1e-419c-ba42-d92a49522104"
  />
</p>
<p align="center">
  <em>🩷 Built and used daily by the CleanMyMac team on our own Macs. Every screenshot in this README comes from a real terminal session🩷</em>
</p>



> Developer storage builds up across Docker, Xcode, package managers, project folders, and AI tools. CleanMyMac CLI brings those leftovers into one place, shows what can be removed, and leaves the final decision to you.

> 💡CleanMyMac CLI is currently in public beta. Commands and behavior may evolve as we improve the experience.

## Features

- **Developer Cleanup**: Clears caches, build artifacts, and system junk across common developer tools (see [Commands](#commands))
- **Artifact Purging**: Removes old build artifacts using age-based selection
- **Disk Analysis**: Reports on disk usage to show what is consuming storage
- **Interactive Review**: Prompts for confirmation before deletion; protected system locations; cleanup logic shared with CleanMyMac
- **Terminal-Based**: Scriptable commands intended for command-line workflows
- **Privacy Controls**: No source code or personal files are uploaded; analytics can be disabled via configuration
- **Optimization**: Runs quick performance tasks from the command line

## Requirements

- macOS 11 or later
- [Homebrew](https://brew.sh)

## Installation


Install it with Homebrew:

```bash
brew install --cask macpaw/taps/cleanmymac-cli
```

Verify that the installation was successful:

```bash
cleanmymac --version
```

View all available commands and options:

```bash
cleanmymac --help
```

## Quick Start

> CleanMyMac CLI scans first and lets you review detected items before anything is removed.

### Clean developer junk

Scan for developer caches, build leftovers, package-manager files, and other removable junk:

```bash
cleanmymac clean
```

Review the results and select what you want to remove.

### Purge project artifacts

Find removable artifacts across your common project folders:

```bash
cleanmymac purge
```

You can also scan a specific directory:

```bash
cleanmymac purge ~/Projects
```

Artifacts are grouped by project so you can review them before cleanup.

### Analyze disk usage

Open an interactive disk usage explorer:

```bash
cleanmymac analyze
```

Or analyze a specific directory:

```bash
cleanmymac analyze ~/Projects
```

`analyze` is read-only and does not remove files.

> 💡 Not sure where to begin? Start with `cleanmymac analyze` to understand what is consuming your storage.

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


> Artifacts older than seven days are preselected. Newer artifacts remain visible but are left unchecked for manual review.

</details>

## Safety

CleanMyMac CLI is designed to avoid destructive cleanup actions. By default, every command shows what it will remove and asks for confirmation before deleting. Safety features include:

- Interactive review before deletion (clean, purge)
- Protected system locations are excluded from cleanup.
- An ignore list to permanently protect specific paths from `clean`, `purge`, and `analyze` (`cleanmymac ignore add <path>`)
- During `purge`, only artifacts older than seven days are preselected.
- `analyze` is read-only and never removes files.
- Cleanup detection is based on logic shared with CleanMyMac.

Add a path to the ignore list:

```bash
cleanmymac ignore add ~/Projects/important-project
```

Review ignored paths:

```bash
cleanmymac ignore list
```

> ⚠️ The `--force` flag skips the confirmation prompt and deletes detected items immediately. Use it only when you understand exactly what the command will remove.

## Beta

CleanMyMac CLI is currently an experimental developer preview focused on terminal-first cleanup workflows.


## Prefer a visual interface?

[CleanMyMac Desktop](https://cleanmymac.com) provides broader whole-Mac cleanup, application management, malware protection, and performance tools through a visual review interface.

CleanMyMac CLI is focused on terminal-first developer cleanup and is not intended to replace the desktop app.

## Feedback & Support

We'd love to hear from you. For bugs and feature requests, open an issue on the [issue tracker](https://github.com/macpaw/cleanmymac-cli/issues).

For other questions, contact [MacPaw Support](https://support.macpaw.com).



## License

CleanMyMac CLI is proprietary software owned by MacPaw Way Ltd.

© 2026 MacPaw Way Ltd. All rights reserved.

The use of this software is subject to the terms and conditions set forth in the End User License Agreement [LICENSE](LICENSE) attached to this repository and [Privacy Policy](https://macpaw.com/legal/cleanmymac-privacy-policy) available at https://macpaw.com/legal/cleanmymac-privacy-policy. 

By using this software, you agree to be bound by the terms of that license and the Privacy Policy.
