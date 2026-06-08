# Workspace — Claude Context

This is a personal dotfiles and tooling repo. It is not a software project — there is no build system, test suite, or CI.

## What lives here

- **Dotfiles**: `.zshrc` (shared), `.tmux.conf` — symlinked from `~`
- **Machine-local overrides**: `~/.zshrc.local` — gitignored, not in the repo
- **Secrets**: `~/workspace/secrets/*.txt` — gitignored plaintext API key files
- **AWS utility scripts**: `scripts/` — Python, use boto3, accept `-p <profile>`
- **Claude backend wrappers**: `bin/` — shell scripts that set env vars and exec `claude`
- **VS Code keybindings**: `vscode/linux/` and `vscode/mac/`

## Conventions

- Secrets are never committed. They live in `secrets/` (gitignored) and are read at shell startup via `$(tr -d '\n' < ~/workspace/secrets/<name>.txt)`.
- Machine-specific shell config (tool paths, etc.) goes in `~/.zshrc.local`, not in `.zshrc`.
- `master` branch holds the shared base. Machine branches (`remote`, `staging`) diverge only for machine-specific files.
- `skills/` is gitignored — skills live in a separate repo and are symlinked to `~/.claude/skills`.
