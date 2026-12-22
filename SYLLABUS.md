# Master Syllabus — v1.0
Proposed personal curriculum | 2026-12-22 | 28 study weeks including setup.

## Outcomes and scope
Develop independently explainable Python, backend, applied AI/LLM, retrieval, agent and Java/Spring skills. This is not an accredited course or a claim of mastery. Prioritize understanding over certificates. Study about 5 hours/week initially; adjust using assessments. Each lesson may take multiple sessions. Git, testing, privacy and safe secret handling start immediately. Deep model training, multi-agent systems, Kubernetes and complex frontends are optional, not prerequisites.

## Sequence and completion
Phase 00: setup and diagnostic (1 week). Diagnostic is not an exam: sample Python, Git, SQL, HTTP and Java skills, record gaps and adapt lesson time. A verified skill can be fast-tracked, never marked done solely because it was covered at university. For each lesson use its ID, prerequisite phase and previous lesson (unless diagnostic supports an alternative), read selected sections of [RESOURCES.md](RESOURCES.md), attempt the exercise, record evidence and review. Finish the phase assessment before dependent phases.

## Phase 00 — Setup

- [ ] P00-L01 — Upload starter files and verify board/repo connection.
- [ ] P00-L02 — Create first learning issue and verify workflow.
- [ ] P00-A01 — Diagnostic assessment and update CURRENT_STATE.md.

