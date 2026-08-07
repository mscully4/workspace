# Workspace

Some stuff that makes life easier :)

Personal dotfiles and scripts. Each machine gets its own branch (`remote`, `staging`, etc.) with a shared base on `master`.

## Structure

```
.zshrc              # Shared shell config (symlink to ~/.zshrc)
.zshrc.local        # Machine-specific overrides — gitignored, created per machine
.tmux.conf          # tmux config (symlink to ~/.tmux.conf)
claude/             # Claude Code config (mcp.json) and skills
scripts/            # Utility scripts (AWS, etc.)
secrets/            # API keys as plaintext files — gitignored
vscode/             # VS Code keybindings per platform (linux, mac)
```

## New Machine Setup

1. Clone the repo to `~/workspace`
2. Symlink dotfiles:
   ```sh
   ln -s ~/workspace/.zshrc ~/.zshrc
   ln -s ~/workspace/.tmux.conf ~/.tmux.conf
   ```
3. Create `~/.zshrc.local` with machine-specific tool paths (gcloud, brew, bun, etc.)
4. Populate `~/workspace/secrets/` with API key files

## Branches

| Branch | Machine |
|--------|---------|
| master | Shared base |
| remote | Remote server |
| staging | Staging machine |

## Scripts

All scripts use boto3 and accept `-p <aws-profile>`.

| Script | Description |
|--------|-------------|
| `scripts/cp_to_s3` | Upload a file to S3 |
| `scripts/delete_bucket` | Empty and delete an S3 bucket (supports regex) |
| `scripts/get_s3_object_w_url` | Fetch an S3 object by its web URL |
| `scripts/remove_stale_ecr_image` | Delete ECR images older than 180 days for a task definition |

## Claude Backends

Aliases in `~/.zshrc.local` launch `claude` against a specific model backend
(e.g. DeepSeek via api.deepseek.com). Keep them machine-local — they reference
absolute paths and API keys from `secrets/`.
