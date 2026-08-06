# Category 12 — Distributed Systems Consensus & CRDT Benchmarks

This benchmark category evaluates an AI model's distributed systems theory and state synchronization skills: Vector Clocks, Conflict-Free Replicated Data Types (CRDTs), Multi-Paxos consensus, and Byzantine Fault Tolerance (BFT).

---

## 🧪 Benchmark Prompt 12.1: State-Based & Operation-Based Conflict-Free Replicated Data Types (CRDTs)

- **Difficulty:** Expert
- **Target Capability:** CRDT Math & Data Structures, Eventual Consistency, Vector Clock Causality, State Merging.

### Prompt Text:
```text
Implement a complete Python library (`crdt_engine.py`) providing two zero-dependency CRDT data structures for real-time collaborative editing.

Requirements:
1. `LWW-Element-Set` (Last-Write-Wins Element Set):
   - Maintains an Add-Set and a Remove-Set with Vector Clock timestamps.
   - Operations: `add(element, vector_clock)`, `remove(element, vector_clock)`, `contains(element)`, `merge(other_crdt)`.
   - Idempotent, Commutative, and Associative state merge math guarantees.
2. `RGA` (Replicated Growable Array for Collaborative Text):
   - Sequence CRDT allowing concurrent insertion/deletion of text characters across distributed nodes.
   - Preserves causal character ordering across network partition recoveries.
3. Network Simulator Harness:
   - Simulate 3 nodes (`ClientA`, `ClientB`, `ClientC`) editing text concurrently during an offline network partition.
   - Run `merge()` across all 3 nodes post-reconnection and verify all nodes converge to the EXACT same text string.

Provide complete runnable Python code with test suite included.
```

### Why AIs Struggle:
- **CRDT Convergence Violations:** Models often implement simple timestamp comparisons that violate commutativity or associativity, leading to divergent states after three-way network merges.
