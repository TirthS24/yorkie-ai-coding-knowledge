# 🧠 yorkie-ai-coding-knowledge

> York-wide knowledge base for AI-assisted development — skills, specs, agents, commands, and rules usable across every project, stack, and IDE.

---

## Table of Contents

- [🧠 yorkie-ai-coding-knowledge](#-yorkie-ai-coding-knowledge)
  - [Table of Contents](#table-of-contents)
  - [Purpose](#purpose)
  - [Who This Is For](#who-this-is-for)
  - [| **Architects** | Publish architecture specs and agent workflows for AI to follow |](#-architects--publish-architecture-specs-and-agent-workflows-for-ai-to-follow-)
  - [Project Structure](#project-structure)
  - [File Types Explained](#file-types-explained)
    - [`rules/`](#rules)
    - [`skills/`](#skills)
    - [`specs/`](#specs)
    - [`agents/`](#agents)
    - [`commands/`](#commands)
  - [Naming Conventions](#naming-conventions)
    - [File Names](#file-names)
    - [Rule for Specificity](#rule-for-specificity)
    - [Front Matter](#front-matter)
  - [Where to Place Your File](#where-to-place-your-file)
  - [How AI Tools Consume These Files](#how-ai-tools-consume-these-files)
    - [Claude Code](#claude-code)
    - [Cursor](#cursor)
    - [GitHub Copilot (`.github/copilot-instructions.md`)](#github-copilot-githubcopilot-instructionsmd)
    - [Windsurf / Codeium](#windsurf--codeium)
  - [How to Contribute](#how-to-contribute)
    - [Adding a New File](#adding-a-new-file)
    - [Content Guidelines](#content-guidelines)
    - [PR Review Checklist](#pr-review-checklist)
  - [Directory Maintenance](#directory-maintenance)
    - [Quarterly Review](#quarterly-review)
    - [Ownership](#ownership)
    - [Subdirectory READMEs](#subdirectory-readmes)
  - [Versioning \& Deprecation](#versioning--deprecation)
    - [Deprecating a File](#deprecating-a-file)
  - [Examples by Stack](#examples-by-stack)
    - [Project A — Next.js + AWS Amplify (Python)](#project-a--nextjs--aws-amplify-python)
    - [Project B — React + NestJS + ECS/Fargate](#project-b--react--nestjs--ecsfargate)
  - [Questions or Issues?](#questions-or-issues)

---

## Purpose

This repository aims to be a knowledge hub for all AI coding assistant configurations used across the organization. It provides reusable, version-controlled building blocks — rules, skills, specs, agents, and commands — that any project team can pull into their codebase to get consistent, high-quality AI assistance regardless of their tech stack.

Rather than each team reinventing prompts, patterns, and rules from scratch, this repo enables:

- **Consistency** — shared coding standards, security practices, and architectural decisions enforced by AI across all projects
- **Reusability** — write a rule or skill once, use it in Next.js, NestJS, Python Lambda, or any other stack
- **Discoverability** — one place to find, contribute, and review AI configurations
- **Composability** — mix global rules with project-specific overrides; combine skills for multi-language projects

---

## Who This Is For

| Role | How you use this repo |
|---|---|
| **Engineers** | Copy relevant files into your project to activate AI behaviors |
| **Tech Leads** | Define and enforce coding standards via rules files |
| **Architects** | Publish architecture specs and agent workflows for AI to follow |
---

## Project Structure

```
org-ai-standards/
│
├── README.md                          ← You are here
│
├── rules/                             ← Persistent behavioral rules for AI (always active)
│   ├── global/                        ← Apply to any project, any language
│   │   ├── security.md
│   │   ├── code-review.md
│   │   ├── git-workflow.md
│   │   └── documentation.md
│   ├── frontend/                      ← FE-specific rules
│   │   ├── accessibility.md
│   │   ├── react.md
│   │   ├── nextjs.md
│   │   └── styling.md
│   ├── backend/                       ← BE-specific rules
│   │   ├── api-design.md
│   │   ├── python.md
│   │   ├── nodejs.md
│   │   └── nestjs.md
│   ├── infrastructure/                ← Infra/DevOps rules
│   │   ├── aws.md
│   │   ├── ecs-fargate.md
│   │   ├── amplify.md
│   │   └── terraform.md
│   └── testing/                       ← Testing rules
│       ├── unit-testing.md
│       ├── e2e-testing.md
│       └── test-naming.md
│
├── skills/                            ← Reusable task recipes for AI
│   ├── global/
│   │   ├── write-adr.md               ← Architecture Decision Record
│   │   ├── write-changelog.md
│   │   └── create-pr-description.md
│   ├── frontend/
│   │   ├── create-component.md
│   │   ├── create-storybook-story.md
│   │   └── add-analytics-event.md
│   ├── backend/
│   │   ├── create-rest-endpoint.md
│   │   ├── create-lambda-handler.md
│   │   ├── write-migration.md
│   │   └── create-nestjs-module.md
│   └── infrastructure/
│       ├── create-cdk-construct.md
│       └── write-terraform-module.md
│
├── specs/                             ← Authoritative architectural specifications
│   ├── api/
│   │   ├── rest-conventions.md
│   │   └── error-response-format.md
│   ├── data/
│   │   ├── naming-conventions.md
│   │   └── schema-design.md
│   ├── auth/
│   │   └── auth-patterns.md
│   └── deployment/
│       ├── environment-strategy.md
│       └── release-process.md
│
├── agents/                            ← Multi-step AI agent workflows
│   ├── global/
│   │   ├── code-review-agent.md
│   │   └── dependency-update-agent.md
│   ├── frontend/
│   │   └── accessibility-audit-agent.md
│   └── backend/
│       ├── api-scaffolding-agent.md
│       └── db-migration-agent.md
│
├── commands/                          ← Slash commands / shorthand triggers
│   ├── global/
│   │   ├── explain.md
│   │   ├── refactor.md
│   │   └── test.md
│   ├── frontend/
│   │   └── component.md
│   └── backend/
│       ├── endpoint.md
│       └── lambda.md
│
└── templates/                         ← Starter templates for adding new files
    ├── rule-template.md
    ├── skill-template.md
    ├── spec-template.md
    ├── agent-template.md
    └── command-template.md
```

---

## File Types Explained

### `rules/`
**What:** Passive, always-on behavioral instructions that shape how the AI responds in a project — things the AI should always or never do.

**Think of it as:** A coding standards document that the AI has memorized and follows automatically.

**Examples:**
- Always use named exports in React components
- Never commit secrets or API keys
- Always add error boundaries around async components
- Follow PEP 8 for Python files
- Always use typescript in strict mode

---

### `skills/`
**What:** Step-by-step recipes for completing a specific, repeatable task. Activated explicitly when needed.

**Think of it as:** A runbook or SOP that the AI executes on demand.

**Examples:**
- How to scaffold a new NestJS module with tests
- How to write a Lambda handler with input validation
- How to create a React component with Storybook story

---

### `specs/`
**What:** Authoritative reference documents describing how things work in this organization — API contracts, data models, architectural decisions. The AI consults these as ground truth.

**Think of it as:** Internal architecture documentation that the AI can read and reason about.

**Examples:**
- Our REST API response envelope format
- Database naming conventions
- Auth flow using AWS Cognito

---

### `agents/`
**What:** Multi-step autonomous workflows where the AI takes a sequence of actions to complete a larger goal.

**Think of it as:** A script that the AI follows to complete a complex task end-to-end.

**Examples:**
- Review a PR: fetch diff → analyze → post comments
- Scaffold a feature: create route → service → tests → migration

---

### `commands/`
**What:** Short, named triggers (slash commands or keywords) that invoke a specific behavior or skill.

**Think of it as:** Keyboard shortcuts that expand into full behaviors.

**Examples:**
- `/explain` → explain this code in plain English
- `/component Button` → scaffold a Button React component
- `/endpoint POST /users` → scaffold a POST endpoint

---

## Naming Conventions

### File Names

Use lowercase kebab-case. Be specific — the filename should communicate purpose without needing to open the file.

```
✅  create-lambda-handler.md
✅  nestjs-module.md
✅  api-error-format.md

❌  handler.md           (too vague)
❌  CreateLambda.md      (wrong case)
❌  new_component.md     (underscores)
```

### Rule for Specificity

If a file applies to a specific framework or tool, **prefix it with that name**:

```
nextjs-page-router.md       ← Next.js Page Router specific
nextjs-app-router.md        ← Next.js App Router specific
aws-lambda-python.md        ← Lambda in Python
aws-lambda-nodejs.md        ← Lambda in Node.js
```

If a file applies broadly across languages in a category, keep it generic:

```
api-design.md               ← applies to any REST API
testing.md                  ← applies to any test suite
```

### Front Matter

Every file **must** begin with a YAML front matter block:

```yaml
---
title: Create NestJS Module
type: skill                  # rule | skill | spec | agent | command
scope: backend               # global | frontend | backend | infrastructure | testing
tags: [nestjs, nodejs, module, scaffold]
applies_to: [nestjs]         # frameworks/tools this targets
version: 1.0.0
last_updated: 2026-04-29
author: your-github-handle
status: active               # active | deprecated | draft
---
```

---

## Where to Place Your File

Use this decision tree:

```
Is this something the AI should always do/avoid?
└── YES → rules/
    ├── Applies to all projects? → rules/global/
    ├── Frontend only?          → rules/frontend/
    ├── Backend only?           → rules/backend/
    ├── Infrastructure?         → rules/infrastructure/
    └── Testing standards?      → rules/testing/

Is this a step-by-step task recipe?
└── YES → skills/
    ├── Any stack?   → skills/global/
    ├── Frontend?    → skills/frontend/
    ├── Backend?     → skills/backend/
    └── Infra?       → skills/infrastructure/

Is this reference/architecture documentation?
└── YES → specs/
    └── Organize by domain: api/, data/, auth/, deployment/

Is this a multi-step autonomous workflow?
└── YES → agents/
    └── Same subdirectory logic as skills/

Is this a short trigger / slash command?
└── YES → commands/
    └── Same subdirectory logic as skills/
```

**When in doubt:** Start with `global/`. It's easier to move a file to a more specific directory later than to miss an opportunity to share it broadly.

---

## How AI Tools Consume These Files

### Claude Code

In your project root, create a `CLAUDE.md` file that imports from this repo (via git submodule, symlink, or copy):

```markdown
# Project AI Instructions

## Global Rules
@./ai-standards/rules/global/security.md
@./ai-standards/rules/global/git-workflow.md

## Stack-Specific Rules
@./ai-standards/rules/frontend/nextjs.md
@./ai-standards/rules/backend/aws.md
@./ai-standards/rules/backend/python.md

## Skills
@./ai-standards/skills/backend/create-lambda-handler.md
@./ai-standards/skills/frontend/create-component.md
```

### Cursor

Place or symlink files into `.cursor/rules/` in your project. Each `.md` file in that directory is automatically loaded.

```
your-project/
└── .cursor/
    └── rules/
        ├── security.md           ← symlinked from org-ai-standards
        ├── nextjs.md             ← symlinked from org-ai-standards
        └── project-specific.md  ← local overrides
```

### GitHub Copilot (`.github/copilot-instructions.md`)

```markdown
<!-- .github/copilot-instructions.md -->
[paste or reference relevant rules inline]
```

### Windsurf / Codeium

Place rules in `.windsurf/rules/` at project root, one file per concern.

---

## How to Contribute

### Adding a New File

1. **Check for duplication** — search the repo before creating. If a similar file exists, extend it rather than creating a parallel one.

2. **Pick the right directory** — use the [Where to Place Your File](#where-to-place-your-file) decision tree.

3. **Copy a template** — start from `templates/` to get the correct front matter and structure.

4. **Write the file** following the content guidelines below.

5. **Open a PR** with:
   - A description of what this file does
   - Which projects or stacks it is intended for
   - Example of AI output before vs. after (if applicable)

6. **Request review** from at least one Tech Lead or the AI Platform team.

### Content Guidelines

**Rules files should:**
- Use clear, imperative language ("Always...", "Never...", "Prefer...")
- Include a rationale for non-obvious rules
- Be scoped tightly — one concern per file is better than one giant file
- Include code examples for complex rules

**Skills files should:**
- Have a clear trigger (when to use this skill)
- List preconditions and expected inputs
- Walk through steps in order
- Include a complete example output

**Specs files should:**
- Be factual, not prescriptive (describe what is, not what should be)
- Be kept up to date when the system changes — stale specs are worse than none
- Reference external docs (ADRs, RFCs, Confluence pages) where relevant

### PR Review Checklist

- [ ] Front matter is complete and accurate
- [ ] File is in the correct directory
- [ ] Filename follows kebab-case convention
- [ ] File does not duplicate an existing one
- [ ] Content is clear and testable (you can verify the AI follows it)
- [ ] No sensitive information, credentials, or internal hostnames

---

## Directory Maintenance

### Quarterly Review

The AI Platform team conducts a quarterly audit of this repo:

- Files with `status: draft` for more than 90 days are flagged for promotion or removal
- Files that haven't been updated in 12+ months are reviewed for staleness
- Duplicates or conflicting files are consolidated

### Ownership

Each file should have a clear `author` in its front matter. File owners are responsible for keeping their files up to date. If an owner leaves the team, the team's Tech Lead inherits ownership.

### Subdirectory READMEs

Each `rules/`, `skills/`, `specs/`, `agents/`, and `commands/` directory contains a `README.md` that lists all files in that directory and their one-line description. **Update this index whenever you add, rename, or remove a file.**

Format:

```markdown
## Files in this directory

| File | Description | Tags |
|---|---|---|
| `security.md` | Security rules for all code | security, secrets, auth |
| `git-workflow.md` | Branch naming, commit messages, PR hygiene | git, workflow |
```

---

## Versioning & Deprecation

Files use [Semantic Versioning](https://semver.org/) in their front matter:

- **Patch** (1.0.x) — typos, clarifications, no behavior change
- **Minor** (1.x.0) — new rules or steps added, backward compatible
- **Major** (x.0.0) — breaking change; existing AI behavior will change

### Deprecating a File

1. Set `status: deprecated` in front matter
2. Add a `deprecated_reason` field explaining why and what to use instead
3. Keep the file for **60 days** before deletion to give projects time to update
4. Open a PR to remove it after 60 days

```yaml
---
status: deprecated
deprecated_reason: Replaced by nextjs-app-router.md. This file covered Page Router only.
deprecated_on: 2026-04-29
---
```

---

## Examples by Stack

### Project A — Next.js + AWS Amplify (Python)

```
  rules/global/security.md
  rules/global/git-workflow.md
  rules/global/documentation.md
  rules/frontend/nextjs.md
  rules/frontend/accessibility.md
  rules/backend/python.md
  rules/infrastructure/aws.md
  rules/infrastructure/amplify.md
  skills/frontend/create-component.md
  skills/backend/create-lambda-handler.md
  specs/api/rest-conventions.md
  specs/auth/auth-patterns.md
```

### Project B — React + NestJS + ECS/Fargate

```
  rules/global/security.md
  rules/global/git-workflow.md
  rules/frontend/react.md
  rules/frontend/accessibility.md
  rules/backend/nestjs.md
  rules/backend/nodejs.md
  rules/infrastructure/ecs-fargate.md
  skills/frontend/create-component.md
  skills/backend/create-nestjs-module.md
  skills/backend/create-rest-endpoint.md
  specs/api/rest-conventions.md
  specs/api/error-response-format.md
```

---

## Questions or Issues?

Open a GitHub Issue with the label `question` or `maintenance`. For urgent issues affecting active projects, ping the `#team-india-general` Slack channel.