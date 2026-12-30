# MP01 · Automated Report Generator

A club treasurer spends every week adding receipts by hand. Build the smallest demonstration you can explain using **Python and Pandas**.

## 🧩 What to build

```mermaid
flowchart TD
  A["CSV rows"]:::c0
  B["Validate amounts"]:::c1
  C["Group by category"]:::c2
  D["Write a summary"]:::c3
  A --> B --> C --> D
  classDef c0 fill:#DBEAFE,stroke:#2563EB,color:#111827,stroke-width:2px
  classDef c1 fill:#EDE9FE,stroke:#7C3AED,color:#111827,stroke-width:2px
  classDef c2 fill:#FEF3C7,stroke:#B45309,color:#111827,stroke-width:2px
  classDef c3 fill:#CCFBF1,stroke:#0F766E,color:#111827,stroke-width:2px
```

Use integer cents. Flag missing categories and invalid amounts. Preserve the input.

## 🛠️ Implementation

- [ ] Create one synthetic input and predict the output by hand.
- [ ] Implement and explain the step **CSV rows**.
- [ ] Implement and explain the step **Validate amounts**.
- [ ] Implement and explain the step **Group by category**.
- [ ] Implement and explain the step **Write a summary**.
- [ ] Demonstrate a failure and explain how to recover.

## 🧪 Acceptance test

Two travel rows of 120 and 80 cents give 200. A blank amount is reported separately. Running twice gives identical totals.

Submit source, a sample input and output, automated tests and a [short README](../../templates/PROJECT_README.md) with run steps, test results and limitations. Use local mocks first. Live model calls may cost money. Keep secrets and private records out of Git.

[Home](../../README.md) · [Phase guide](../../phases/02-data-processing/)
