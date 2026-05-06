# SKILL.md — Create AI Documentation

## Overview

This change adds a new documentation file, `docs/AI.md`, to the repository. The file provides a structured reference on Artificial Intelligence concepts, terminology, and usage guidance relevant to this project. The goal is to give contributors, users, and reviewers a clear, self-contained resource that explains what AI means in this context and how to work with it effectively.

The repository currently contains only a bare `README.md`, a `LICENSE`, and a `.gitignore`. There is no existing documentation infrastructure, so this change also implicitly establishes the `docs/` directory as the home for project documentation going forward.

## When to Use This Skill

Apply this skill whenever:

- A project needs its first AI-related documentation and no prior docs structure exists.
- Stakeholders (human or automated) need a canonical reference for AI terminology, design decisions, or usage patterns used in the codebase.
- An issue or task explicitly requests AI documentation without specifying a format or scope, requiring the author to make reasonable scope decisions.
- You are bootstrapping a `docs/` directory from scratch and need a concrete first artifact to anchor the structure.

Do **not** apply this skill if:

- Detailed API reference docs already exist and only need updating (use an update workflow instead).
- The project has a documentation framework (e.g., Sphinx, MkDocs, Docusaurus) with its own conventions — follow those conventions rather than creating a standalone Markdown file.

## Inputs / Outputs

| Item | Description |
|---|---|
| **Input: Issue #1** | "Create a documentation for AI" — the sole requirement; no additional spec provided. |
| **Input: Repo inventory** | `README.md` (one line), `LICENSE`, `.gitignore` — no existing docs, no source code to reference. |
| **Input: Working branch** | `testing2` — all changes land here before merging to `main`. |
| **Output: `docs/AI.md`** | New Markdown file covering AI overview, key concepts, usage guidance, and references. |
| **Output: Updated `README.md`** (optional) | A link from the README to `docs/AI.md` so the documentation is discoverable. |

## Step-by-Step Workflow

1. **Confirm branch**
   Verify the working branch is `testing2`. All file writes go here; do not touch `main` directly.

2. **Create the `docs/` directory**
   The directory does not exist yet. Creating `docs/AI.md` implicitly creates it. No separate directory-creation step is needed in Git (Git tracks files, not empty directories).

3. **Draft `docs/AI.md`**
   Write the file with the following top-level sections at minimum:

   - **Introduction** — What AI means in the context of this project.
   - **Key Concepts** — Definitions of terms a reader needs to understand the rest of the doc (e.g., model, inference, training, prompt, embedding).
   - **How AI Is Used Here** — Describe the intended or actual role of AI in the project. Because no source code exists yet, this section should describe the intended purpose and be updated as the codebase grows.
   - **Getting Started** — Minimal steps a new contributor needs to run or interact with any AI component.
   - **Configuration & Parameters** — Any environment variables, API keys, or model settings that control AI behavior.
   - **Limitations & Responsible Use** — Known constraints, bias considerations, and guidance on appropriate use.
   - **References** — Links to external resources (papers, APIs, frameworks) that informed the design.

4. **Update `README.md`**
   Add a "Documentation" section (or a single line) that links to `docs/AI.md`. This keeps the entry point useful as the docs directory grows.

5. **Review for completeness**
   Check that every section has at least a stub of content. Placeholder text is acceptable for sections that depend on future code, but the section heading must exist so future contributors know where to add information.

6. **Commit**
   Use a clear, scoped commit message, for example:
   `docs: add AI documentation (docs/AI.md)`

7. **Open pull request from `testing2` → `main`**
   Reference issue #1 in the PR description (`Closes #1`).

## Examples

**Minimal acceptable `docs/AI.md` structure:**

    # AI Documentation

    ## Introduction
    Brief statement of what AI does in this project.

    ## Key Concepts
    - **Model**: ...
    - **Inference**: ...

    ## How AI Is Used Here
    Description of intended AI role.

    ## Getting Started
    Steps to run AI components locally.

    ## Configuration & Parameters
    Environment variables and settings.

    ## Limitations & Responsible Use
    Known constraints and ethical considerations.

    ## References
    - Link 1
    - Link 2

**Minimal `README.md` addition:**

    ## Documentation
    - [AI Documentation](docs/AI.md)

## Pitfalls

- **Scope creep**: The issue is intentionally vague. Resist the urge to write a comprehensive AI textbook. Keep the document focused on this project's context; link out to external resources for general theory.

- **Orphaned file**: If `README.md` is not updated to link to `docs/AI.md`, the new file will be invisible to most readers. Always add the cross-reference.

- **Stale placeholders**: Sections like "How AI Is Used Here" will be inaccurate the moment code is added. Mark placeholder content explicitly (e.g., `> TODO: update once model integration is implemented`) so future contributors know it needs revision.

- **Wrong branch**: The working branch is `testing2`, not `main`. Writing directly to `main` bypasses review and violates the stated Git context.

- **Missing `docs/` convention**: If a documentation framework is adopted later (MkDocs, Docusaurus, etc.), `docs/AI.md` may need to be moved or reformatted. Note this risk in the PR description so the team can decide on a docs strategy before the directory grows large.

- **No tests required**: This is a pure documentation change. No test files need to be created or modified. Do not add test stubs as a side effect of this task.
