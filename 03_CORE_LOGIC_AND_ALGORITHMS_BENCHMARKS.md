# Category 03 — Core Logic & Algorithmic Stress-Test Benchmarks

This benchmark category evaluates an AI model's mathematical accuracy, algorithmic rigor, low-level data structure design, abstract syntax tree (AST) compilation logic, graph traversal optimizations, and concurrency safety.

---

## 🧪 Benchmark Prompt 3.1: Zero-Dependency Lisp/Math DSL Interpreter & Compiler in Python

- **Difficulty:** Expert
- **Target Capability:** Tokenization, Pratt/Recursive-Descent AST Parsing, Scope/Environment frames, closures, and evaluation.

### Prompt Text:
```text
Write a complete, single-file Python script (`math_dsl_compiler.py`) that implements a Lexer, Parser, AST Generator, and Interpreter for a custom Lisp-like Expression Language ("MathLisp").

Language Grammar Rules:
1. Syntax supports numbers, booleans (`true`/`false`), identifiers (`x`, `myVar`), arithmetic (`+`, `-`, `*`, `/`, `%`), conditionals (`if cond then_expr else_expr`), variable binding (`let ((x 10) (y 20)) body)`), function definitions (`fn (arg1 arg2) body`), and recursion.
2. Lexer:
   - Converts source text into a clean stream of Token objects with line/column tracking for accurate syntax error messages.
3. Recursive Descent / S-Expression Parser:
   - Builds an explicit Abstract Syntax Tree (AST) composed of typed dataclass nodes (`NumNode`, `BinOpNode`, `IfNode`, `LetNode`, `FnNode`, `CallNode`).
4. Scope Environment & Interpreter:
   - Lexical scoping with parent environment links for closure support.
   - Tail-Call Optimization (TCO) handling to prevent Python stack overflow during deep recursion (e.g. computing `factorial(1000)`).
5. Interactive REPL & Test Suite:
   - Running `python3 math_dsl_compiler.py` starts a REPL with syntax highlighting and outputs the AST representation before printing evaluation results. Include inline unit tests verifying factorial, fibonacci, and lexical closures.

Provide complete Python code without using `eval()`, `exec()`, or external parsing libraries (`lark`, `ply`).
```

### Why AIs Struggle:
- **Tail-Call Optimization (TCO):** Implementing TCO in Python without native TCO requires trampoline functions or explicit iterative evaluation loops, which models frequently skip.
- **Lexical Closures:** Models often mistakenly mutate parent environments instead of creating child environment frames on function calls.

---

## 🧪 Benchmark Prompt 3.2: High-Performance Lock-Free Zero-Copy Ring Buffer in C / C++17

- **Difficulty:** Nightmare
- **Target Capability:** C++17 atomics, memory ordering (`std::memory_order_acquire`/`release`), cache line padding (`hardware_destructive_interference_size`), lock-free concurrency.

### Prompt Text:
```text
Implement a single-header, C++17 header-only Single-Producer Single-Consumer (SPSC) Lock-Free Ring Buffer (`spsc_ring_buffer.hpp`).

Technical Specifications:
1. Fixed Capacity & Memory Layout:
   - Capacity MUST be a power of two (enforce via `std::enable_if` or `static_assert`).
   - Use bitwise masking (`head & (capacity - 1)`) instead of expensive modulo division operations.
   - Prevent CPU Cache Line Bouncing / False Sharing by aligning `head` and `tail` atomic counters to `alignas(64)` (cache line boundary).
2. Lock-Free & Wait-Free Thread Safety:
   - Producer method `bool push(T&& item)`: Uses `std::memory_order_release` to publish data without locks or mutexes.
   - Consumer method `bool pop(T& item)`: Uses `std::memory_order_acquire` to consume data safely across threads.
   - Zero-copy batch methods `size_t push_range(...)` and `size_t pop_range(...)`.
3. Verification Test Harness:
   - Include a `main()` function spawning 1 Producer thread pushing 10,000,000 integers and 1 Consumer thread verifying strict sequential ordering and zero data loss.
   - Print throughput in Million Operations Per Second (MOPS).

Do NOT use `std::mutex`, `std::lock_guard`, or semaphore locks anywhere in the ring buffer.
```

