<h1 align="center">Elyvo Atlas</h1>

<p align="center">
  Notes, links and research in one desktop app - on top of an ordinary folder of Markdown files.<br>
  For Windows, macOS and Linux.
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="https://github.com/pdasilem/elyvo-atlas/releases">All releases</a>
</p>

<p align="center">
  <a href="https://github.com/pdasilem/elyvo-atlas/releases/latest"><img src="https://img.shields.io/github/v/release/pdasilem/elyvo-atlas?style=flat-square&label=Release&color=1471eb" alt="Latest release"></a>
</p>

---

## Why Atlas

- **Your files, your folder.** Plain Markdown on your disk, no lock-in, an Obsidian vault imports as it is.
- **Made for working with AI.** A built-in MCP server for Claude Code, Codex CLI and Gemini CLI, and a direct link with [Elyvo Assist](https://github.com/pdasilem/elyvo-assist): your notes and code become the context of its answers.
- **Local by default.** Search, queries, semantic search and dictation run on your computer.
- **Notes that stay tidy.** A fixed set of note properties with rules, repaired on import and checked for every writer, including AI agents.
- **Nothing gets lost.** Versions of every note, undo of a single version, a trash, and merging of outside edits.
- **Mind maps, queries and a graph** on the same notes, without plugins.

## A folder, not a database

A vault in Atlas is just a folder. Every note is a `.md` file in it, every image or attachment is a file next to it, and nothing is locked into an Atlas-only format. Back the folder up however you like, put it under version control, or open it in another editor tomorrow. The search index, note history and settings live apart from your notes, in a hidden `.atlas` folder and the app data directory.

Coming from Obsidian? Import a vault as it is - notes, attachments, links and mind maps come along. The core of Atlas - files, index, search, queries, history and sync - is written in Rust.

## What Atlas does

### Your workspace comes back

Close Atlas in the middle of three notes and it reopens with the same tabs, the same scroll position and the caret where you left it, per vault. Make any note the home page of a vault and fill it with live queries to get a dashboard of what matters now.

### An editor that shows the result as you type

Headings, lists, task boxes, tables, callouts, Mermaid diagrams, formulas, images, video and audio are drawn in place while you write; the Markdown behind them comes back the moment you step into it. Type `/` for a block menu, `[[` to link another note, and press one button to tidy up a code block. A note can switch to a mind map view, and templates with date placeholders give you a meeting, task or daily page in one click.

### Properties with rules

Notes carry a short, fixed set of properties - title, dates with a time zone, due date, tags, aliases, status, priority, author, source and notes - and every value has to fit its rule. Imported notes are cleaned up on the way in, and a note that another program left in a broken state is flagged instead of silently skewing your search and queries.

### Search and queries

Results appear on each keystroke, with the matching passage shown, from a local full-text index that follows changes made in any editor. Quotes, minus signs and `#` narrow a search to a phrase, an exclusion or headings. For lists that update themselves, drop a `LIST`, `TABLE` or `TASK` query into a note and filter, sort and group by properties, tags, links and dates.

### Graph and connections

The graph draws every note and every link between them; zoom in on a cluster, light up the neighbours of one note, or limit it to a period of time. Beside the editor, a panel lists who links to the current note, where it links to, its outline, and notes that are related to it by shared words or shared neighbours even when no link exists yet.

### Nothing is lost

Atlas saves versions of each note as you work. Step through them with the changes highlighted, bring one back, undo just one version's edits while keeping everything written after it, or name a version you want to find again. Deleted notes wait in the trash. If another program changes a note you are editing, its changes are merged with yours.

### Speak instead of typing

Dictation writes Russian or English speech into the note you choose. Recognition runs on local models; your voice never leaves the computer.

### Work with AI agents

A built-in MCP server opens your vault to Claude Code, Codex CLI, Gemini CLI and Elyvo Assist: they can search and read it, and edit it only if you allow that. Whatever an agent writes is checked against the same property rules.

### Elyvo Sync

Keep a vault in step across your devices with an Elyvo Sync subscription. The vault is stored in S3 storage (Cloudflare R2) and stays private: notes and attachments are encrypted on your device before they are uploaded, so the storage and the Elyvo server only ever hold encrypted data and cannot read it.

## Works with Elyvo Assist

[Elyvo Assist](https://github.com/pdasilem/elyvo-assist) is a desktop AI assistant for meetings, research and brainstorming that runs as an overlay above any window. With Atlas running on the same computer, Assist answers with your knowledge in mind:

- the notes and documents of the current project's folder in your vault, session notes included;
- the code base you attach to a project folder;
- semantic search by meaning on a model that runs on your computer, in addition to search by words.

Atlas finds the relevant fragments locally and hands them to Assist; your vault is not stored on Elyvo servers. Get Elyvo Assist from its [releases page](https://github.com/pdasilem/elyvo-assist/releases).

## Install

Download the latest version from the [releases page](https://github.com/pdasilem/elyvo-atlas/releases/latest).

**Windows**

Download `elyvo-atlas-<version>-windows-x64-setup.exe` and run it.

**macOS (Apple Silicon)**

```bash
curl -fsSL https://github.com/pdasilem/elyvo-atlas/releases/latest/download/install-macos.sh | bash
```

**Arch Linux / Manjaro**

```bash
curl -fsSL https://github.com/pdasilem/elyvo-atlas/releases/latest/download/install.sh -o install.sh
bash install.sh
```

**Debian / Ubuntu**

Download `elyvo-atlas-<version>-linux-x86_64.deb` and install it:

```bash
sudo apt install ./elyvo-atlas-<version>-linux-x86_64.deb
```

## Acknowledgements

Uses RustingStrata by Vasyl Trefilov.