## Phase 01 — Python Foundation & Advanced Python
**Target:** 3 weeks | **Prerequisites:** Phase 00 | **Resources:** [PY](RESOURCES.md#py), [GIT](RESOURCES.md#git), [TEST](RESOURCES.md#test)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P01-L01 | Python execution & environment | Interpreter, REPL, scripts, VS Code, venv, pip | Run a script inside a virtual environment; explain interpreter selection. |
| P01-L02 | Variables & data types | Numbers, strings, booleans, None, conversion, mutability | Convert and validate a set of user inputs. |
| P01-L03 | Collections | Lists, tuples, sets, dictionaries, iteration | Count repeated job IDs and group tasks by employee. |
| P01-L04 | Control flow | Conditions, loops, break, continue | Filter invalid and overdue records. |
| P01-L05 | Functions & scope | Parameters, return, defaults, scope, pure functions | Write and test a reusable hours calculation. |
| P01-L06 | Python idioms | Comprehensions, enumerate, zip, sorting, lambda | Sort and transform a list of records in two ways. |
| P01-L07 | Files & serialization | Pathlib, with, text, CSV, JSON | Read a CSV and save a JSON summary. |
| P01-L08 | Errors & debugging | Tracebacks, exceptions, validation, logging basics | Handle a missing file and malformed input without hiding errors. |
| P01-L09 | Object-oriented programming | Classes, instances, composition, inheritance basics | Represent a task and a collection of tasks; explain design choice. |
| P01-L10 | Modules & dependencies | Imports, packages, type hints, requirements, reproducibility | Split a script into modules and reproduce its environment. |
| P01-L11 | Testing & clean code | Assertions, pytest, edge cases, refactoring, Git commits | Test empty, valid and malformed input; fix one failing test. |

**P01-A01 — Exit assessment:** Build a small CLI that reads records, validates inputs and writes a summary; explain and modify it unaided.

## Phase 02 — Data Processing & Automation
**Target:** 2 weeks | **Prerequisites:** Phase 01 | **Resources:** [PD](RESOURCES.md#pd)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P02-L01 | Data formats & NumPy basics | Rows, columns, missing values, arrays, aggregation | Compute totals from small numeric arrays and explain shapes. |
| P02-L02 | Pandas ingestion & cleaning | DataFrame, CSV/Excel, types, missing data, duplicates | Clean a synthetic job-hours dataset and report rejected rows. |
| P02-L03 | Analysis & visualization | Groupby, joins, aggregation, estimated vs actual hours, chart basics | Calculate per-job variance and employee totals; verify by hand. |
| P02-L04 | Automated report generation | Deterministic metrics, CSV/Markdown output, chart export | Build a repeatable report command and test an empty dataset. |

**P02-A01 — Exit assessment:** MP01: produce a reproducible report with verified numbers, sample data and a README.

## Phase 03 — APIs & Python Backend
**Target:** 3 weeks | **Prerequisites:** Phase 01–02 | **Resources:** [HTTP](RESOURCES.md#http), [API](RESOURCES.md#api), [TEST](RESOURCES.md#test)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P03-L01 | HTTP & REST fundamentals | Request/response, verbs, status codes, JSON, client/server | Inspect GET and POST requests and explain success/error codes. |
| P03-L02 | Consuming APIs | Python HTTP client, timeouts, errors, environment variables | Call a public read-only API or mock and handle a timeout. |
| P03-L03 | FastAPI basics | Routes, path/query parameters, Pydantic, OpenAPI | Expose a report summary endpoint and validate invalid requests. |
| P03-L04 | SQL & persistence | SQLite, SQL CRUD, keys, parameterized queries, ORM concepts | Persist and retrieve job records using safe queries. |
| P03-L05 | API design & tests | Schemas, error handling, basic authorization concepts, TestClient | Test valid/invalid requests and missing records. |

**P03-A01 — Exit assessment:** Expose MP01 metrics through a small tested API; explain HTTP and SQL behavior.

## Phase 04 — AI & ML Fundamentals
**Target:** 2 weeks | **Prerequisites:** Phase 01–02 | **Resources:** [ML](RESOURCES.md#ml), [SK](RESOURCES.md#sk)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P04-L01 | AI, ML & deep learning | Rules vs learned models, supervised/unsupervised, training/inference | Classify five example problems by appropriate approach. |
| P04-L02 | Model training & evaluation | Features, labels, train/test split, regression/classification, metrics, leakage | Train a simple baseline and report held-out metrics. |
| P04-L03 | Neural networks & language foundations | Layers, weights, loss, gradient intuition, embeddings overview | Explain training vs inference and why model outputs can be wrong. |

**P04-A01 — Exit assessment:** Explain a small baseline model, its metric and limitations; choose when not to use ML.

## Phase 05 — Generative AI & LLMs
**Target:** 3 weeks | **Prerequisites:** Phase 03–04 | **Resources:** [LLM](RESOURCES.md#llm), [OUTPUT](RESOURCES.md#output), [TOOLS](RESOURCES.md#tools)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P05-L01 | LLM fundamentals | Tokens, context windows, transformers/attention intuition, next-token prediction | Estimate context needs and explain why a model may hallucinate. |
| P05-L02 | Prompt & context design | Instructions, examples, constraints, task decomposition | Compare two prompts on the same five examples. |
| P05-L03 | Model API integration | SDK, messages, model selection, cost, latency, rate limits, retries | Call one model via a small adapter or mock; handle failures. |
| P05-L04 | Structured outputs & validation | JSON schema, typed output, business-rule validation, refusal handling | Parse an insight schema and reject an unsupported number. |
| P05-L05 | LLM evaluation & coding assistants | Test cases, groundedness, privacy, AI-generated code review | Evaluate 10 cases; independently explain and test generated code. |

**P05-A01 — Exit assessment:** Add an optional validated narrative to MP01; numbers must come from code, not invented by a model.

## Phase 06 — RAG & Knowledge-Based AI
**Target:** 2 weeks | **Prerequisites:** Phase 05 | **Resources:** [SEM](RESOURCES.md#sem), [RAG](RESOURCES.md#rag)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P06-L01 | Document ingestion & chunking | Extract text from permitted documents, chunk size, metadata, source IDs | Chunk a small synthetic handbook with traceable page/section IDs. |
| P06-L02 | Embeddings & retrieval | Vectors, cosine similarity, top-k, keyword baseline, vector store concept | Compare keyword and embedding retrieval on sample questions. |
| P06-L03 | RAG pipeline | Retrieve, assemble context, generate answer, cite source, abstain | Build a simple document question-answer pipeline. |
| P06-L04 | RAG evaluation & security | Retrieval relevance, answer grounding, unanswerable questions, prompt injection | Evaluate 10 questions including unsupported and malicious content. |

**P06-A01 — Exit assessment:** MP02: local small-document assistant with citations, evaluation examples and safe failure behavior.

## Phase 07 — AI Agents & Automation
**Target:** 3 weeks | **Prerequisites:** Phase 05–06 | **Resources:** [AGENT](RESOURCES.md#agent), [TOOLS](RESOURCES.md#tools), [SDK](RESOURCES.md#sdk), [MCP](RESOURCES.md#mcp)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P07-L01 | Workflows vs agents | Deterministic workflow, model-selected tool, state, stop condition | Design a flow and explain whether an agent is necessary. |
| P07-L02 | Tool calling | Function schemas, validated arguments, execution and results | Let a model request one read-only calculation tool; validate calls. |
| P07-L03 | Agent loop & orchestration | Tool selection, max steps, errors, tracing, bounded retries | Implement a small bounded loop, first with mocks. |
| P07-L04 | Agent framework & MCP | One SDK, tools/resources, client/server, permission boundaries | Rebuild one small tool workflow with an SDK; explain MCP vs tool calling. |
| P07-L05 | Agent evaluation & safeguards | Allowlisted tools, prompt injection, least privilege, approval, cost cap | Test 10 cases including invalid tool arguments and unsafe requests. |

**P07-A01 — Exit assessment:** MP03: a bounded report agent that reuses MP01 metrics, drafts a report and never sends it automatically.

## Phase 08 — Java & Spring Boot
**Target:** 4 weeks | **Prerequisites:** Phase 03 | **Resources:** [JAVA](RESOURCES.md#java), [SPRING](RESOURCES.md#spring), [RESTJAVA](RESOURCES.md#restjava), [JPA](RESOURCES.md#jpa)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P08-L01 | Java foundation review | JDK/JVM, types, methods, classes, interfaces, exceptions | Compile and run a task model; explain interface and implementation. |
| P08-L02 | Java collections & generics | List, Map, Set, generics, streams, null handling | Filter and group tasks using collections and streams. |
| P08-L03 | Build tooling & Spring concepts | Maven, dependencies, Spring Initializr, beans, dependency injection | Create a minimal project and explain constructor injection. |
| P08-L04 | Spring Boot REST API | Controllers, services, DTOs, validation, status codes | Build task create/read/update/delete endpoints. |
| P08-L05 | Spring Data JPA | Entities, repositories, relational mappings, transactions, H2 or SQLite-compatible alternative | Persist tasks in H2 or a supported relational database; test queries. |
| P08-L06 | Spring Security basics | Authentication vs authorization, password hashing, ownership, safe config | Protect task endpoints and verify unauthorized access is rejected. |
| P08-L07 | Testing & error handling | JUnit, integration tests, controller tests, exception handling | Test CRUD and unauthorized cases; document error responses. |

**P08-A01 — Exit assessment:** MP04: small Spring Boot Task Management API with persistence, access controls, tests and run instructions.

## Phase 09 — Software Engineering & Deployment
**Target:** 3 weeks | **Prerequisites:** Phase 03,07,08 | **Resources:** [GIT](RESOURCES.md#git), [TEST](RESOURCES.md#test), [DOCKER](RESOURCES.md#docker), [CI](RESOURCES.md#ci)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P09-L01 | Git & collaboration consolidation | Branches, commits, pull requests, conflicts, review | Use a branch and review a small change; resolve a practice conflict. |
| P09-L02 | Architecture & security | Layering, dependencies, secrets, logging, threat modeling, trade-offs | Draw one architecture and identify three failure/security cases. |
| P09-L03 | Docker & reproducibility | Images, containers, ports, volumes, Dockerfile, Compose basics | Containerize one existing API and run a smoke test. |
| P09-L04 | CI & deployment | Build/test workflow, environment configuration, health checks, cloud basics | Run automated tests in GitHub Actions; document local/deployed run. |
| P09-L05 | Reliability & maintenance | Timeouts, observability, dependency updates, cost awareness | Simulate failure and show meaningful logs and graceful behavior. |

**P09-A01 — Exit assessment:** Improve one existing mini project rather than starting another; show tests and reproducible execution.

## Phase 10 — Internship Preparation
**Target:** 2 weeks | **Prerequisites:** Phase 01–09 | **Resources:** [GIT](RESOURCES.md#git)

| Lesson ID | Topic | Concepts | Independent practice / evidence |
|---|---|---|---|
| P10-L01 | DSA & CS revision | Complexity, arrays/maps, trees/graphs, SQL, OS/network fundamentals | Solve and explain two unseen problems; review one SQL and HTTP task. |
| P10-L02 | Portfolio review | README, architecture, demo, evidence, honest attribution | Audit the four projects and select the strongest evidence. |
| P10-L03 | Interview practice | Explain trade-offs, debugging, AI limits, backend design | Complete a mock technical walkthrough and identify gaps. |

**P10-A01 — Exit assessment:** Demonstrate two chosen projects, solve an unseen exercise and explain one AI failure and mitigation.

## Portfolio scope

| Project | Phase | Minimum demonstration |
|---|---|---|
| MP01 Automated Report Generator | 02; extend in 03/05 | Synthetic CSV → verified metrics and report, optionally API and validated AI narrative |
| MP02 AI Document Assistant | 06 | Few permitted documents → cited answers or abstention |
| MP03 AI Business Report Agent | 07 | Reuse MP01 tools; bounded execution, draft report, safe failures |
| MP04 Spring Boot Task Management API | 08 | CRUD, database, authorization and tests |

For each: README, run instructions, sample input/output, tests or evaluation cases, limitations and personal explanation. No compulsory GUI, paid hosting or real customer data. Use mock APIs first and ask before incurring costs. Phase 09 improves existing work.

## Revision and change control
Use recall without notes after roughly 1, 3, 7, 14 and 30 days; combine reviews when busy. Update the syllabus version and note changes in CURRENT_STATE.md if sequencing or scope changes. The board tracks active issues; this syllabus is the backlog, not a second status tracker.
