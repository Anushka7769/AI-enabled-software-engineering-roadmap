# MP02 · AI Document Assistant

A student needs to locate a rule in a small collection of permitted notes. Build the smallest demonstration you can explain using **Python, local embeddings and a mock or capped LLM API**.

## 🧩 What to build

```mermaid
flowchart TD
  A["Source pages"]:::c0
  B["Chunk and embed"]:::c1
  C["Retrieve evidence"]:::c2
  D["Answer with page IDs"]:::c3
  A --> B --> C --> D
  classDef c0 fill:#DBEAFE,stroke:#2563EB,color:#111827,stroke-width:2px
  classDef c1 fill:#EDE9FE,stroke:#7C3AED,color:#111827,stroke-width:2px
  classDef c2 fill:#FEF3C7,stroke:#B45309,color:#111827,stroke-width:2px
  classDef c3 fill:#CCFBF1,stroke:#0F766E,color:#111827,stroke-width:2px
```

Keep page IDs on every chunk. Show the retrieved text and decline unsupported questions.

## 🛠️ Implementation

- [ ] Create one synthetic input and predict the output by hand.
- [ ] Implement and explain the step **Source pages**.
- [ ] Implement and explain the step **Chunk and embed**.
- [ ] Implement and explain the step **Retrieve evidence**.
- [ ] Implement and explain the step **Answer with page IDs**.
- [ ] Demonstrate a failure and explain how to recover.

## 🧪 Acceptance test

For three known questions check the exact source page. For two absent facts require an explicit unknown answer. Inspect retrieval separately from wording.

Submit source, a sample input and output, automated tests and a [short README](../../templates/PROJECT_README.md) with run steps, test results and limitations. Use local mocks first. Live model calls may cost money. Keep secrets and private records out of Git.

[Home](../../README.md) · [Phase guide](../../phases/06-rag/)
