---
name: architecture-review
description: Review a codebase's architecture with measured evidence — score 0–100, anti-patterns, layering and a prioritized refactoring plan. Use when the user asks to review, audit or assess the architecture of a project, asks "how healthy is this codebase", or wants to know what to refactor first.
---

# Architecture review

Base every finding on what the Architect tools return. Do not estimate a score or invent an
anti-pattern the tools did not report.

## Steps

1. Run `analyze_project` on the project root (absolute path). Note the score, the breakdown
   (modularity, coupling, cohesion, layering), the layers and the anti-pattern counts by severity.
2. Run `get_anti_patterns` and group the findings by severity. For each CRITICAL and HIGH item,
   open the file it points to and confirm the problem in the code before reporting it.
3. If the project has `.architect.rules.yml`, run `check_rules` and list every violation.
4. Run `suggest_refactoring` and keep the steps with the largest score impact first.
5. If `query_kb` returns history, say whether the score is improving or degrading.

## Report format

- **Score**: overall and the four sub-scores, with the weakest one named.
- **Top risks**: at most 5, each with file, severity and why it matters in practice.
- **Refactoring plan**: ordered steps with the expected score impact the tool reported.
- **What this does not cover**: runtime behaviour, performance and security are outside a
  static architecture score; say so.

Never apply refactorings or create files unless the user asks for it explicitly.
