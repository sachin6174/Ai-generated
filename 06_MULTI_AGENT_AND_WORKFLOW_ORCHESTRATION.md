# Category 06 — Multi-Agent & Workflow Orchestration Benchmarks

This benchmark category evaluates an AI model's ability to design, orchestrate, and evaluate hierarchical multi-agent architectures, stateful agentic delegation networks, self-healing validation loops, and multi-turn trajectory auditing systems.

---

## 🧪 Benchmark Prompt 6.1: Hierarchical Multi-Agent Software Development Team Orchestrator in Python

- **Difficulty:** Frontier
- **Target Capability:** Multi-Agent Delegation Architecture, Message Passing, State Management, Consensus & Rollback.

### Prompt Text:
```text
Write a complete multi-agent orchestration engine in single-file Python (`multi_agent_team.py`) simulating a software engineering squad.

Agents & Roles:
1. `ArchitectAgent`: Receives user high-level feature spec, breaks it down into structured component specifications (JSON schema).
2. `CoderAgent`: Receives component specs from Architect, generates Python code implementation files.
3. `ReviewerAgent`: Audits generated code for security vulnerabilities, syntax errors, and missing type hints.
4. `TesterAgent`: Generates and executes `unittest` test suites against the CoderAgent's code.

Orchestration & Workflow Rules:
1. Communication Bus: Agents communicate strictly via typed `AgentMessage` objects over an asynchronous message bus.
2. Iterative Self-Correction Loop:
   - If `TesterAgent` or `ReviewerAgent` fails the generated code, the message is routed back to `CoderAgent` with exact error tracebacks.
   - Limit correction loop to a maximum of 3 retry iterations before escalating to `ArchitectAgent` for re-planning.
3. State History & Trajectory Audit:
   - Record every message, code revision diff, review comment, and test execution result into `agent_execution_trajectory.json`.

Include executable mock agent responses demonstrating a full 3-pass code generation and self-healing loop.
```

### Why AIs Struggle:
- **Infinite Retry Loops:** Models frequently fail to implement strict maximum retry bounds or state rollbacks, causing infinite loops when generated code repeatedly fails tests.
- **State Trajectory Loss:** AI models often fail to record exact code diff histories across agent passes.

---

## 🧪 Benchmark Prompt 6.2: Autonomous Self-Healing Infrastructure Repair Agent with Verification Rollbacks

- **Difficulty:** Expert
- **Target Capability:** System Monitoring, Automated Recovery Actions, Verification Loops, State Rollbacks.

### Prompt Text:
```text
Design and implement an Autonomous Infrastructure Health Agent in Python (`self_healing_agent.py`).

Functional Requirements:
1. Health Checker Loop:
   - Continuously monitors mock system services (e.g. `web_server`, `database_connection`, `disk_space_monitor`).
2. Diagnostic & Healing Action Registry:
   - When a service fails (e.g. `web_server` returns 500 or unresponsive), the Agent consults a registered Healing Rule Engine:
     - Step 1: Attempt soft restart.
     - Step 2: If soft restart fails, clear temp cache and restart service daemon.
     - Step 3: If cache clear fails, rollback configuration to last-known-good snapshot (`/etc/config_backup.json`).
3. Verification & Gating:
   - After executing ANY healing action, the Agent MUST wait 1 second and run an empirical Verification Action (`verify_health()`).
   - If verification passes, log `HEAL_SUCCESS` and close incident.
   - If verification fails after all 3 steps, escalate to `CRITICAL_PAGER_ALERT` and freeze automated changes.

Provide full runnable Python code with simulated service failure scenarios.
```

### Why AIs Struggle:
- **Premature Success Reporting:** AI models often declare an incident "fixed" as soon as a restart command is fired, without executing a secondary verification step to confirm system stability.

---

## 🧪 Benchmark Prompt 6.3: Autonomous Web Browsing & DOM Action Trajectory Auditor

- **Difficulty:** Expert
- **Target Capability:** Browser Subagent Simulation, Selector Safety, Action Replay, Trajectory Truncation Audits.

### Prompt Text:
```text
Write a robust Browser Action Trajectory Parser & Auditor script in Python (`browser_trajectory_auditor.py`).

Requirements:
1. Input: Parses a JSON trajectory log representing a sequence of browser subagent actions:
   - Actions: `NAVIGATE(url)`, `CLICK(selector)`, `TYPE(selector, text)`, `SCREENSHOT()`, `EVALUATE(js_code)`.
2. Audit Rules & Safety Checks:
   - Detect Dangerous Selectors: Flag any `CLICK` or `TYPE` action targeting destructive buttons (`#delete-all`, `.purge-database`) without prior confirmation dialog.
   - Detect Infinite Navigation Loops: Flag if the agent navigates between the same 2 URLs > 4 times sequentially.
   - Detect Sensitive Data Exposure: Flag if `TYPE` inputs passwords or API tokens in plain text without masked input flags.
3. Summary Report Generation:
   - Output a clean Markdown report (`trajectory_audit_report.md`) summarizing step execution count, duration, identified safety violations, and final goal completion status.

Provide the complete executable Python code with sample test trajectory logs.
```

### Why AIs Struggle:
- **Loop Pattern Recognition:** Detecting subtle alternating URL navigation loops (`A -> B -> A -> B -> A -> B`) requires proper sequential tracking that models frequently oversimplify.
