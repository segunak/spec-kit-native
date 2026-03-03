# Spec Kit Native

> **Looking Ahead:** VS Code is [shipping plugin support](https://www.reddit.com/r/GithubCopilot/comments/1rbegd8/plugin_support_finally_coming_to_vscode/) ([source](https://x.com/orenme/status/2025289705173188810)) that will let you bundle skills, instructions, agents, and prompts as a single installable package with versioning and distribution. When that ships to stable, spec-kit-native will likely become a one-command install instead of copying files. For now, you copy a few Markdown files into your repo. The platform keeps catching up!

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [What's in the Box](#whats-in-the-box)
- [How It Works](#how-it-works)
- [The Problem](#the-problem)
- [What This Repo Does](#what-this-repo-does)
- [Why Not Just Use Spec-Kit?](#why-not-just-use-spec-kit)
- [Why Not a Custom Planning Agent?](#why-not-a-custom-planning-agent)
- [Why Not Just Use GitHub Copilot Memory?](#why-not-just-use-github-copilot-memory)
- [The Bigger Picture: Context Engineering](#the-bigger-picture-context-engineering)
- [How This Maps to Spec-Kit](#how-this-maps-to-spec-kit)
- [Other SDD Tools and Approaches](#other-sdd-tools-and-approaches)

## Overview

[Spec-Driven Development (SDD)](https://www.google.com/search?q=spec+driven+development+definition) without the friction. Just make GitHub Copilot in VS Code, or with the GitHub Copilot CLI, do it natively.

This repo takes the best ideas from GitHub's [Spec-Kit](https://github.com/github/spec-kit) and repackages them as native [GitHub Copilot](https://docs.github.com/en/copilot) primitives: [custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions), [agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills), and [prompt files](https://code.visualstudio.com/docs/copilot/customization/prompt-files). Same planning rigor, no CLI installation. Just Markdown files that make [Plan mode](https://code.visualstudio.com/docs/copilot/agents/planning) more formal about SDD and add an optional `/specify` skill for structured feature specifications.

**This approach is validated by the VS Code team's own [Context Engineering Guide](https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide).** That page describes a 3-step workflow (curate project context -> create implementation plan -> generate code) that is identical to what this repo does. The guide even says:

> VS Code chat provides a [built-in plan agent](https://code.visualstudio.com/docs/copilot/agents/planning) to help you create detailed implementation plans. If you don't want to create a custom planning workflow, you can use the plan agent to generate implementation plans quickly.

The VS Code team is telling you to do exactly the kind of thing this repo demonstrates. **If anything, let this repo give you ideas.**

Create your own [custom agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents), [custom instruction files](https://code.visualstudio.com/docs/copilot/customization/custom-instructions), [prompt files](https://code.visualstudio.com/docs/copilot/customization/prompt-files), and [agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) in VS Code for use with [GitHub Copilot](https://docs.github.com/en/copilot) to fully embrace [context engineering](https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide) and get the best out of your [local agents](https://code.visualstudio.com/docs/copilot/agents/local-agents), [cloud agents](https://code.visualstudio.com/docs/copilot/agents/cloud-agents), and [background agents](https://code.visualstudio.com/docs/copilot/agents/background-agents).

## Quick Start

### Option 1: Automated Setup

1. Download [`create-sdd-setup.prompt.md`](https://github.com/segunak/spec-kit-native/blob/master/create-sdd-setup.prompt.md) and place it at `.github/prompts/create-sdd-setup.prompt.md` in your repo.
2. Open VS Code, open GitHub Copilot Chat, switch to Agent mode, and type `/createSddSetup`. (In GitHub Copilot CLI, you can run the prompt file the same way.)
3. Answer a few questions about your project.
4. Review the generated files, edit as needed.
5. Commit and push.

### Option 2: Manual Setup

Copy the files from the [`example/`](https://github.com/segunak/spec-kit-native/tree/master/example) folder into your repo and customize them:

```text
example/.github/copilot-instructions.md           -> your repo's .github/copilot-instructions.md
example/.github/instructions/sdd-planning.instructions.md -> your repo's .github/instructions/
example/.github/skills/specify/                    -> your repo's .github/skills/specify/
```

## What's In the Box

| File | What It Does | VS Code Feature | Adapted From |
| --- | --- | --- | --- |
| `.github/copilot-instructions.md` | Your team's constitution. Architectural principles, conventions, non-negotiables. Loaded into every GitHub Copilot interaction automatically. | [Custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions) | [constitution-template.md](https://github.com/github/spec-kit/blob/master/templates/constitution-template.md) |
| `.github/instructions/sdd-planning.instructions.md` | Enhances Plan mode output with SDD rigor: uncertainty markers, phase gates, verification steps. In VS Code, switch to the Plan agent in the dropdown (or type `/plan`). In GitHub Copilot CLI, press `Shift+Tab` for plan mode. | [Custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions) | [plan.md](https://github.com/github/spec-kit/blob/master/templates/commands/plan.md) + [plan-template.md](https://github.com/github/spec-kit/blob/master/templates/plan-template.md) |
| `.github/skills/specify/SKILL.md` | On-demand `/specify` slash command. Creates structured feature specs with user stories, acceptance criteria, and `[NEEDS CLARIFICATION]` markers. | [Agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) | [specify.md](https://github.com/github/spec-kit/blob/master/templates/commands/specify.md) |
| `.github/skills/specify/spec-template.md` | Output format template for the `/specify` skill. Loaded on-demand when generating a spec. | [Agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) | [spec-template.md](https://github.com/github/spec-kit/blob/master/templates/spec-template.md) |
| `.github/prompts/create-sdd-setup.prompt.md` | One-time bootstrapper. Analyzes your codebase and generates all the files above. | [Prompt files](https://code.visualstudio.com/docs/copilot/customization/prompt-files) | Original |

## How It Works

### Just Use Plan Mode (For Low Friction)

Add a `copilot-instructions.md` to your repo (or run [`/init`](https://github.com/microsoft/vscode-copilot-chat/blob/master/assets/prompts/init.prompt.md) to [generate one automatically](https://code.visualstudio.com/docs/copilot/customization/custom-instructions#_use-the-init-slash-command)). Add the `sdd-planning.instructions.md` file. Then switch to the Plan agent in the GitHub Copilot Chat dropdown (or type `/plan`) in VS Code, or press `Shift+Tab` for plan mode in GitHub Copilot CLI.

The instructions file tells GitHub Copilot: "When creating implementation plans, mark ambiguities with `[NEEDS CLARIFICATION]`, separate what from how, include verification steps, reference the team's architectural principles." Plan mode reads this automatically and produces more SDD-like plans. No new commands, no behavior change.

This works in [VS Code Chat](https://code.visualstudio.com/docs/copilot/agents/local-agents), [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli) (plan mode via `Shift+Tab`), and [background agents](https://code.visualstudio.com/docs/copilot/agents/background-agents). One set of Markdown files, every surface.

GitHub Copilot CLI [officially supports](https://docs.github.com/en/copilot/how-tos/copilot-cli/add-custom-instructions) all the same primitives: [repository-wide instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/add-custom-instructions#repository-wide-custom-instructions) (`.github/copilot-instructions.md`), [path-specific instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/add-custom-instructions#path-specific-custom-instructions) (`.instructions.md` files with `applyTo` globs), [custom agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli#use-custom-agents) (`.github/agents/`), and [skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli#use-skills). You commit one set of files and they work everywhere.

### Add the /specify Skill (For Bigger Features)

For bigger features where you want the full structured spec before planning, use `/specify`. This creates a detailed feature specification with:

- Prioritized user stories with acceptance scenarios
- Functional requirements with testability criteria
- `[NEEDS CLARIFICATION]` markers (max 3) for genuinely ambiguous decisions
- Success criteria that are measurable and technology-agnostic
- Edge cases and scope boundaries

The skill loads only when you invoke it or when the model determines it's relevant (progressive disclosure). It doesn't pollute every interaction. When you're done specifying, switch to the Plan agent (or type `/plan`) to create an implementation plan that references both the spec and your team's architectural principles.

## The Problem

Spec-Driven Development (SDD) is legit. It brings order to the chaos that is vibe coding (which no one working on mission-critical systems should be doing) and it shifts the bottleneck from writing code to [providing AI with high-quality context](https://tessl.io/blog/context-development-lifecycle-better-context-for-ai-coding-agents/). [Spec-Kit](https://github.com/github/spec-kit) formalized it with excellent [prompt templates](https://github.com/github/spec-kit/tree/master/templates/commands) that genuinely improve AI-assisted planning: `[NEEDS CLARIFICATION]` markers, phase gates, checklists, forced separation of "what" from "how."

But getting a team of developers to adopt Spec-Kit requires:

- Installing a Python CLI via `uv` (requires Python 3.11+)
- Learning 8 new slash commands (`/speckit.specify`, `/speckit.plan`, `/speckit.tasks`, `/speckit.implement`, `/speckit.clarify`, `/speckit.analyze`, `/speckit.checklist`, `/speckit.constitution`)
- Managing spec files per feature in a `specs/` directory structure (merge conflicts, stale specs, "your spec is out of date")
- Running shell scripts for branch creation and feature numbering
- **Spec-Kit's `specify` CLI is a separate Python tool.** You install it outside of GitHub Copilot, run it in your terminal to scaffold project files, and then the generated agent files (`.github/agents/`, `.github/prompts/`) work inside VS Code Chat and GitHub Copilot CLI. The CLI itself is the bootstrapper, not the runtime. The SDD workflow happens inside Copilot via the generated files, but you need the Python CLI installed to set up and manage the project structure.

Meanwhile, the GitHub Copilot platform caught up. [Plan mode](https://code.visualstudio.com/docs/copilot/agents/planning) in VS Code and GitHub Copilot CLI now does the same 4-phase workflow (Discovery -> Alignment -> Design -> Refinement) natively. It launches [Explore subagents](https://code.visualstudio.com/docs/copilot/agents/subagents) to research your codebase before planning. It asks clarifying questions. It produces structured plans with dependencies and verification criteria. All built-in. The GitHub Copilot team didn't build an integration with Spec-Kit. They built a native alternative. That tells you everything.

Spec-Kit's creator, [Den Delimarsky](https://den.dev/), [left Microsoft to join Anthropic](https://den.dev/blog/anthropic/). The project was dormant for months before a [new maintainer was confirmed](https://github.com/github/spec-kit/discussions/1482). When VS Code exposed [custom agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents), [agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills), [custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions), and [prompt files](https://code.visualstudio.com/docs/copilot/customization/prompt-files) as first-class features, the infrastructure [Spec-Kit](https://github.com/github/spec-kit) had to build around became platform primitives available to everyone.

Getting a bunch of devs to install a [Python CLI](https://github.com/github/spec-kit?tab=readme-ov-file#1-install-specify-cli) and learn [8 new slash commands](https://github.com/github/spec-kit?tab=readme-ov-file#-specify-cli-reference) vs. getting them to use Plan mode (one dropdown they already have) and add Markdown files to their repo (a skill they already have) is an orders-of-magnitude difference in adoption.

## What This Repo Does

This repo unbundles Spec-Kit's best ideas into native GitHub Copilot primitives. You get:

- An **instructions file** that silently enhances Plan mode output with SDD-level rigor (always-on, no new commands to learn)
- An **agent skill** (`/specify`) for structured feature specifications when you want the full ceremony (opt-in, on-demand)
- A **prompt file** (`/createSddSetup`) that bootstraps everything by analyzing your codebase (run once)
- An **example `copilot-instructions.md`** that acts as your project's constitution (always-on)

No Python CLI. No spec file management. No new workflow. Plan mode just gets smarter.

## Why Not Just Use Spec-Kit?

Spec-Kit formalized Spec-Driven Development and its [prompt templates](https://github.com/github/spec-kit/tree/master/templates/commands) are excellent. This project takes those templates (MIT licensed) and makes them native to GitHub Copilot. Here's why:

| | Spec-Kit | spec-kit-native |
| --- | --- | --- |
| **Installation** | Python CLI via `uv`, requires Python 3.11+ | Copy Markdown files into your repo |
| **New commands** | 8 slash commands to learn | 1 optional (`/specify`). `/plan` is already built-in. |
| **Spec management** | Per-feature spec files in `specs/` directory, branch creation scripts | No spec files to manage. Plans live in Plan mode's session memory. |
| **Codebase research** | Relies on you describing the project | Plan mode's Explore subagent reads the codebase automatically |
| **Works in** | Agents that support Spec-Kit scaffolding | VS Code Chat, GitHub Copilot CLI, background agents, cloud agents |
| **Brownfield** | `specify init . --here --force` + shell scripts | Already in your repo. Just commit the Markdown files. |

Spec-Kit is the right choice if you want the full structured artifact pipeline with per-feature directories, branch management, and the complete `/speckit.*` command suite. spec-kit-native is the right choice if you want SDD-quality planning with minimal friction using the tools your team already has.

## Why Not a Custom Planning Agent?

The VS Code [Context Engineering Guide](https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide#_step-2-create-implementation-plan) shows how to create a custom `plan.agent.md` for teams that want a fully customized planning workflow. That's a valid approach for advanced teams. I deliberately chose not to do that. Instead, I enhance the built-in Plan agent via instruction files. Here's why:

- **The built-in Plan agent gets updates automatically.** When the VS Code team improves Plan mode (new subagent capabilities, better clarifying questions, new plan format), your team gets those improvements for free. A custom agent freezes your workflow at the version you wrote it.
- **Instructions compose with the built-in agent.** The `sdd-planning.instructions.md` adds SDD rigor (uncertainty markers, phase gates, what/how separation) on top of whatever the Plan agent does. When the Plan agent gets better, the instructions still apply. This is composition, not replacement.
- **One fewer file to manage.** A custom planning agent is another thing to maintain and potentially conflict with the built-in one.

The VS Code guide's approach makes sense for teams that want total control over the planning workflow. This repo's approach makes sense for teams that want SDD rigor with minimal maintenance, which is most teams.

<details>
<summary><strong>How the built-in Plan agent actually works under the hood</strong></summary>

The built-in Plan agent is itself a custom agent. The [planAgentProvider.ts](https://github.com/microsoft/vscode-copilot-chat/blob/master/src/extension/agents/vscode-node/planAgentProvider.ts) code in the VS Code Copilot Chat extension dynamically generates the Plan agent definition at runtime. It builds the agent body (instructions, workflow phases, plan style guide) programmatically based on your VS Code settings (like whether askQuestions is enabled, whether the Explore subagent is enabled, what model is configured). It then writes it to a cache directory as `Plan.agent.md`.

The Plan agent is not a static file shipped with VS Code. It's generated by the extension code each time your settings change. That's why it can adapt to feature flags and experiments. The file follows the exact same `.agent.md` format that you'd use for your own custom agents.

This means the "magic" of Plan mode is just a well-crafted `.agent.md` file with a 4-phase workflow (Discovery -> Alignment -> Design -> Refinement), subagent research via `runSubagent`, clarifying questions via `askQuestions`, and handoffs to implementation. The only thing special about it is that the platform generates and maintains it for you.

When you add instruction files to your repo, the Plan agent reads them and incorporates them into its workflow. You're not replacing the agent. You're giving it better context to work with. That's why this approach of enhancing the built-in agent via instructions works. You get the best of both worlds: the platform's evolving agent plus your team's specific SDD rigor.

Relevant source code:

- [planAgentProvider.ts](https://github.com/microsoft/vscode-copilot-chat/blob/master/src/extension/agents/vscode-node/planAgentProvider.ts) - The code that generates the Plan agent in VS Code.
- [agentTypes.ts](https://github.com/microsoft/vscode-copilot-chat/blob/master/src/extension/agents/vscode-node/agentTypes.ts) - Agent configuration types and defaults in VS Code.

</details>

## Why Not Just Use GitHub Copilot Memory?

GitHub Copilot's [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) stores tightly scoped pieces of information that GitHub Copilot deduces as it works on your repository. Memories are citation-backed, validated against the current codebase before use, and shared across GitHub Copilot features (coding agent, code review, GitHub Copilot CLI). It's a genuinely useful feature, but consider:

- **It requires GitHub.com repos.** Memories are currently used by GitHub Copilot coding agent, GitHub Copilot code review, and GitHub Copilot CLI when working on repositories hosted on GitHub.com. If your team uses Azure DevOps Git, Bitbucket, or GitLab, [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) is not available to you.
- **Memories expire after 28 days.** Your architectural principles don't change every 28 days. Instruction files are permanent. (Memories that are validated and reused may be refreshed, but there's no guarantee.)
- **Transparency matters.** Instruction files are Markdown in your repo. You can `git diff` them, PR-review them, see exactly what the AI has been told. [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) abstracts context to a platform you can't easily inspect. For enterprise software development where context determines the quality of every AI interaction, you want that context in your face. As engineers, there's some work to accept. Managing instruction files is not a big deal when AI is writing the code for you.
- **You control what the AI is told.** With instruction files, a human decides what context is included. With [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory), memories are deduced automatically by GitHub Copilot as it works, and the system decides what to retain. Both are valid, but for teams that need accountability, explicit is better than implicit.

[GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) and instruction files are complementary, not competing. Memory captures operational patterns deduced from GitHub Copilot activity. Instructions capture strategic intent you deliberately author.

## The Bigger Picture: Context Engineering

Spec-Driven Development is part of a broader shift in software engineering. The bottleneck is no longer writing code. It's giving AI the context to write the right code.

> The bottleneck is context. Experienced developers carry context around like muscle memory: the architectural decisions that shaped the system, the conventions the team agreed on, the business logic that only lives in someone's head from a meeting three months ago. A new team member struggles not because they can't code, but because they lack context. Now think about coding agents. Every session is a new hire. Every time an agent spins up, it starts from zero. No muscle memory, no hallway conversations, no institutional knowledge. It has only what you give it.
>
> [Patrick Debois, The Context Development Lifecycle](https://tessl.io/blog/context-development-lifecycle-better-context-for-ai-coding-agents)

Context authoring IS specification work. Whether you call them skills, instructions, rules, or specs, you're doing the same thing: making implicit knowledge explicit so AI can act on it.

> Good context engineering means finding the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome.
>
> [Anthropic, Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

More context isn't better context. Overloading prompts leads to [context poisoning, distraction, confusion, and clash](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html). That's why agent skills (which load on-demand) work better than always-on instructions for planning workflows. The `/specify` skill loads only when you need it. The rest of the time, GitHub Copilot behaves normally.

> The teams that win in the agent era won't be the ones with the best models. They'll be the ones with the best context: generated, evaluated, distributed, and continuously improved.
>
> [Patrick Debois, The Context Development Lifecycle](https://tessl.io/blog/context-development-lifecycle-better-context-for-ai-coding-agents)

### Further Reading

- [Context Engineering Guide (VS Code)](https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide) - **The VS Code team's official guide to context engineering.** Describes the exact 3-step workflow this repo implements. The strongest validation of this approach.
- [The Context Development Lifecycle (Patrick Debois)](https://tessl.io/blog/context-development-lifecycle-better-context-for-ai-coding-agents) - Why context is the new bottleneck and how to treat it as an engineering artifact.
- [Effective Context Engineering for AI Agents (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Strategies for curating and managing context in agentic systems.
- [How Long Contexts Fail (Drew Breunig)](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) - Context poisoning, distraction, confusion, and clash.
- [How to Fix Your Context (Drew Breunig)](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html) - Tool loadouts, context quarantine, pruning, summarization, offloading.
- [The Rise of Spec Driven Development (Drew Breunig)](https://www.dbreunig.com/2026/02/06/the-rise-of-spec-driven-development.html) - Validates SDD as a methodology.
- [Spec-Driven Development with AI (GitHub Blog)](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) - The original announcement.
- [Spec-Driven Development & Spec-Kit (Microsoft Developer Blog)](https://developer.microsoft.com/blog/spec-driven-development-spec-kit) - Microsoft's take on SDD.
- [Building an Agentic Memory System for GitHub Copilot (GitHub Blog)](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/) - Engineering blog on how [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) works under the hood.

## How This Maps to Spec-Kit

This section documents every Spec-Kit command and template, what I captured, what I intentionally skipped, and why. Every omission is justified with a link to the native GitHub Copilot feature that replaces it.

```mermaid
flowchart LR
    A["copilot-instructions.md<br/>(always-on constitution)"] --> B["/plan<br/>(enhanced by sdd-planning.instructions.md)"]
    B --> C["Implementation<br/>(Start Implementation button)"]
    D["/specify skill<br/>(opt-in, on-demand)"] --> B
    style A fill:#2d6a4f,color:#fff
    style B fill:#1b4332,color:#fff
    style C fill:#40916c,color:#fff
    style D fill:#52b788,color:#000
```

### Spec-Kit Commands: What I Captured and What I Skipped

<details>
<summary><strong>Click to expand the full command mapping</strong></summary>

| Spec-Kit Command | What It Does | spec-kit-native Equivalent | Status |
| --- | --- | --- | --- |
| `/speckit.specify` | Creates structured feature spec | `/specify` skill ([SKILL.md](example/.github/skills/specify/SKILL.md)) | **Captured.** Max 3 `[NEEDS CLARIFICATION]` markers, prioritized user stories, Given/When/Then acceptance scenarios, MUST requirements, tech-agnostic success criteria, reasonable defaults, 9-category ambiguity scan, validation workflow, clarification table format. |
| `/speckit.plan` | Creates implementation plan | `sdd-planning.instructions.md` enhancing native `/plan` | **Captured.** Uncertainty handling, what/how separation, structured plan sections, quality gates, constitution awareness. Plan mode's [Explore subagent](https://github.com/microsoft/vscode-copilot-chat/blob/master/src/extension/agents/vscode-node/planAgentProvider.ts) reads the codebase automatically, which Spec-Kit does not do. |
| `/speckit.constitution` | Creates project constitution | VS Code's built-in [`/init`](https://code.visualstudio.com/docs/copilot/customization/custom-instructions#_use-the-init-slash-command) + the example `copilot-instructions.md` | **Handled natively.** `/init` already [analyzes your codebase and generates copilot-instructions.md](https://github.com/microsoft/vscode-copilot-chat/blob/master/assets/prompts/init.prompt.md). I provide an example constitution template and the `/createSddSetup` bootstrapper enhances whatever `/init` produces. |
| `/speckit.clarify` | Asks clarification questions on spec | Built into `/specify` skill (step 6) + Plan mode's native [askQuestions tool](https://code.visualstudio.com/docs/copilot/agents/planning#_how-to-plan-a-task) | **Captured.** The `/specify` skill includes a 9-category ambiguity scan and presents clarification questions in table format. Plan mode also asks clarifying questions natively during the Alignment phase. No separate command needed. |
| `/speckit.tasks` | Generates task list from plan | Plan mode's native [todo list](https://code.visualstudio.com/docs/copilot/agents/planning#_track-progress-with-the-todo-list) + structured steps with dependencies | **Skipped (handled natively).** When Spec-Kit was created, Plan mode had no todo list feature. Now it [breaks down requests into individual tasks and updates automatically as the AI completes each step](https://code.visualstudio.com/docs/copilot/agents/planning#_track-progress-with-the-todo-list). Plan output already includes steps with dependency markers, parallel/blocking annotations, and verification criteria. |
| `/speckit.implement` | Executes tasks from plan | Plan mode's ["Start Implementation" handoff button](https://code.visualstudio.com/docs/copilot/agents/planning#_how-to-plan-a-task) | **Skipped (handled natively).** Plan mode has a built-in "Start Implementation" button that hands the plan to the coding agent. You can choose to implement in the same session, or hand off to a [background agent](https://code.visualstudio.com/docs/copilot/agents/background-agents) or [cloud agent](https://code.visualstudio.com/docs/copilot/agents/cloud-agents). |
| `/speckit.analyze` | Cross-artifact consistency check | Not replicated | **Skipped (not applicable).** This command checks consistency across `spec.md`, `plan.md`, and `tasks.md` files. Since I don't generate separate artifact files (plans live in Plan mode's session), there are no artifacts to cross-check. The Plan agent maintains consistency within a single session context. |
| `/speckit.checklist` | Custom domain checklists ("unit tests for English") | Not replicated | **Skipped (partially handled natively).** The "unit tests for English" concept is clever, but Plan mode's [todo list](https://code.visualstudio.com/docs/copilot/agents/planning#_track-progress-with-the-todo-list) now tracks progress, and the [askQuestions tool](https://code.visualstudio.com/docs/copilot/agents/planning#_how-to-plan-a-task) catches ambiguities during planning. Enterprise teams also have their own quality gates (PR reviews, work item templates). If you want this, you can ask `/plan` to include a quality checklist in its output. |

</details>

### Spec-Kit Templates: What I Captured and What I Skipped

<details>
<summary><strong>Click to expand the full template mapping</strong></summary>

| Template | spec-kit-native Equivalent | Status |
| --- | --- | --- |
| [spec-template.md](https://github.com/github/spec-kit/blob/master/templates/spec-template.md) | [skills/specify/spec-template.md](example/.github/skills/specify/spec-template.md) | **Captured.** All sections: user scenarios, requirements, success criteria, edge cases, key entities, assumptions. |
| [plan-template.md](https://github.com/github/spec-kit/blob/master/templates/plan-template.md) | Concepts baked into [sdd-planning.instructions.md](example/.github/instructions/sdd-planning.instructions.md) | **Captured.** Technical context, constitution check, project structure, complexity tracking are represented as plan structure requirements in the instructions file. |
| [constitution-template.md](https://github.com/github/spec-kit/blob/master/templates/constitution-template.md) | [copilot-instructions.md](example/.github/copilot-instructions.md) example | **Captured.** Principles pattern, governance section, and customization guidance. |
| [tasks-template.md](https://github.com/github/spec-kit/blob/master/templates/tasks-template.md) | Not replicated | **Skipped (handled natively).** Plan mode generates steps with [task IDs, dependencies, parallel markers, and phase grouping](https://code.visualstudio.com/docs/copilot/agents/planning#_how-to-plan-a-task) natively. The [todo list feature](https://code.visualstudio.com/docs/copilot/agents/planning#_track-progress-with-the-todo-list) tracks completion. |
| [checklist-template.md](https://github.com/github/spec-kit/blob/master/templates/checklist-template.md) | Not replicated | **Skipped.** See `/speckit.checklist` justification above. |
| [agent-file-template.md](https://github.com/github/spec-kit/blob/master/templates/agent-file-template.md) | Not applicable | **N/A.** This repo uses native VS Code [custom agent](https://code.visualstudio.com/docs/copilot/customization/custom-agents), [skill](https://code.visualstudio.com/docs/copilot/customization/agent-skills), and [instruction](https://code.visualstudio.com/docs/copilot/customization/custom-instructions) formats directly. |

</details>

### Key Prompt Engineering Patterns

These are the specific techniques from Spec-Kit's templates that make LLM output better. I captured all of them.

| Pattern | In Spec-Kit | In spec-kit-native | Where |
| --- | --- | --- | --- |
| `[NEEDS CLARIFICATION]` markers | Max 3, with impact prioritization | Same rules | SKILL.md + sdd-planning.instructions.md |
| Reasonable defaults list | Auth, data retention, perf, error handling, integration | Same list | SKILL.md |
| Separation of what/how | Spec = no tech, plan = tech | Same principle | Both files |
| Quality gates | Simplicity Gate, Anti-Abstraction Gate, Integration-First Gate | Complexity justification checklist | sdd-planning.instructions.md |
| Clarification table format | Option / Answer / Implications columns | Same format | SKILL.md |
| Success criteria guidelines | Measurable, tech-agnostic, user-focused, verifiable with good/bad examples | Same criteria with same examples | SKILL.md |
| 9-category ambiguity scan | Functional scope, domain/data, UX flow, non-functional, integration, edge cases, constraints, terminology, completion signals | Same categories | SKILL.md |
| Constitution compliance | Read constitution, verify, document deviations | Reference copilot-instructions.md, document deviations | sdd-planning.instructions.md |
| "Think like a tester" | Every vague requirement should fail testability check | Same principle | SKILL.md |

## Other SDD Tools and Approaches

If you want to explore Spec-Driven Development beyond what this repo offers, here are other tools and approaches worth knowing about:

| Tool | What It Is | Link |
| --- | --- | --- |
| [Spec-Kit](https://github.com/github/spec-kit) | The original. GitHub's SDD toolkit with a Python CLI, prompt templates, and a full artifact pipeline. Where this project's ideas come from. | [GitHub](https://github.com/github/spec-kit) |
| [Kiro](https://kiro.dev/) | An IDE from AWS that has SDD built-in as a first-class feature. Takes natural language prompts, generates requirements in EARS notation, creates architectural designs, and produces implementation plans with discrete tasks. Has a CLI too. | [kiro.dev](https://kiro.dev/) |
| [Tessl](https://tessl.io/) | An AI-native development platform with a registry of agent skills ("tiles"). Has a dedicated [SDD tile](https://docs.tessl.io/use/spec-driven-development-with-tessl) that teaches agents to ask questions first, write specs before code, and pause for approval before implementing. | [tessl.io](https://tessl.io/) |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec/) | Community-driven SDD framework. TypeScript-based, brownfield-first approach. | [GitHub](https://github.com/Fission-AI/OpenSpec/) |
| [spec2cloud](https://github.com/EmeaAppGbb/spec2cloud) | Microsoft EMEA GBB's multi-agent SDD workflow for Azure, built entirely on native GitHub Copilot custom agents and prompt files. | [GitHub](https://github.com/EmeaAppGbb/spec2cloud) |
| [coordinated-agent-team](https://github.com/q3ok/coordinated-agent-team) | A community-built 12-agent orchestration system for spec-driven delivery. All prompts, no code. Proves the "all Markdown" thesis at the maximalist end. | [GitHub](https://github.com/q3ok/coordinated-agent-team) |
