# gist-cli

A simple, zero-dependency bash script to create and update GitHub Gists from the command line.

**Key feature:** Automatically remembers which Gist each file belongs to. Upload once → create. Upload again → auto-update the same Gist. No more duplicates.

## Quick Start

```bash
# Install
curl -fsSL https://raw.githubusercontent.com/polarbear-Yang/gist-cli/main/gist -o ~/.local/bin/gist
chmod +x ~/.local/bin/gist

# First run — configure your GitHub PAT (needs 'gist' scope)
gist --setup

# Upload a file
gist notes.md
```

## Features

| Command | Description |
|---|---|
| `gist <file>` | Create or auto-update a Gist |
| `gist <file> --public` | Create a public Gist |
| `gist <file> --new` | Force create a new Gist (skip auto-update) |
| `gist <f1> <f2> ...` | Multiple files in one Gist |
| `gist --update <id> <file>` | Update a specific Gist by ID |
| `gist --list` | List your recent Gists |
| `gist --delete <id>` | Delete a Gist |
| `gist --setup` | Configure / update your GitHub PAT |

## How Auto-Update Works

```
$ gist notes.md
⏳ 创建中...
✅ Gist 创建成功！（私有）
🔗 https://gist.github.com/you/abc123
📎 ID: abc123

# Edit notes.md, then upload again:
$ gist notes.md
📎 检测到 "notes.md" 已有 Gist（abc123），自动更新...
⏳ 更新中...
✅ Gist 更新成功！
🔗 https://gist.github.com/you/abc123
```

The mapping (`filename=gist_id`) is stored in `~/.secrets/gist_map`. Use `--new` to bypass and force-create a fresh Gist.

## Requirements

- **bash** 4+
- **curl**
- **jq**
- A GitHub **Personal Access Token** with `gist` scope
  → Generate at https://github.com/settings/tokens/new

## Security

- Your PAT is stored in `~/.secrets/github_pat` with permissions `600` (owner read/write only)
- The `~/.secrets/` directory is created with permissions `700`
- No secrets are ever logged or echoed

## Available Languages

| File | Language |
|---|---|
| [`gist`](gist) | 中文 (Chinese) |
| [`gist-en`](gist-en) | English |

Both versions are functionally identical. Pick whichever you prefer, or rename it:

```bash
cp gist-en ~/.local/bin/gist
```

## Install

### Option 1: curl (recommended)

```bash
mkdir -p ~/.local/bin

# Chinese version
curl -fsSL https://raw.githubusercontent.com/polarbear-Yang/gist-cli/main/gist -o ~/.local/bin/gist

# Or English version
curl -fsSL https://raw.githubusercontent.com/polarbear-Yang/gist-cli/main/gist-en -o ~/.local/bin/gist

chmod +x ~/.local/bin/gist
```

Make sure `~/.local/bin` is in your `PATH`:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Option 2: git clone

```bash
git clone https://github.com/polarbear-Yang/gist-cli.git
cd gist-cli
cp gist ~/.local/bin/gist    # or gist-en
chmod +x ~/.local/bin/gist
```

## License

MIT
