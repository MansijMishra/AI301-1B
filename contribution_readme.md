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

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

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
