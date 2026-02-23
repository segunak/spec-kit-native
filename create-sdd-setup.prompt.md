---
description: Bootstrap Spec-Driven Development (SDD) in your repo. Analyzes your codebase and generates custom instructions, an SDD planning enhancement, and a /specify skill tailored to your project. Run once, commit the results.
name: createSddSetup
agent: agent
tools: [vscode, execute, read, agent, edit, search, web, todo]
---

# Bootstrap Spec-Driven Development (SDD) for This Repo

You are setting up Spec-Driven Development (SDD) for this project by generating native GitHub Copilot customization files. This is a one-time setup. The files you create will be committed to the repo and used by every developer on the team.

## What You Will Generate

1. **`.github/copilot-instructions.md`** - The project's constitution. Architectural principles, conventions, and non-negotiables that GitHub Copilot follows in every interaction.
2. **`.github/instructions/sdd-planning.instructions.md`** - An instructions file that enhances Plan mode output with SDD rigor (uncertainty markers, phase gates, verification steps).
3. **`.github/skills/specify/SKILL.md`** - A `/specify` skill for creating structured feature specifications.
4. **`.github/skills/specify/spec-template.md`** - The output format template for the `/specify` skill.

## Workflow

### Step 1: Discover Existing Context

Search for existing conventions and context files:

- `.github/copilot-instructions.md`
- `AGENTS.md`
- `CLAUDE.md`
- `README.md`
- `.github/instructions/**`
- `.github/skills/**`

If any of these exist, read them. You will merge into existing files rather than overwrite them.

### Step 2: Explore the Codebase

Use subagents (1-3 in parallel if needed) to find essential knowledge:

- Build/test commands (what developers run, what CI runs)
- Architecture decisions and component boundaries
- Project-specific conventions that differ from common practices
- Tech stack: languages, frameworks, databases, cloud services
- Potential pitfalls or common development environment issues
- Key files/directories that exemplify patterns

### Step 3: Ask the User

Before generating files, confirm a few things:

1. Is there anything specific about your team's architecture or conventions that AI should always follow?
2. Are there any patterns AI should avoid in this codebase?
3. Any non-negotiable principles (security, testing, performance) beyond what's already documented?

Keep this brief. If the user says "just go with what you found" that's fine.

### Step 4: Generate the Files

#### `.github/copilot-instructions.md`

Check if this file already exists.

- **If it exists**: Preserve all valuable existing content. Update outdated sections. Remove duplication. Add any new conventions or principles discovered in Steps 2-3 that are not already covered. Do not blow away what the team already has.
- **If it does not exist**: Generate a new one following the same approach as VS Code's built-in [`/init` command](https://github.com/microsoft/vscode-copilot-chat/blob/main/assets/prompts/init.prompt.md). Include only sections relevant to this project.

Include:
- Project description (from README or codebase analysis)
- Architecture and conventions discovered in Step 2
- Non-negotiable principles (from Step 3 or reasonable defaults)
- A note that this file can be regenerated or updated anytime by running `/init` in GitHub Copilot Chat

Do NOT include Spec-Kit-specific commands or references. This is a native GitHub Copilot instructions file.

#### `.github/instructions/sdd-planning.instructions.md`

Create this file with the following content structure:
- YAML frontmatter with `name`, `description`, and `applyTo: '**'`
- Instructions for uncertainty handling (`[NEEDS CLARIFICATION]` markers, max 3, prioritization)
- Instructions for separating what from how
- Plan structure requirements (summary, requirements, technical context, steps, verification, decisions)
- Quality gates (no speculative features, justified complexity, measurable success criteria)
- Constitution awareness (reference `copilot-instructions.md`)
- Note about when these constraints are not relevant (quick questions, simple fixes)

#### `.github/skills/specify/SKILL.md`

Create this file with:
- YAML frontmatter with `name: specify`, `description`, and `argument-hint`
- Full workflow for creating structured feature specifications
- Guidelines for uncertainty handling, reasonable defaults, and validation
- Reference to `spec-template.md` for output format

#### `.github/skills/specify/spec-template.md`

Create this file with the feature specification template:
- User Scenarios & Testing (prioritized, independently testable user stories with Given/When/Then)
- Functional Requirements (testable, using MUST language)
- Success Criteria (measurable, technology-agnostic)
- Edge Cases
- Assumptions

### Step 5: Report

Summarize what was generated:
- List each file created or updated
- Note any assumptions made
- Suggest the user review `.github/copilot-instructions.md` especially (the constitution deserves human review)
- Remind them to commit and push

Suggest they try:
- Switch to the Plan agent in the dropdown (or type `/plan`) on a feature to see the enhanced planning output
- `/specify` to create a structured spec for their next feature
