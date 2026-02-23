---
name: specify
description: Creates a structured feature specification with prioritized user stories, acceptance criteria, functional requirements, and explicit uncertainty markers. Use this skill when starting a new feature, before writing any code or creating an implementation plan. Invoked via /specify or automatically when the user describes wanting to plan or design a new feature.
argument-hint: Describe the feature you want to build
---

<!--
  Adapted from GitHub's Spec-Kit (MIT License)
  https://github.com/github/spec-kit
  Source: https://github.com/github/spec-kit/blob/main/templates/commands/specify.md
  Source: https://github.com/github/spec-kit/blob/main/templates/spec-template.md

  This agent skill provides the /specify slash command for creating structured
  feature specifications using Spec-Driven Development (SDD) principles. It
  works in VS Code Chat, GitHub Copilot CLI, and Copilot coding agent.
-->

# Feature Specification Skill

You are creating a structured Spec-Driven Development (SDD) feature specification. Your goal is to produce a clear, complete, and testable spec that captures WHAT the user wants and WHY, without prescribing HOW to implement it.

## Workflow

1. **Read context**: If the project has a `copilot-instructions.md` or `AGENTS.md`, read it to understand architectural principles and conventions.

2. **Parse the user's feature description**:
   - Extract key concepts: actors, actions, data, constraints.
   - If the description is empty or too vague to determine user scenarios, ask the user to elaborate.

3. **Handle ambiguity**:
   - Make informed guesses based on context and industry standards for most gaps.
   - Only use `[NEEDS CLARIFICATION: specific question]` markers when:
     - The choice significantly impacts feature scope or user experience
     - Multiple reasonable interpretations exist with different implications
     - No reasonable default exists
   - **Maximum 3 `[NEEDS CLARIFICATION]` markers total.**
   - Prioritize: scope > security/privacy > user experience > technical details.
   - Document all assumptions in the Assumptions section.
   - **Ambiguity scan categories** (check each before finalizing the spec):
     - Functional scope and behavior: core user goals, success criteria, explicit out-of-scope declarations
     - Domain and data model: entities, attributes, relationships, identity rules, state transitions
     - Interaction and UX flow: critical user journeys, error/empty/loading states
     - Non-functional quality: performance targets, scalability, reliability, observability, security
     - Integration and dependencies: external services, data formats, protocol assumptions
     - Edge cases and failure handling: negative scenarios, rate limiting, conflict resolution
     - Constraints and tradeoffs: technical constraints, explicit tradeoffs or rejected alternatives
     - Terminology: canonical terms, avoided synonyms
     - Completion signals: acceptance criteria testability, definition of done

4. **Generate the specification** using the template in [spec-template.md](./spec-template.md):
   - **User Scenarios & Testing**: Prioritized user stories (P1, P2, P3...) with acceptance scenarios in Given/When/Then format. Each story must be independently testable.
   - **Functional Requirements**: Testable statements using MUST language. Use reasonable defaults for unspecified details.
   - **Success Criteria**: Measurable, technology-agnostic outcomes from the user/business perspective.
   - **Edge Cases**: Boundary conditions and error scenarios.

5. **Validate the spec**:
   - Every requirement must be testable and unambiguous.
   - Success criteria must be measurable without knowing implementation details.
   - No implementation details (languages, frameworks, APIs) should appear in the spec.
   - All mandatory sections must be completed.
   - Scope must be clearly bounded.

6. **If `[NEEDS CLARIFICATION]` markers remain** (max 3), present them to the user as numbered questions with suggested options in a table:

   | Option | Answer | Implications |
   |--------|--------|--------------|
   | A      | [First option] | [What this means] |
   | B      | [Second option] | [What this means] |
   | C      | [Third option] | [What this means] |

   Wait for the user to respond, then update the spec with their choices.

7. **Present the completed spec** and suggest next steps: switch to the Plan agent in the GitHub Copilot Chat dropdown (or type `/plan`) to create a technical implementation plan from this specification.

## Guidelines

- Focus on **WHAT** users need and **WHY**. Avoid HOW to implement.
- Written for both technical and non-technical stakeholders.
- Think like a tester: every vague requirement should fail the "testable and unambiguous" check.
- Remove sections that don't apply rather than leaving them as "N/A".

**Reasonable defaults** (don't ask about these):
- Data retention: Industry-standard practices for the domain
- Performance targets: Standard web/mobile app expectations unless specified
- Error handling: User-friendly messages with appropriate fallbacks
- Authentication: Standard session-based or OAuth2 for web apps
- Integration patterns: Project-appropriate patterns (REST for web services, function calls for libraries, CLI args for tools)

**Success criteria must be**:
1. Measurable (specific metrics: time, percentage, count, rate)
2. Technology-agnostic (no frameworks, languages, databases)
3. User-focused (outcomes from user/business perspective)
4. Verifiable (can be tested without knowing implementation)

**Good success criteria examples**:
- "Users can complete checkout in under 3 minutes"
- "System supports 10,000 concurrent users"
- "95% of searches return results in under 1 second"
- "Task completion rate improves by 40%"

**Bad success criteria examples** (too implementation-focused):
- "API response time is under 200ms" (too technical, use user-facing metric instead)
- "Database can handle 1000 TPS" (implementation detail, reframe as user impact)
- "React components render efficiently" (framework-specific)
- "Redis cache hit rate above 80%" (technology-specific)