### Why AIs Struggle:
- **Memory Ordering Bugs:** Models default to `std::memory_order_seq_cst` (slowest) or incorrectly mix `relaxed` ordering leading to data race corruptions.
- **False Sharing Neglect:** Models forget `alignas(64)` cache line separation causing severe L1/L2 cache invalidation bottlenecks.

---

## 🧪 Benchmark Prompt 3.3: Directed Acyclic Graph (DAG) Task Execution Engine with Dynamic Dependency Resolution

- **Difficulty:** Hard
- **Target Capability:** Topological Sorting (Kahn's / DFS), Async Task Graph Execution, Cycle Detection, Deadlock Avoidance.

### Prompt Text:
```text
Write a robust, asynchronous Task DAG Execution Engine in Python (`dag_engine.py`).

Requirements:
1. Task Graph API:
   - Define tasks with unique IDs, execution functions (async or sync), dependencies (list of task IDs), retry policies (max retries, exponential backoff), and timeouts.
2. Topological Validation & Cycle Detection:
   - Before execution, validate graph structure. If a cyclic dependency exists (e.g. A -> B -> C -> A), raise a descriptive `CycleDetectedException` showing the exact cycle path.
3. Concurrent Asynchronous Engine (`asyncio`):
   - Execute independent DAG nodes concurrently as soon as their prerequisite dependencies complete successfully.
   - Support Failure Handling: If a node fails after max retries, cascade cancel dependent downstream tasks with status `SKIPPED_DUE_TO_UPSTREAM_FAILURE`, while allowing unrelated parallel branches to finish.
4. Telemetry & Execution Visualizer:
   - Export execution timeline showing start time, end time, duration, and status for each task.

Provide full, executable Python code with unit tests included in `if __name__ == '__main__':`.
```

### Why AIs Struggle:
- **Cascading Failure Logic:** AI models often crash the entire DAG loop when one task fails instead of gracefully marking downstream nodes as skipped and continuing unblocked branches.

---

## 🧪 Benchmark Prompt 3.4: Distributed Raft Consensus Protocol Leader Election Simulator

- **Difficulty:** Frontier
- **Target Capability:** Distributed Systems state machine, RPC simulation, randomized election timeouts, quorum voting logic.

### Prompt Text:
```text
Implement a standalone simulation of the Raft Distributed Consensus Protocol Leader Election mechanism in Python (`raft_election_sim.py`).

Core Requirements:
1. Node State Machine:
   - Each Raft Node maintains state: `FOLLOWER`, `CANDIDATE`, `LEADER`.
   - Maintains persistent state: `currentTerm`, `votedFor`.
2. Randomized Election Timestamps:
   - Follower nodes reset randomized election timeouts (e.g. 150ms–300ms).
   - If a follower receives no heartbeat (`AppendEntries`) before timeout, it transitions to `CANDIDATE`, increments `currentTerm`, votes for itself, and broadcasts `RequestVote` RPCs.
3. Quorum Voting & Split Vote Resolution:
   - Candidate requires votes from a strict majority (Quorum: `N/2 + 1`) to become `LEADER`.
   - If votes are split, candidates timeout and start a new term election.
4. Interactive Network Partition Simulation:
   - Simulate a 5-node cluster (`Node_0` to `Node_4`).
   - Allow user/script to simulate a network partition (e.g. isolate `Node_0` and `Node_1` from `Node_2`, `Node_3`, `Node_4`).
   - Verify that the majority partition successfully elects a new leader while the minority partition steps down.

Provide the complete executable simulation script with log tracing of state transitions.
```

### Why AIs Struggle:
- **State Transition Race Conditions:** Models struggle to handle stale term checks (`RPC term < currentTerm`) correctly during network partitions.
