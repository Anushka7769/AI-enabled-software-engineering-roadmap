# MP03 · AI Business Report Agent

A manager needs a draft report while retaining control over publication. Build the smallest demonstration you can explain using **Python, MP01 functions and a mock tool-calling model**.

## 🧩 What to build

```mermaid
flowchart TD
  A["Report request"]:::c0
  B["Validate tool input"]:::c1
  C["Run MP01"]:::c2
  D["Review draft"]:::c3
  A --> B --> C --> D
  classDef c0 fill:#DBEAFE,stroke:#2563EB,color:#111827,stroke-width:2px
  classDef c1 fill:#EDE9FE,stroke:#7C3AED,color:#111827,stroke-width:2px
  classDef c2 fill:#FEF3C7,stroke:#B45309,color:#111827,stroke-width:2px
  classDef c3 fill:#CCFBF1,stroke:#0F766E,color:#111827,stroke-width:2px
```

Allow only a read-only totals tool. Validate a structured result. Stop after two calls. Require human approval before any export.

## 🛠️ Implementation

- [ ] Create one synthetic input and predict the output by hand.
- [ ] Implement and explain the step **Report request**.
- [ ] Implement and explain the step **Validate tool input**.
- [ ] Implement and explain the step **Run MP01**.
- [ ] Implement and explain the step **Review draft**.
- [ ] Demonstrate a failure and explain how to recover.

## 🧪 Acceptance test

Check a known total against MP01. Reject unknown tool names. Simulate a timeout and a rejected draft. Neither should create an export.

Submit source, a sample input and output, automated tests and a [short README](../../templates/PROJECT_README.md) with run steps, test results and limitations. Use local mocks first. Live model calls may cost money. Keep secrets and private records out of Git.

[Home](../../README.md) · [Phase guide](../../phases/07-ai-agents/)
