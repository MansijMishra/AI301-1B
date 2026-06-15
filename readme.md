# Contribution [#]: [Issue Title]

**Contribution Number:** [1 / 2 / 3]  
**Student:** Mansij Mishra 
**Issue:** https://github.com/orthogonalhq/nous-core/issues/289  
**Status:** [Phase I / Phase II / Phase III / Phase IV] [In Progress / Complete]

---

## Why I Chose This Issue

I chose [issue #289 (Adapter: OpenCode)](https://github.com/orthogonalhq/nous-core/issues/289) because I want to learn more about AI agents and, specifically, how agent frameworks integrate with external coding tools. The task is to implement an `AgentAdapter` for OpenCode — a bridge that lets the Nous-Core agent system drive OpenCode's terminal, VS Code, and desktop interfaces. That sits right at the intersection of agent orchestration and real-world tool integration, which is exactly the area I'm trying to grow in.

It also makes a strong starting point. It's labeled a "good first issue," and the work is well-scoped: I implement the existing `AgentAdapter` contract (prepare, execute, captureTrace, captureSideEffects, collectArtifacts, cleanup) without touching the core interface or shared schemas, following the patterns already established in `claude-adapter.ts` and `codex-adapter.ts`. Having concrete reference implementations to model against means I can focus my energy on understanding *how* an agent adapter works — how an agent's execution gets prepared, run, traced, and cleaned up — rather than designing the abstraction from scratch. By the end I hope to come away with a solid mental model of agent integration patterns, the adapter pattern in a real codebase, and the surrounding tooling (TypeScript, Zod validation, and the project's testing conventions).

---

## Understanding the Issue

### Problem Description

[In your own words, what's broken or missing?]

### Expected Behavior

[What should happen?]

### Current Behavior

[What actually happens?]

### Affected Components

[Which parts of the codebase are involved?]

---

## Reproduction Process

### Environment Setup

1. Clone my fork of `nous-core` and navigate into the repository.
2. Install dependencies with `pnpm install` at the repository root.
3. Confirm the local setup by running `pnpm vitest run` from the root of `nous-core`.
4. Use the same Node.js version configured for the project if available.

### Steps to Reproduce

1. Checkout the branch containing the Phase II work in my fork.
2. Run the test suite for adapter implementations with `pnpm vitest run --run self/**/*.test.ts` or the existing adapter-related test command.
3. Inspect the output for the OpenCode adapter failure or missing adapter implementation.
4. Open the adapter registry and verify that `OpenCode` is not yet implemented or registered alongside `Claude` and `Codex`.
5. Confirm that the observed behavior matches issue #289: the `AgentAdapter` contract is not fulfilled for OpenCode.

### Reproduction Evidence

- **Branch with reproduction/implementation:** https://github.com/your-username/nous-core/tree/<branch-name>
- **Screenshots/logs:** N/A
- **My findings:** The issue is reproducible by running the adapter test suite and inspecting adapter registration. The OpenCode adapter is missing the required lifecycle methods, and existing tests or task definitions currently do not cover it.

---

## Solution Approach

### Analysis

The root cause is that the OpenCode integration is missing a concrete `AgentAdapter` implementation. The adapter contract requires lifecycle methods like `prepare`, `execute`, `captureTrace`, `captureSideEffects`, `collectArtifacts`, and `cleanup`, which are already implemented for other adapters but not for OpenCode.

### Proposed Solution

Implement a dedicated `OpenCodeAgentAdapter` by modeling it after the existing `claude-adapter.ts` and `codex-adapter.ts` implementations. Ensure the adapter is registered in the system and add targeted tests to validate its lifecycle behavior.

### Implementation Plan

- Understand: The issue is caused by a missing OpenCode adapter implementation in the Nous-Core agent adapter layer.
- Match: Use the existing `Claude` and `Codex` adapter implementations as a pattern for lifecycle methods and registration.
- Plan:
  1. Add a new `open-code-adapter.ts` file implementing the `AgentAdapter` contract.
  2. Implement `prepare`, `execute`, `captureTrace`, `captureSideEffects`, `collectArtifacts`, and `cleanup` for OpenCode.
  3. Register the new adapter in the adapter factory or registry used by the agent system.
  4. Add or update tests to cover OpenCode adapter behavior and ensure it passes with the current suite.
  5. Run `pnpm vitest run` and verify the fix.
- Implement: Work from my fork branch and commit changes incrementally.
- Review: Check that the adapter follows project conventions, uses TypeScript types correctly, and includes sufficient test coverage.
- Evaluate: Verify with unit and integration tests, plus a successful `pnpm vitest run` and any existing OpenCode-related workflow validation.

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
