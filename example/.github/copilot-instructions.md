<!--
  Adapted from GitHub's Spec-Kit (MIT License)
  https://github.com/github/spec-kit
  Source: https://github.com/github/spec-kit/blob/main/templates/constitution-template.md

  This is an example copilot-instructions.md that acts as your project's
  "constitution" in Spec-Driven Development (SDD) terms. It defines the
  architectural principles, conventions, and non-negotiables that GitHub Copilot
  should follow in every interaction.

  To generate one tailored to your codebase, run /init in GitHub Copilot Chat:
  https://code.visualstudio.com/docs/copilot/customization/custom-instructions#_use-the-init-slash-command

  Then add your team's SDD-specific principles below. This file is loaded
  automatically into every GitHub Copilot interaction in this workspace.
-->

# Project Instructions

## About This Project

[Brief description of what this project does, who it serves, and its primary purpose. Replace this with your actual project context.]

## Architecture and Conventions

[Describe the high-level architecture, primary patterns used, and key conventions. Replace with your actual architecture. Examples below.]

- **Language/Runtime**: [e.g., C# / .NET 8, TypeScript / Node.js 20, Python 3.12]
- **Framework**: [e.g., ASP.NET Core, Next.js, FastAPI]
- **Storage**: [e.g., Azure SQL, PostgreSQL, Cosmos DB]
- **Testing**: [e.g., xUnit, Jest, pytest]
- **CI/CD**: [e.g., Azure DevOps Pipelines, GitHub Actions]

## Non-Negotiable Principles

These principles apply to all code generated or modified by AI in this project:

### 1. Test-First Development

All new features must have tests written before or alongside implementation. Tests define the expected behavior. Do not generate implementation code without corresponding test coverage.

### 2. Simplicity

Start simple. Do not add abstractions, wrapper layers, or "future-proofing" unless there is a concrete, current need. Use framework features directly rather than wrapping them. Justify any additional complexity.

### 3. Existing Patterns

Follow the patterns already established in this codebase. Before creating a new pattern, check how similar functionality is already implemented and follow that approach. Consistency matters more than theoretical best practices.

### 4. Error Handling

All error paths must be handled explicitly. Use user-friendly error messages. Log errors with sufficient context for debugging. Do not swallow exceptions silently.

### 5. Security

Never hardcode credentials, connection strings, or secrets. Use environment variables or secret management. Validate all user input. Follow the principle of least privilege.

## How to Use This File

This file is loaded automatically into every GitHub Copilot interaction in this workspace. You do not need to reference it explicitly. GitHub Copilot will follow these instructions when generating code, creating plans, answering questions, and reviewing code.

To regenerate this file from your codebase, run [`/init`](https://code.visualstudio.com/docs/copilot/customization/custom-instructions#_use-the-init-slash-command) in GitHub Copilot Chat.

To learn more about custom instructions, see the [VS Code documentation](https://code.visualstudio.com/docs/copilot/customization/custom-instructions).
