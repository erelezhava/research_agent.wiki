# Deep Research

Welcome to the Deep Research project.

This repository provides a local research workflow for Claude Code. It turns a research question into a structured report with evidence, citations, verification notes, and resumable progress.

## Main features

- Quick and Deep research modes
- Terminal workflow through Claude Code
- Optional local browser interface
- Evidence tracking and source citations
- Resumable research runs
- Local citation checking
- Privacy-focused local project storage

## Getting started

### Browser interface

From the repository root, run:

```bash
python3 start.py
```

On Linux or macOS, you can also run:

```bash
bash ui/launch.sh
```

Then open the local address shown in the terminal, usually:

```text
http://127.0.0.1:8765/
```

### Terminal workflow

Open the repository in Claude Code and run:

```text
/research "your research question"
```

You can explicitly choose a mode:

```text
/research mode: quick | "your research question"
```

or:

```text
/research mode: deep | "your research question"
```

## Quick and Deep research

### Quick research

Use Quick mode for:

- Everyday questions
- Simple comparisons
- Initial exploration
- Questions that need a concise answer

### Deep research

Use Deep mode for:

- Technical decisions
- Expensive purchases
- Engineering work
- Questions requiring broader evidence and verification

## Important privacy information

The browser and backend run locally on your computer. Real research uses your signed-in Claude Code account and may fetch web pages.

Research projects are stored locally under:

```text
projects/<project-id>/
```

The project is not an operating-system sandbox. Use a repository copy that does not contain unrelated sensitive files.

## Main documentation

- [Repository README](https://github.com/erelezhava/research_agent/blob/main/README.md)
- [User Guide](https://github.com/erelezhava/research_agent/blob/main/USER_GUIDE.md)
- [Browser Interface Documentation](https://github.com/erelezhava/research_agent/blob/main/ui/README.md)

## Repository structure

- `.claude/` — Claude Code commands and agent instructions
- `server/` — local browser backend
- `ui/` — browser interface
- `runs/` — research run records
- `findings/` — evidence and task findings
- `reports/` — final reports
- `scripts/` — validation tools
- `tests/` — automated tests