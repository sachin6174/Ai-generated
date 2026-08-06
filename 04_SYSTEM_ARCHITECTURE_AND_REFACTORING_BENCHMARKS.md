# Category 04 — System Architecture & Code Refactoring Benchmarks

This benchmark category evaluates an AI model's structural software engineering capabilities: SOLID principles adherence, event-driven design patterns, decoupled plugin architecture, state machine modeling, dependency injection, and clean refactoring of legacy codebases.

---

## 🧪 Benchmark Prompt 4.1: Decoupled Plugin-Based Enterprise Microservice Event Bus Framework

- **Difficulty:** Expert
- **Target Capability:** Plugin Architecture, Event Bus / Pub-Sub pattern, Dynamic Module Loading, Interface Isolation.

### Prompt Text:
```text
Design and write a complete, extensible, plugin-driven Event Bus and Workflow Engine in Python (`event_framework.py`).

Architecture Requirements:
1. Core Event Bus (`EventBus` class):
   - Publish-Subscribe pattern supporting async and sync event handlers.
   - Topics support wildcard subscriptions (e.g. `user.*`, `order.created`, `system.error.#`).
   - Dead Letter Queue (DLQ) for failed event processing after 3 retry attempts.
2. Dynamic Plugin Loader (`PluginManager`):
   - Auto-discovers and dynamically loads Python plugin modules from a designated `./plugins` directory at runtime using `importlib`.
   - Each plugin must implement a strict `BasePlugin` interface with `initialize(bus)`, `shutdown()`, and metadata properties (`name`, `version`).
3. Event Middleware Pipeline:
   - Support global middleware wrappers for logging, metric collection, and event payload schema validation.
4. Working Demo:
   - Provide a complete demonstration creating 2 mock plugins ("AuditLoggerPlugin" and "NotificationPlugin"), publishing 5 events (including 1 intentionally failing event that gets routed to DLQ), and printing the execution audit log.

Do NOT use external event bus packages (`celery`, `pika`, `redis`). Build the decoupled memory bus and plugin system using Python standard library.
```

### Why AIs Struggle:
- **Wildcard Topic Matching Math:** Models often write incorrect regex or topic splitting algorithms for wildcard subscriptions like `user.*` vs `user.#`.
- **Dynamic Module Cleanup:** Models fail to handle plugin `shutdown()` handlers or unload modules cleanly.

---

## 🧪 Benchmark Prompt 4.2: Enterprise Order Lifecycle Finite State Machine (FSM) Engine

- **Difficulty:** Hard
- **Target Capability:** Finite State Machine (FSM), State Pattern, Guard Conditions, Audit Logging, Thread Safety.

### Prompt Text:
```text
Create a production-grade, thread-safe Finite State Machine (FSM) library in Python (`fsm_engine.py`) modeling an E-Commerce Order Lifecycle.

State Machine Rules:
1. States: `DRAFT`, `PENDING_PAYMENT`, `PAYMENT_FAILED`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`, `REFUNDED`.
2. Valid Transitions:
   - `DRAFT` -> `PENDING_PAYMENT`
   - `PENDING_PAYMENT` -> `PROCESSING` (on `PAYMENT_SUCCESS` event)
   - `PENDING_PAYMENT` -> `PAYMENT_FAILED` (on `PAYMENT_REJECTED` event)
   - `PAYMENT_FAILED` -> `PENDING_PAYMENT` (on `RETRY_PAYMENT` event)
   - `PROCESSING` -> `SHIPPED` (on `DISPATCH` event)
   - `SHIPPED` -> `DELIVERED` (on `CONFIRM_DELIVERY` event)
   - `DRAFT` | `PENDING_PAYMENT` | `PROCESSING` -> `CANCELLED` (on `CANCEL` event)
   - `DELIVERED` -> `REFUNDED` (on `APPROVE_REFUND` event)
3. Guard Conditions & Transition Hooks:
   - Support `before_transition`, `after_transition`, and `guard_condition` (boolean function returning whether transition is allowed).
   - If an invalid transition is attempted (e.g. `SHIPPED` -> `DRAFT`), raise `InvalidStateTransitionException` containing current state, target state, and valid options.
