# Mote Skill

Claude Code skill for [Mote](https://github.com/marcelvict/mote-releases) — a floating markdown editor for macOS.

## Install

```bash
npx skills add marcelvict/mote
```

## What it does

Teaches Claude to read, write, and manage your Mote notes directly from any Claude Code session.

- **Read the active note** — see what's open in Mote right now
- **Write to the active note** — Mote live-reloads automatically
- **Create new notes** — appear in the note switcher (Cmd+O)
- **Open any file in Mote** — via the `mote://open?path=...` URL scheme

## Usage

Once installed, just mention "mote" in any Claude Code conversation:

- "add this to mote"
- "what's in my current mote note?"
- "create a mote note summarizing this"
- "open that file in mote"

## Requirements

- [Mote](https://github.com/marcelvict/mote-releases) — macOS 26+
- Claude Code
