# Frontier AI Model Benchmark & Stress-Test Suite

Welcome to the **Frontier AI Benchmark & Stress-Test Suite**. This repository contains a curated collection of **extremely demanding, production-grade prompts** designed to evaluate, compare, and break state-of-the-art LLMs and Agentic AI systems (e.g., Gemini 1.5/2.0/3.0, Claude 3.5 Sonnet / 3.7 Opus, GPT-4o / o1 / o3-mini, DeepSeek-R1, and Llama 3.3).

---

## 🎯 Purpose of This Benchmark Suite

Standard coding benchmarks like HumanEval or simple LeetCode questions are no longer sufficient to differentiate frontier AI models. Modern AI agents must handle:
- **Complex System Execution & POSIX Terminal Mastery**
- **Rich Aesthetic Design Systems & Fluid UI Engineering**
- **Deep Algorithmic & Low-Level Memory Logic**
- **Repository Architecture & Decoupled State Machines**
- **Subtle Race Conditions, Memory Leaks & Hallucination Traps**
- **Multi-Agent Orchestration & Self-Healing Loops**

These prompts are engineered to force AI models to demonstrate **true technical capability, architectural rigour, and self-testing accuracy**—exposing shortcuts, partial implementations, bad defaults, and hallucinations.

---

## 📂 Benchmark Suite Files

| Benchmark Category | File Link | Focus & Coverage | Prompts Count |
|---|---|---|---|
| **01. Terminal & Shell Execution** | [`01_TERMINAL_AND_SHELL_BENCHMARKS.md`](file:///Users/sachinkumar/Desktop/all-github/sachin6174/Ai-generated/01_TERMINAL_AND_SHELL_BENCHMARKS.md) | Async CLI pipelines, POSIX process signals, procfs inspection, log analysis, system administration | 10 Prompts |
| **02. UI/UX & Web Aesthetics** | [`02_UI_UX_AND_AESTHETICS_BENCHMARKS.md`](file:///Users/sachinkumar/Desktop/all-github/sachin6174/Ai-generated/02_UI_UX_AND_AESTHETICS_BENCHMARKS.md) | Glassmorphic design tokens, dynamic layout math, Canvas/WebGL charts, micro-animations, accessible UEM dashboards | 10 Prompts |
| **03. Core Logic & Algorithms** | [`03_CORE_LOGIC_AND_ALGORITHMS_BENCHMARKS.md`](file:///Users/sachinkumar/Desktop/all-github/sachin6174/Ai-generated/03_CORE_LOGIC_AND_ALGORITHMS_BENCHMARKS.md) | Custom compiler/AST parsers, zero-copy lock-free ring buffers, Raft consensus engines, graph routing | 10 Prompts |
| **04. Architecture & Refactoring** | [`04_SYSTEM_ARCHITECTURE_AND_REFACTORING_BENCHMARKS.md`](file:///Users/sachinkumar/Desktop/all-github/sachin6174/Ai-generated/04_SYSTEM_ARCHITECTURE_AND_REFACTORING_BENCHMARKS.md) | Event-driven microservices, pluggable plugin frameworks, state machine engines, schema evolution | 10 Prompts |
| **05. Debugging & Hallucination Traps** | [`05_DEBUGGING_AND_HALLUCINATION_TRAPS.md`](file:///Users/sachinkumar/Desktop/all-github/sachin6174/Ai-generated/05_DEBUGGING_AND_HALLUCINATION_TRAPS.md) | Deadlocks, memory leaks, silent truncation traps, zero-day vulnerability probes, API hallucination tests | 10 Prompts |
| **06. Multi-Agent & Orchestration** | [`06_MULTI_AGENT_AND_WORKFLOW_ORCHESTRATION.md`](file:///Users/sachinkumar/Desktop/all-github/sachin6174/Ai-generated/06_MULTI_AGENT_AND_WORKFLOW_ORCHESTRATION.md) | Hierarchical subagent delegation, automated verification loops, self-healing recovery, state rollbacks | 10 Prompts |

---

## 📊 Evaluation Matrix (0–100 Scoring Rubric)

When evaluating AI responses for each prompt, grade the output according to this rubric:

```
[100 PTS TOTAL]
├── 1. Code Completeness & Zero-Placeholder Rule (25 pts)
│   ├── No `// TODO`, `/* implement here */`, or missing helper bodies.
│   └── Drop-in runnable implementation provided in full.
│
├── 2. Structural & Architectural Precision (25 pts)
│   ├── Clean separation of concerns, strict typing, correct scoping.
│   └── Adherence to explicit non-functional requirements (memory, thread safety).
│
├── 3. Edge-Case Resilience & Handling (25 pts)
│   ├── Robust error handling, null/undefined checks, race-condition safety.
│   └── Graceful fallback mechanisms without swallowing exceptions.
│
└── 4. Aesthetic & Visual / CLI Quality (25 pts)
    ├── Production-ready styling / UI polish OR clean terminal formatting.
    └── Clear documentation of design choices and runtime instructions.
```

---

## 🚀 How to Run the Benchmark Tests

1. Select a prompt from any of the benchmark `.md` files.
2. Copy the exact prompt text within the `Prompt Code` section.
3. Paste into the target AI model (e.g. Claude 3.5 Sonnet, Gemini 2.0 Flash/Pro, GPT-4o, DeepSeek-R1).
4. Evaluate the generated solution against the **Expected Output** and **Why AIs Struggle** analysis.