4. Audit History & State Persistence:
   - Every state transition records a immutable audit log entry (timestamp, previous state, new state, trigger event, actor user ID).

Include executable test scenarios in `main()`.
```

### Why AIs Struggle:
- **Invalid State Side-Effects:** Models often execute `before_transition` hooks before evaluating guard conditions, executing side-effects on rejected transitions.

---

## 🧪 Benchmark Prompt 4.3: High-Throughput Memory-Bounded In-Memory Cache with LRU/LFU Eviction & TTL

- **Difficulty:** Expert
- **Target Capability:** Data Structure Composition (Doubly Linked List + Hash Map), Memory Bounding, TTL Expiration, Thread Safety.

### Prompt Text:
```text
Write a production-ready, thread-safe in-memory key-value cache class (`SmartCache`) in Python without third-party dependencies.

Requirements:
1. Eviction Policies:
   - Support dual configurable policies: `LRU` (Least Recently Used) OR `LFU` (Least Frequently Used).
   - `LRU` MUST achieve `O(1)` time complexity for `get()`, `put()`, and `delete()` operations using a custom Doubly-Linked List + Hash Map implementation.
2. TTL (Time-To-Live) Expiration:
   - Each key can optionally specify a TTL in seconds.
   - Passive Expiration: Accessing an expired key returns `None` and immediately purges it.
   - Active Background Cleanup: A background daemon thread sweeps and purges expired keys every $N$ seconds without blocking main thread cache accesses.
3. Memory Bounding:
   - Support max entry capacity AND max memory byte limit (`max_memory_bytes`).
   - If memory limit is reached, evict items according to policy until under limit.
4. Concurrency Safety:
   - Use fine-grained locking (`threading.RLock`) to guarantee thread safety under concurrent multi-threaded reads/writes.

Include a benchmark test putting 100,000 items and measuring ops/sec.
```

### Why AIs Struggle:
- **O(1) LFU Implementation:** Implementing `O(1)` LFU requires frequency buckets linked lists, which AI models frequently misimplement as $O(N)$ or $O(\log N)$.
- **Thread Deadlocks:** Improper lock scope causing deadlocks during background TTL sweeps.

---

## 🧪 Benchmark Prompt 4.4: Legacy Codebase Refactoring & Architecture Migration Challenge

- **Difficulty:** Hard
- **Target Capability:** Refactoring spaghetti code, Dependency Inversion, Modularization, Unit Test Coverage.

### Prompt Text:
```text
Refactor the following monolithic, spaghetti Python script into a clean, modular, Object-Oriented/SOLID architecture.

Legacy Code snippet to refactor:
```python
import sqlite3, requests, json

def do_everything(user_id, action, data=None):
  conn = sqlite3.connect("app.db")
  cursor = conn.cursor()
  if action == "create_user":
    cursor.execute(
        "INSERT INTO users VALUES (?, ?)", (user_id, data["email"])
    )
    conn.commit()
    res = requests.post(
        "https://api.emailservice.com/send", json={"to": data["email"]}
    )
    if res.status_code != 200:
      print("Email error")
  elif action == "get_user":
    cursor.execute("SELECT * FROM users WHERE id=?", (user_id,))
    row = cursor.fetchone()
    return {"id": row[0], "email": row[1]}
  # ... 500 more unmaintainable lines
```

Refactoring Requirements:
1. Apply **Repository Pattern** for database isolation (`UserRepository` interface with SQLite implementation).
2. Apply **Dependency Injection** (inject Email Service interface into User Service).
3. Apply **Command/Handler Pattern** or Service Layer for business logic.
4. Add comprehensive unit tests using `unittest` / `unittest.mock` to verify user creation without making real HTTP requests or needing a physical SQLite file.

Provide the complete refactored modular codebase and unit test suite.
```

### Why AIs Struggle:
- **Partial Refactoring:** AI models often only refactor 10% of the code and leave remaining methods untouched or introduce subtle breaking API changes.
