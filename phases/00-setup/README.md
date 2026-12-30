# 🧭 00 · Set up your learning space

**Start here** · No prerequisites. Allow one week including a diagnostic and time to fix access problems. You will trace a task from the syllabus to the board and learn what counts as evidence.

```mermaid
flowchart TD
  A["Choose a lesson ID"]:::c0
  B["Find its issue"]:::c1
  C["Open its board card"]:::c2
  D["Record evidence"]:::c3
  E["Plan a retry"]:::c4
  A --> B --> C
  C --> D
  D -.-> E
  E -.-> B
  classDef c0 fill:#DBEAFE,stroke:#2563EB,color:#111827,stroke-width:2px
  classDef c1 fill:#EDE9FE,stroke:#7C3AED,color:#111827,stroke-width:2px
  classDef c2 fill:#FEF3C7,stroke:#B45309,color:#111827,stroke-width:2px
  classDef c3 fill:#CCFBF1,stroke:#0F766E,color:#111827,stroke-width:2px
  classDef c4 fill:#FCE7F3,stroke:#BE185D,color:#111827,stroke-width:2px
```

### P00-L01 · Verify the workspace

**15 min · Start with a question.** If you switch computers tomorrow, where will you find your next exercise?

The [syllabus](../../SYLLABUS.md) defines the sequence. The [board](https://github.com/users/Anushka7769/projects/3/views/1) shows work in motion. [Current state](../../CURRENT_STATE.md) saves what you can explain. An upload proves a file exists. Only a fresh attempt shows what you learned.

1. Open the syllabus and locate P01-L01. Predict what the first Python exercise needs.
2. Open [Resources](../../RESOURCES.md) and locate PY. Check the tutor guide and session template from the dashboard.
3. Close those tabs. From the dashboard alone, find your next action and the board again.

**Solo challenge** · Match three questions to the correct page. What comes after Python? Which task is active? What did I struggle with? Explain why a green commit check cannot answer the last question.

<details><summary>Check your map</summary>

Syllabus → Data Processing. Board → In Progress. Current state → gaps. A commit check only tests the conditions it was configured to check.

</details>

- [ ] I can locate all three without help and record a working link for each.

[Home](../../README.md) · [Next · P00-L02](#p00-l02--trace-an-issue) · [GitHub guide to project items](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-items-in-your-project/adding-items-to-your-project)

### P00-L02 · Trace an issue

**20 min · Requires P00-L01.** Learn to connect one task to one card. Think of a library book and its catalogue entry. Moving the card changes how you track the work. The issue still holds the discussion.

1. Search [Issues](https://github.com/Anushka7769/AI-enabled-software-engineering-roadmap/issues) for P00-L02 in both open and closed results. Reuse the exact match. Only create it if missing.
2. Compare the issue number with its [board](https://github.com/users/Anushka7769/projects/3/views/1) card. Check the repository as numbers repeat across repositories. If missing, use Add item and paste the issue URL once.
3. When you start, use In Progress. Write a one-line prediction and compare it with what happened. Keep unfinished tasks open.

**Solo challenge** · A card exists but the exercise fails. Which status fits? What evidence would let you close it? Try finding the same issue from its milestone.

<details><summary>Check your decision</summary>

Use In Progress while fixing it. Show your successful retry and explain the original failure. Making another card would split the evidence.

</details>

- [ ] I found one matching issue and card and can explain when to use Done.

[Previous · P00-L01](#p00-l01--verify-the-workspace) · [GitHub issue guide](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue) · [Next · Diagnostic](P00-A01.md)

[Home](../../README.md) · [Phase 01 →](../01-python/)
