---
name: ai-code-quality-gate
description: Gate AI-written changes on architecture before they are merged — compare the score and anti-patterns before and after a change, and block regressions. Use when reviewing a PR or a branch produced by an AI agent, or when the user asks whether a change made the architecture better or worse.
---

# Quality gate for AI-written code

The agent that wrote a change should not be the one that approves it. This skill gives the
reviewer an objective architecture signal to decide with.

## Steps

1. Identify the base and the change (for example `main` and the PR branch). Check out the base
   in a separate worktree or directory so both can be analyzed.
2. Run `get_score` and `get_anti_patterns` on the base, then on the change.
3. Compare:
   - overall score and each sub-score (modularity, coupling, cohesion, layering);
   - anti-patterns that are new in the change, by severity;
   - `check_rules` violations, if the repo has `.architect.rules.yml`.
4. Verdict:
   - **Block** if any new CRITICAL anti-pattern appears, any governance rule is violated, or
     the overall score drops by more than 3 points.
   - **Pass with notes** for new MEDIUM/LOW findings or a drop of 3 points or less.
   - **Pass** when nothing got worse.
5. Write the verdict with the numbers before and after and the files behind each new finding.

The thresholds above are defaults. If the repository documents its own, use those and say so.
A static score is one input to a review, not a replacement for tests or for a human reviewer.
