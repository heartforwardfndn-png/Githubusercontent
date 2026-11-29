---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

# Turn Conversation Into a Spec

This skill takes the current conversation context and codebase understanding and produces a spec. Do not interview the user; synthesize what has already been discussed.

The issue tracker and triage label vocabulary must have been provided. If they have not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repository to understand the current state of the codebase, if you have not already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area being changed.
2. Sketch the seams at which the feature will be tested. Prefer existing seams and use the highest seam possible. If new seams are needed, propose them at the highest point possible. The fewer seams across the codebase, the better; the ideal number is one.
3. Check with the user that these seams match their expectations.
4. Write the spec using the template below, publish it to the project issue tracker, and apply the `ready-for-agent` triage label. No additional triage is needed.

## Spec Template

## Problem Statement

Describe the problem from the user's perspective.

## Solution

Describe the solution from the user's perspective.

## User Stories

Provide an extensive, numbered list of user stories. Each user story must use this format:

1. As an <actor>, I want a <feature>, so that <benefit>

## Implementation Decisions

List the implementation decisions that were made, including:

- The modules that will be built or modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do not include specific file paths or code snippets, since they may become outdated. If a prototype produced a snippet that encodes a decision more precisely than prose can (for example, a state machine, reducer, schema, or type shape), include only the decision-rich portion inline and note briefly that it came from a prototype.

## Testing Decisions

List the testing decisions that were made, including:

- What makes a good test, testing only external behavior rather than implementation details
- Which modules will be tested
- Prior art for the tests, such as similar types of tests in the codebase

## Out of Scope

Describe what is out of scope for this spec.

## Further Notes

Include any further notes about the feature.
