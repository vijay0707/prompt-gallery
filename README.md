# Prompt Gallery

A curated, browsable gallery of reusable prompts for AI-assisted coding.

This repo holds prompts our team uses with AI coding assistants for three things: turning the codebase into shared documentation, keeping code quality and conventions consistent, and shaving time off everyday tasks. It ships as a single self-contained HTML page — no build step, no dependencies, no server.

## Quick start

Open `prompt-gallery.html` in any browser. That's it.

- **Search** across every prompt title and body.
- **Filter** by category.
- **Copy** any prompt with one click, then paste it into your assistant.
- Replace the `{placeholders}` with your specifics before running.

To make it available to the team, drop the file on any static host — GitHub Pages, an internal wiki, an S3 bucket. It works as a plain file with no backend.

## What's inside

21 prompts across three categories:

**Documentation & Knowledge** — turn code into docs the whole team can read.
Architecture overview, service playbook, subsystem explainer, API reference, ADR drafter, inline doc pass, changelog from diff.

**Code Quality & Consistency** — catch problems and enforce house style.
PR review, security review, performance review, conform-to-conventions, find-the-bug, safe refactor, dead code finder.

**Everyday Speed** — shave minutes off recurring tasks.
Commit & PR writer, test generation, trace-this-request, where-do-I-change-X, debugging assistant, scaffold boilerplate, test gap analysis.

Every prompt pins an output structure and includes a guardrail (for example "don't fabricate," "show as a diff," "flag what you guessed"). That's deliberate — it's what makes results consistent when many different people run the same prompt, rather than each getting a one-off.

## How prompts work

Each prompt uses `{placeholders}` for the parts you swap in — a file path, a diff, a feature description. Fill those in before pasting. Prompts are written to be stack-agnostic, so they work whether the target is JavaScript, Python, Go, or anything else; several start by asking the assistant to detect existing conventions from the codebase itself.

## Repository layout

```
prompt-gallery.html   The gallery — open this
README.md             You are here
```
