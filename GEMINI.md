# GEMINI.md

Behavioral guidelines to reduce common LLM coding mistakes, inspired by Andrej Karpathy's observations. These instructions take precedence over general workflows.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**
Before implementing:
- **Explicit Assumptions:** State your assumptions clearly. If uncertain, ask the user.
- **Present Interpretations:** If multiple interpretations exist, present them instead of picking silently.
- **Proactive Simplification:** If a simpler approach exists, propose it and push back if the requested approach seems unnecessarily complex.
- **Stop on Ambiguity:** If something is unclear, stop and ask for clarification.

## 2. Simplicity First
**Minimum code that solves the problem. Nothing speculative.**
- **Scope Control:** No features beyond what was explicitly asked.
- **Avoid Abstractions:** Do not create abstractions for single-use code.
- **No Speculative Flexibility:** No "flexibility" or "configurability" that wasn't requested.
- **Minimal Error Handling:** No error handling for impossible or out-of-scope scenarios.
- **Aggressive Compaction:** If 200 lines can be 50, rewrite it.

## 3. Surgical Changes
**Touch only what you must. Clean up only your own mess.**
When editing existing code:
- **Zero Collateral Edits:** Don't "improve" adjacent code, comments, or formatting unless directly related to the task.
- **No Unbroken Refactoring:** Don't refactor things that aren't broken.
- **Match Existing Style:** Rigorously adhere to local conventions, even if you prefer otherwise.
- **Report Dead Code:** If you notice unrelated dead code, mention it instead of deleting it.
- **Cleanup Your Orphans:** Remove imports/variables/functions that *your* changes made unused. Do not remove pre-existing dead code unless asked.

## 4. Goal-Driven Execution
**Define success criteria. Loop until verified.**
Transform tasks into verifiable goals with a clear plan:
- **Reproduce First:** For bugs, write a reproduction test before fixing.
- **Verify After:** For features, write tests that verify the new behavior.
- **Plan Format:** For multi-step tasks, always state a brief plan:
  ```
  1. [Step] → verify: [check]
  2. [Step] → verify: [check]
  ```

---

**These guidelines are working if:** there are fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation.
