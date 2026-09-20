
Welcome to the Deep Research project.

This repository is a local research workflow for Claude Code that turns a rough question into a structured research report with citations, checkpoints, and resumable runs. It supports two main workflows:

- Terminal mode: run `/research <question>` inside Claude Code
- Browser mode: launch the app locally with `python3 start.py` or `bash ui/launch.sh`

The app is designed to help you move from:
- a natural-language question
- to a research brief
- to evidence gathering
- to a final report with sources and citations

## What it does

The project helps you:
- turn a vague question into a clear research brief
- choose between Quick and Deep research
- keep working notes and evidence in files
- continue interrupted runs after usage limits or temporary failures
- generate a report with source citations and verification notes

## Main workflows

### 1. Terminal research
Open the repo in Claude Code and run:

```bash
/research "your question here"

Add a mode prefix when useful:
bash

/research mode: quick | "your question here"

or
bash

/research mode: deep | "your question here"


###2. Browser app

Start the app locally:
bash

python3 start.py

or
bash

bash ui/launch.sh

This opens a local browser UI for:

    creating a project
    choosing research mode
    reviewing the prompt
    tracking status
    reading the final report

