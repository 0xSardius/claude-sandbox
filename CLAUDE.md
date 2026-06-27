# CLAUDE.md

Project context for Claude Code when working in this repo.

## What this is

A learning sandbox for the **Claude Code Essentials** course by Andrew Brown (ExamPro).
It exists for working through exercises and experimenting with Claude Code features —
not a production codebase. Favor clarity and learning over polish.

## Structure

- `exercises/` — course exercises, one subfolder per lesson (e.g. `01-first-session/`)
- `projects/` — larger hands-on builds spanning multiple lessons
- `notes/` — course notes, takeaways, cheat-sheets
- `scratch/` — throwaway experiments; nothing here is meant to last

## Conventions

- Keep each exercise/experiment self-contained in its own subfolder.
- Name exercise folders with a zero-padded lesson prefix: `01-`, `02-`, etc.
- New experiments that don't belong to a lesson go in `scratch/`.
- This is Windows + PowerShell; prefer PowerShell-friendly commands.

## Working style

- This is a teaching repo — when relevant, briefly explain the *why* behind a Claude
  Code feature being used, not just the *how*.
- Commit at natural checkpoints with clear, descriptive messages.
- Never commit secrets; `.env` files are gitignored.
