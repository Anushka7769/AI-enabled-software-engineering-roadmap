# MP04 · Spring Boot Task Management API

A small team needs persistent tasks that only their owners can edit. Build the smallest demonstration you can explain using **Java, Maven, Spring Boot, Spring Data JPA, Spring Security and JUnit**.

## 🧩 What to build

```mermaid
flowchart TD
  A["HTTP request"]:::c0
  B["Validate ownership"]:::c1
  C["Task service"]:::c2
  D["Database"]:::c3
  A --> B --> C --> D
  classDef c0 fill:#DBEAFE,stroke:#2563EB,color:#111827,stroke-width:2px
  classDef c1 fill:#EDE9FE,stroke:#7C3AED,color:#111827,stroke-width:2px
  classDef c2 fill:#FEF3C7,stroke:#B45309,color:#111827,stroke-width:2px
  classDef c3 fill:#CCFBF1,stroke:#0F766E,color:#111827,stroke-width:2px
```

Support create, read, update and delete. Validate titles and enforce ownership server-side. Return consistent errors.

## 🛠️ Implementation

- [ ] Create one synthetic input and predict the output by hand.
- [ ] Implement and explain the step **HTTP request**.
- [ ] Implement and explain the step **Validate ownership**.
- [ ] Implement and explain the step **Task service**.
- [ ] Implement and explain the step **Database**.
- [ ] Demonstrate a failure and explain how to recover.

## 🧪 Acceptance test

Create and read a task after restart. Expect 400 for a blank title, 404 for an absent task and 403 for a forbidden edit. Confirm the saved task is unchanged.

Submit source, a sample input and output, automated tests and a [short README](../../templates/PROJECT_README.md) with run steps, test results and limitations. Use local mocks first. Live model calls may cost money. Keep secrets and private records out of Git.

[Home](../../README.md) · [Phase guide](../../phases/08-java-spring-boot/)
