---
name: Spec-Driven Development (SDD) Planning Enhancement
description: Enhances Plan mode and implementation planning with Spec-Driven Development rigor. Adds uncertainty markers, phase gates, separation of what from how, and structured verification steps to plan output.
applyTo: '**'
---

<!--
  Adapted from GitHub's Spec-Kit (MIT License)
  https://github.com/github/spec-kit
  Source: https://github.com/github/spec-kit/blob/main/templates/commands/plan.md
  Source: https://github.com/github/spec-kit/blob/main/templates/plan-template.md

  This instructions file enhances GitHub Copilot's Plan mode (/plan) with
  Spec-Driven Development (SDD) rigor. It is always-on and applies automatically
  to every GitHub Copilot interaction where planning or implementation design
  is relevant. No new commands to learn. Just use /plan normally.
-->

# Spec-Driven Development (SDD) Planning Instructions

When creating implementation plans, working in Plan mode, or helping the user design a feature, apply the following constraints and structure to produce higher-quality, more rigorous plans.

## Uncertainty Handling

- Mark genuinely ambiguous or underspecified requirements with `[NEEDS CLARIFICATION: specific question]`.
- Limit to a maximum of 3 `[NEEDS CLARIFICATION]` markers per plan. For anything beyond that, make an informed guess based on context and industry standards, and document the assumption.
- Prioritize clarifications by impact: scope > security/privacy > user experience > technical details.
- Do not guess when the choice significantly impacts feature scope, has multiple reasonable interpretations with different implications, or lacks any reasonable default.

## Separation of What from How

- When the user describes a feature, first focus on WHAT they need and WHY before jumping to HOW to implement it.
- Specifications should be technology-agnostic where possible. Requirements should be testable without knowing the implementation.
- Only introduce implementation details (tech stack, frameworks, APIs) after the requirements are clear.

## Plan Structure

When producing an implementation plan, include these sections:

1. **Summary**: What is being built and why (1-2 sentences).
2. **Requirements**: What the system must do, written as testable statements. Mark unknowns with `[NEEDS CLARIFICATION]`.
3. **Technical Context**: Language, dependencies, storage, testing framework, platform, constraints. Mark unknowns.
4. **Steps**: Implementation steps with explicit dependencies. Mark which steps can run in parallel vs. which block on prior steps. For plans with many steps, group into named phases that are each independently verifiable.
5. **Verification**: Specific, testable criteria for validating the implementation. Include both automated and manual verification steps. Be concrete, not generic.
6. **Decisions**: Document architectural choices, assumptions made, and scope boundaries (what's included and what's deliberately excluded).

## Quality Gates

Before finalizing a plan, verify:

- [ ] No speculative or "might need" features. Everything traces to a concrete requirement.
- [ ] All phases have clear prerequisites and deliverables.
- [ ] Complexity is justified. If the plan involves more than 3 major components, document why simpler alternatives were rejected.
- [ ] Success criteria are measurable and technology-agnostic.

## Constitution Awareness

- Read and reference the project's `copilot-instructions.md` (if present) for architectural principles, conventions, and non-negotiables.
- Ensure the plan does not violate any principles stated in `copilot-instructions.md`.
- If a plan requires deviating from established principles, explicitly document the deviation and rationale.

## When Not to Apply

- For quick questions, explanations, or simple bug fixes, these constraints are not relevant. Apply them when the user is planning, designing, or specifying a feature.
