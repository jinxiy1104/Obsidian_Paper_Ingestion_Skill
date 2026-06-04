# Obsidian Paper Ingestion Skill

[English](README.md) | [中文](README.zh-CN.md)

Turn academic PDFs into structured Obsidian notes. Designed for researchers who use Obsidian to manage academic papers and research notes.

Features:

- PDF ingestion
- Metadata extraction
- Automatic PDF renaming
- Obsidian note generation
- Research tag generation
- Concept note support
- English and Chinese note generation

An agent-readable skill for turning academic PDFs into structured Obsidian notes.

This repository contains a lightweight workflow specification, not an app or a background service. When used by an AI coding agent with file-system access, it can scan a paper-reading vault, process PDFs from an Inbox, move them into a stable PDF library, and create Markdown notes that are ready to use in Obsidian.

## What It Does

The skill manages a simple Obsidian vault layout:

```text
PaperReading/
├── Inbox/
├── PDFs/
├── Papers/
├── Concepts/
└── Ideas/
```

For each PDF, the agent should:

- read the paper and extract metadata such as title, authors, year, venue, and arXiv ID;
- generate a readable filename from the paper title;
- move the PDF from `Inbox/` to `PDFs/`;
- create a Markdown paper note in `Papers/`;
- link the note back to the PDF with an Obsidian wikilink;
- add broad reusable research tags;
- summarize the paper in English or Chinese, depending on the user request;
- avoid duplicate notes and duplicate PDFs.

The skill can also create or update concept notes under `Concepts/`, but only when explicitly requested. It does not automatically maintain concept notes, generate ideas, run background watchers, build a vector database, or implement RAG.

`Ideas/` is intentionally left untouched for the user's own notes.

## Language Support

Paper notes can be generated in English or Chinese. The output language is selected by the user's prompt:

- Use English when the user asks for English notes or writes the request in English without specifying another language.
- Use Chinese when the user asks for Chinese notes, uses `中文`, or explicitly asks for Chinese output.

The repository documentation is also available in two files:

- `README.md` for English
- `README.zh-CN.md` for Chinese

## Repository Contents

```text
paper-reading/
├── SKILL.md
└── references/
    ├── obsidian-paper-template-en.md
    ├── obsidian-paper-template-zh.md
    └── concept-note-template.md
```

- `paper-reading/SKILL.md` is the canonical workflow instruction.
- `references/obsidian-paper-template-en.md` is the English paper-note template.
- `references/obsidian-paper-template-zh.md` is the Chinese paper-note template.
- `references/concept-note-template.md` is the concept-note template.

## Installation

### Codex

Clone this repository, then copy the `paper-reading` folder into your Codex skills directory.

On macOS or Linux:

```bash
mkdir -p ~/.codex/skills
cp -R paper-reading ~/.codex/skills/paper-reading
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills"
Copy-Item ".\paper-reading" "$env:USERPROFILE\.codex\skills\paper-reading" -Recurse -Force
```

Restart Codex after installation so the new skill can be discovered.

### Other AI Agents

This repository is intentionally agent-agnostic. Any agent that can read instructions from a Markdown file and safely operate on local files can use the workflow.

To adapt it:

1. Copy or import `paper-reading/SKILL.md` into the agent's custom instruction, project rule, or skill mechanism.
2. Keep the `references/` folder available to the agent.
3. Run the agent from the root of your Obsidian paper-reading vault, or tell it the absolute path to the vault.
4. Grant file-system access only to the vault directory.

Avoid maintaining separate copies of the workflow for different agents unless the target agent requires a different wrapper format. The source of truth should stay in `paper-reading/SKILL.md`.

## Usage

Create the vault folders:

```text
Inbox/
PDFs/
Papers/
Concepts/
Ideas/
```

Put new PDFs into `Inbox/`, then ask your agent to process them. Example prompts:

```text
Process my paper inbox.
```

```text
Read the PDF in Inbox and create an English Obsidian paper note.
```

```text
用中文读 Inbox 里的论文，并生成 Obsidian 笔记。
```

For concept synthesis:

```text
Create a concept note for Self Distillation based on my paper notes.
```

```text
整理 Self Distillation 这个 concept。
```

## Output Format

Paper notes include YAML frontmatter:

```yaml
---
title:
authors:
year:
venue:
arxiv_id:
pdf_path:
tags:
---
```

The note body follows a fixed structure so papers remain easy to scan and compare across the vault.

## Design Principles

- Keep the workflow simple and reviewable.
- Use readable paper titles as filenames.
- Preserve Obsidian compatibility through Markdown and wikilinks.
- Do not invent missing paper metadata or unsupported claims.
- Keep `Concepts/` manual-request only.
- Never modify `Ideas/`.
- Avoid hidden services, background automation, or external databases.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
