# SKILL.md — Create AI Documentation

## Overview

This change introduces a dedicated AI documentation file (`docs/AI.md`) to the repository. The project currently has only a bare-bones `README.md` with no substantive content. The goal is to produce a clear, useful reference document that explains AI-related concepts, capabilities, or guidelines relevant to this project — giving contributors and users a single authoritative place to understand how AI is used or integrated here.

The file will be created at `docs/AI.md` and committed on the `testing` branch, which will then be merged into `main`.

## When to use this skill

Use this skill (creating a dedicated AI documentation file) when:

- A project incorporates AI models, APIs, or AI-assisted workflows and there is no existing documentation explaining them.
- Contributors need to understand what AI tooling is in use, how to interact with it, and what its limitations are.
- Stakeholders (technical or non-technical) need a plain-language explanation of the AI components in the system.
- The project is new and establishing documentation conventions from scratch.

Do **not** use this skill when:

- AI documentation already exists and only needs updating (use an update/patch workflow instead).
- The AI component is trivial enough to be covered in a single paragraph inside `README.md`.

## Inputs / Outputs

| Item | Description |
|---|---|
| **Input: Issue #1** | Request to create AI documentation for the project. |
| **Input: Existing repo state** | `README.md` (empty), `.gitignore`, `LICENSE`. No `docs/` directory exists yet. |
| **Output: `docs/AI.md`** | New Markdown file containing structured AI documentation. |
| **Output: `docs/` directory** | Created implicitly by placing `AI.md` inside it. |

No source code files are modified. No tests are added or updated (this is a pure documentation change).

## Step-by-step workflow

1. **Create the `docs/` directory** in the repository root. This directory does not currently exist; it will be created by adding the first file inside it.

2. **Author `docs/AI.md`** with the following sections at minimum:
   - **Introduction** — What AI means in the context of this project.
   - **Scope** — Which parts of the project use or are affected by AI.
   - **How it works** — A plain-language description of the AI approach, model(s), or API(s) involved.
   - **Usage guide** — How a developer or end-user interacts with the AI features.
   - **Limitations and known issues** — Honest description of what the AI cannot do reliably.
   - **Responsible use / ethics** — Any guidelines around data privacy, bias, or acceptable use.
   - **References** — Links to external documentation, papers, or APIs.

3. **Review the draft** for accuracy, completeness, and tone. Ensure it is consistent with any existing content in `README.md`.

4. **Commit the file** to the `testing` branch with a clear commit message, e.g.:
   `docs: add AI documentation (docs/AI.md)`

5. **Open a pull request** from `testing` → `main`, referencing issue #1 in the PR description (`Closes #1`).

6. **Merge after review.** No CI gates are expected to block this (no tests, no linting configured), but a human review of the content is recommended before merging.

## Examples

**Minimal acceptable `docs/AI.md` structure:**

```
# AI Documentation

## Introduction
Brief description of AI in this project.

## Scope
Which features or modules use AI.

## How it works
Description of the model or API.

## Usage guide
Steps for a developer or user.

## Limitations
Known gaps or failure modes.

## Responsible use
Privacy, bias, and ethical guidelines.

## References
Links to relevant resources.
```

**Commit message convention:**

```
docs: add AI documentation (docs/AI.md)

Closes #1
```

**Pull request title:**

```
docs: Create AI documentation
```

## Pitfalls

- **Empty or placeholder content.** The issue is vague ("Create a documentation for AI"). Do not create a file with only headings and no body text — that is no better than the current empty README. Fill each section with at least a meaningful sentence, even if the project is early-stage.

- **Wrong file location.** Placing the file at the repo root as `AI.md` instead of `docs/AI.md` is acceptable but inconsistent with the plan. Pick one location and stick to it. The plan specifies `docs/AI.md`.

- **Forgetting to create the `docs/` directory.** Git tracks files, not directories. The directory is created automatically when the file is committed inside it, but local tooling may need the directory to exist first. Use `mkdir -p docs` before writing the file if working locally.

- **Branch confusion.** The working branch is `testing`; the base branch is `main`. Do not commit directly to `main`. All changes go to `testing` first, then merge via pull request.

- **No link from README.** After merging, `README.md` should be updated to reference `docs/AI.md` so users can discover it. This can be a follow-up commit or included in the same PR.

- **Scope creep.** This task is documentation only. Do not introduce code, configuration, or dependency changes in the same PR.
