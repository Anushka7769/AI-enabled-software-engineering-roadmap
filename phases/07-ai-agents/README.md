# 🛠️ 07 · AI Agents & Automation

Bound tool use and recover from errors. Start with a prediction and finish with evidence you can explain.

Target: 3 weeks  
Prerequisites: Phase 05–06  
Resources: AGENT, TOOLS, SDK, MCP  
Plan around five hours a week in short sessions. Look up the codes in [Resources](../../RESOURCES.md).

## 🎯 Practice route

Follow the steps in order. Each challenge is an independent exercise. Keep a failing case alongside a passing one.

### P07-L01 · Workflows vs agents

**Explore** · Deterministic workflow, model-selected tool, state, stop condition

**Try it** · Design a flow and explain whether an agent is necessary.

### P07-L02 · Tool calling

**Explore** · Function schemas, validated arguments, execution and results

**Try it** · Let a model request one read-only calculation tool; validate calls.

### P07-L03 · Agent loop & orchestration

**Explore** · Tool selection, max steps, errors, tracing, bounded retries

**Try it** · Implement a small bounded loop, first with mocks.

### P07-L04 · Agent framework & MCP

**Explore** · One SDK, tools/resources, client/server, permission boundaries

**Try it** · Rebuild one small tool workflow with an SDK; explain MCP vs tool calling.

### P07-L05 · Agent evaluation & safeguards

**Explore** · Allowlisted tools, prompt injection, least privilege, approval, cost cap

**Try it** · Test 10 cases including invalid tool arguments and unsafe requests.

## 🏁 Checkpoint

P07-A01 — Exit assessment: MP03: a bounded report agent that reuses MP01 metrics, drafts a report and never sends it automatically.

Explain one choice, demonstrate a new input and record any remaining gap in the [session log](../../templates/SESSION_LOG.md). Revisit the weak point tomorrow.

[← RAG & Knowledge-Based AI](../06-rag/) · [Home](../../README.md) · [Next → Java & Spring Boot](../08-java-spring-boot/)
