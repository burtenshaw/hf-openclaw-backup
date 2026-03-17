# hf-openclaw-backup 🔧

An `hf` CLI extension to backup and restore [OpenClaw](https://github.com/openclaw/openclaw) agent workspaces to [HF Buckets](https://huggingface.co/docs/huggingface_hub/guides/buckets).

## Why Buckets?

- **No git overhead** — Buckets are S3-like object storage, not git repos. Fast sync, no history bloat.
- **Content-addressable dedup** — Only changed files are uploaded.
- **Private by default** — Your agent's memory, soul, and tools stay private.
- **Bidirectional sync** — Push to backup, pull to restore on any machine.

## Install

```bash
hf extensions install hf-openclaw-backup
```

## Quick Start

```bash
# 1. Initialize (creates a private bucket)
hf openclaw-backup init

# 2. Backup your workspace
hf openclaw-backup push

# 3. Restore on another machine
hf openclaw-backup pull
```

## Commands

| Command | Description |
|---------|-------------|
| `init [--bucket NAME]` | Create a private bucket and save config |
| `push [--delete] [--dry-run]` | Sync workspace → bucket |
| `pull [--delete] [--dry-run]` | Sync bucket → workspace |
| `status` | Show bucket info and pending changes |
| `config` | Show current configuration |

## What Gets Synced

Everything in `~/.openclaw/workspace/` **except**:

- `.env`, `.env.*` — environment files with secrets
- `*.secret`, `*.key`, `*.pem` — credential files
- `.git/`, `node_modules/`, `__pycache__/` — build artifacts

Add a `.backupignore` file in your workspace for custom exclusions (gitignore format).

## Configuration

Config lives at `~/.openclaw/backup.conf`. Override with environment variables:

```bash
export OPENCLAW_WORKSPACE="~/my-workspace"  # Custom workspace path
export OPENCLAW_BUCKET="myorg/dave"         # Custom bucket name
```

## How It Works

Uses `hf sync` (HF Buckets) under the hood:

```
~/.openclaw/workspace/          ←→    hf://buckets/username/openclaw-workspace
├── SOUL.md                            ├── SOUL.md
├── IDENTITY.md                        ├── IDENTITY.md
├── MEMORY.md                          ├── MEMORY.md
├── USER.md                            ├── USER.md
├── TOOLS.md                           ├── TOOLS.md
├── memory/                            ├── memory/
│   ├── 2026-03-16.md                  │   ├── 2026-03-16.md
│   └── 2026-03-17.md                  │   └── 2026-03-17.md
└── ...                                └── ...
```

## License

Apache-2.0
