# forgeGit

Universal Git bootstrap kit for Windows.

> **Ãƒâ€šÃ‚Â¿Vas a trabajar con IA (ChatGPT, DeepSeek, Claude, Gemini, Cursor)?**
> Lee primero [WORKFLOW.md](WORKFLOW.md) para entender las reglas de
> trabajo, el formato quirÃƒÆ’Ã‚Âºrgico de instrucciones, y los comandos de
> rescate.

## What it is

forgeGit is a small toolkit that eliminates the repetitive setup work
of starting a new Git project. Instead of manually copying `.gitignore`,
creating a README, making the first commit, and tagging a version,
you run one command and the project is ready.

Born from a real annoyance: copying the same 6 files into every new
project, over and over, for years.

## What it does

Running `forge` in an empty folder:

- Initializes a Git repository
- Sets `main` as default branch
- Creates a universal `.gitignore` (covers Node, Python, Rust, Go)
- Generates an adaptive `README.md`
- Creates initial commit + tag `v1.0.0`
- Generates 8 helper commands in `.forge/commands/`

## The 8 helpers

| File | Purpose |
|------|---------|
| `save.cmd` | Commit changes locally |
| `push.cmd` | Push to GitHub |
| `snapshots.cmd` | Create/restore full project snapshots |
| `historial.cmd` | View recent commits |
| `auditar.cmd` | Generate diff reports (for AI review) |
| `abrir.cmd` | Open project in VS Code |
| `serve.cmd` | Dev server (auto-detect stack) |
| `init.cmd` | Re-bootstrap (idempotent) |

## Install

### Option A - npm (recommended)

```cmd
npm install -g forgegit
```

### Option B - GitHub Release

Download the ZIP from:
https://github.com/vloitz/forgeGit/releases/latest

Extract anywhere. Run `tools\install.cmd` once.

## Usage

```cmd
cd any\project\folder
forge
```

The folder becomes a fully configured Git repository with helpers.

## Global commands

```cmd
forge           Bootstrap current directory
forge update    Sync .forge/ from kit
forge version   Show version
forge help      Show help
```

## Philosophy

- **Idempotent**: safe to run multiple times, never overwrites user files
- **Modular**: templates live in .tpl files, separated from logic
- **Portable**: works in any Windows folder, any project type
- **Configurable**: edit `config.cmd`, not the logic
- **Self-documenting**: generates colored terminal output
- **Batteries included**: snapshots, audit reports, tests

## Structure

```
forgeGit/
ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ forge.cmd             Menu + CLI (unico .cmd visible)
ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ .forge/               Infraestructura oculta
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ init.cmd          Bootstrap (17 pasos)
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ config.cmd        Configuration values
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ lib/              Internal modules
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ templates/        Source templates (.tpl)
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ commands/         8 helpers generados
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬ÂÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ serve-static.js   Servidor Node
ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ MANUAL.md             Full user manual
ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ WORKFLOW.md           AI workflow rules
ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ README.md             This file
ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ tools/                Author tools
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ install.cmd       Install forge globally
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ uninstall.cmd     Uninstall forge
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ restore.cmd       Restore PATH from backup
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ pack.cmd          Build clean distribution
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ…â€œÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ release.cmd       Build ZIP + open GitHub
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬Å¡   ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬ÂÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ bin/forge.cmd     Global command
ÃƒÂ¢Ã¢â‚¬ÂÃ¢â‚¬ÂÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ÃƒÂ¢Ã¢â‚¬ÂÃ¢â€šÂ¬ tests/                Automated tests (16/16)
```

## Requirements

- Windows 10 or 11
- Node.js 18+
- Git 2.30+
- VS Code CLI (optional, for `abrir.cmd`)

## Status

- Version: 1.5.12
- Published: npm + GitHub Release
- Tests: 16/16 passing
- Platform: Windows only (Linux/Mac planned as Node.js CLI)

## Roadmap

See [FUTURE.md](FUTURE.md) for the plan to convert this into a
cross-platform Node.js CLI (zero friction, no .cmd files in projects).

## Links

- Repository: https://github.com/vloitz/forgeGit
- npm: https://www.npmjs.com/package/forgegit
- Releases: https://github.com/vloitz/forgeGit/releases
- Manual: [MANUAL.md](MANUAL.md)

## License

MIT
```