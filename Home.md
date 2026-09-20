# Deep Research

Welcome to the Deep Research project.

This repository provides a local research workflow for Claude Code. It turns a research question into a structured report with evidence, citations, verification notes, and resumable progress.

## Main features

- Quick and Deep research modes
- Terminal workflow through Claude Code
- Optional local browser interface
- Evidence tracking and source citations
- Resumable research runs
- Bounded continuation after an exhausted research budget
- Explicit handling of diminishing returns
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

The browser interface lets you:

1. Enter a research question.
2. Answer optional follow-up questions.
3. Choose Quick or Deep research.
4. Edit the generated research prompt.
5. Review and approve the research brief.
6. Start and monitor the research run.
7. Read the resulting report and citations.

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

If no mode is specified, the terminal workflow defaults to Deep research.

## Quick and Deep research

### Quick research

Use Quick mode for:

- Everyday questions
- Simple comparisons
- Initial exploration
- Questions that need a concise answer

Quick mode uses lower research and verification limits and produces a proportionately shorter report.

### Deep research

Use Deep mode for:

- Technical decisions
- Expensive purchases
- Engineering work
- Questions requiring broader evidence and verification

Deep mode allows more collection, verification, and follow-up work than Quick mode.

Neither mode guarantees complete coverage of every possible source. The report records remaining uncertainty and limitations instead of presenting unsupported conclusions as certain.

## Research continuation and stopping rules

Research budgets are bounded. When a run reaches its planned budget, the workflow distinguishes between two situations:

### Material uncertainty remains

If important checks remain unfinished or additional evidence could materially change the conclusion, the run may be marked as budget-exhausted.

In the browser interface, the project can show:

**Completed with warnings**

If a saved session is available, the interface offers **Continue research**.

Each continuation is a deliberate, bounded decision to spend additional Claude allowance. It does not automatically retry forever.

### Further research is unlikely to change the conclusion

If the remaining gaps are documented and additional bounded research is unlikely to materially change the practical conclusion, the workflow uses:

```text
diminishing_returns
```

This prevents the system from treating the possibility of finding more sources as a reason to continue indefinitely.

When the citation check passes, the project is shown as:

**Completed — known limitations**

The remaining gaps are kept visible in the report.

### Maximum continuation limit

A project can use at most two explicit continuation passes after its initial research budget is exhausted.

After the continuation limit is reached:

- no further continuation button is offered
- the project is finalized with its limitations recorded
- the workflow does not enter an endless continuation loop

Start a new project if you need a substantially different scope, new source material, or a new research question.

## Resuming interrupted research

Research can be resumed after:

- Claude usage limits
- Temporary internet, DNS, or API failures
- Application restarts
- Process interruption
- A user clarification

For terminal runs, use the same run ID:

```text
/research resume: <run_id>
```

For browser-started projects, reopen **My research** and select **Resume research** when the project has a saved resumable session.

Resuming continues the existing session and preserves the project’s plan, evidence, and completed work. It does not start an unrelated research run.

## Project states

Browser projects may show these states:

- **Ready to start** — the brief is approved but research has not started
- **Starting** — the research process is being launched
- **Researching** — research is actively running
- **Needs attention** — clarification is required or evidence access was blocked
- **Completed** — the report was written and the citation check passed
- **Completed with warnings** — the report is usable but has material uncertainty, a budget limitation, or a citation-check problem
- **Completed — known limitations** — bounded research finished and remaining gaps are documented
- **Interrupted — resumable** — the run stopped but can continue using its saved session
- **Failed** — the run did not finish successfully

These states are based on saved project files and actual run results. The interface does not use simulated progress percentages or fake completion estimates.

## Important privacy information

The browser and backend run locally on your computer. The local service listens only on:

```text
127.0.0.1
```

Real research uses your signed-in Claude Code account and may fetch web pages from the internet.

Research projects are stored locally under:

```text
projects/<project-id>/
```

The project directory is not an operating-system sandbox. Claude Code file permissions apply at the repository level, while the workflow instructs the agent to keep research files inside the selected project directory.

Use a repository copy that does not contain unrelated sensitive files.

Document selections currently record document names only. The application does not open, read, or upload the contents of selected documents.

## Evidence and citation checking

The repository includes a structural citation checker:

```bash
python3 scripts/check_citations.py runs/<run_id>
```

The checker verifies report structure, including:

- citation formatting
- matching source entries
- source metadata
- duplicate or malformed citation identifiers
- completion markers

The citation checker does not prove that a claim is true or that a source is sufficient. Source quality, freshness, interpretation, and reasoning remain the responsibility of the research workflow and the person reviewing the report.

## Main documentation

- [Repository README](https://github.com/erelezhava/research_agent/blob/main/README.md)
- [User Guide](https://github.com/erelezhava/research_agent/blob/main/USER_GUIDE.md)
- [Browser Interface Documentation](https://github.com/erelezhava/research_agent/blob/main/ui/README.md)

## Repository structure

- `.claude/` — Claude Code commands and agent instructions
- `server/` — local browser backend
- `ui/` — browser interface
- `projects/` — browser-created local research projects; not committed
- `runs/` — terminal research run records
- `findings/` — evidence and task findings
- `reports/` — final reports
- `sources/` — source inputs
- `scripts/` — validation tools
- `tests/` — automated tests

## Testing

Run the automated test suite with:

```bash
python3 -B -m unittest discover -s tests -v
```

The tests use a fake Claude executable and do not consume real Claude allowance.