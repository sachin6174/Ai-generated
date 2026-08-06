# Category 08 — Database Internals & Storage Engine Benchmarks

This benchmark category evaluates an AI model's low-level database system design capabilities: Write-Ahead Logging (WAL), ARIES recovery algorithms, B+ Tree page split logic, Multi-Version Concurrency Control (MVCC), and SQL query execution engines.

---

## 🧪 Benchmark Prompt 8.1: Write-Ahead Logging (WAL) & ARIES Crash Recovery Storage Engine

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Database Storage Engines, Write-Ahead Logging (WAL), ARIES Protocol (Analysis, Redo, Undo), Page Flushing.

### Prompt Text:
```text
Implement a complete Write-Ahead Logging (WAL) and ARIES Crash Recovery Storage Engine in Python (`wal_storage_engine.py`) without external database dependencies.

Technical Requirements:
1. Disk Page Manager:
   - Manages 4KB database pages on disk (`data_pages.db`).
   - Maintains an in-memory Buffer Pool with LRU eviction and Dirty Page Table (`dirty_page_table`).
2. Write-Ahead Logger (`wal_manager.py`):
   - Strict Write-Ahead Logging: A dirty page MUST NOT be flushed to disk before its corresponding WAL log record (LSN - Log Sequence Number) is flushed to disk (`flushedLSN >= pageLSN`).
   - Log Record Types: `BEGIN`, `UPDATE`, `COMMIT`, `ABORT`, `CLR` (Compensation Log Record), `CHECKPOINT`.
3. ARIES Recovery Protocol Engine:
   - Implement the 3-pass ARIES crash recovery algorithm:
     - Pass 1 (Analysis): Scans WAL from last checkpoint to determine Active Transaction Table (ATT) and Dirty Page Table (DPT) at crash time.
     - Pass 2 (Redo): Scans forward from smallest `recLSN` in DPT, redoing all logged operations (including uncommitted ones) to restore state.
     - Pass 3 (Undo): Scans backward, rolling back changes of all uncommitted "loser" transactions and writing CLRs.
4. Embedded Test Verification:
   - Simulate a crash scenario during a multi-page update transaction. Re-initialize the storage engine, run `recover()`, and verify data integrity matches expected post-recovery state.

Provide 100% complete, executable Python code with test harness included.
```

### Why AIs Struggle:
- **CLR (Compensation Log Record) Undo Logic:** Models frequently mess up Compensation Log Record pointer chaining (`UndoNextLSN`) during nested transaction rollbacks.
- **WAL Flush Ordering Enforcement:** Failing to enforce `flushedLSN >= pageLSN` before buffer pool evictions.

---

## 🧪 Benchmark Prompt 8.2: Disk-Backed B+ Tree Index Page Split & Node Merging Engine

- **Difficulty:** Expert
- **Target Capability:** Data Structure Engineering, B+ Tree In-Memory & Disk Paging, Node Splitting, Key Rebalancing.

### Prompt Text:
```text
Write a complete disk-backed B+ Tree Index structure in C++17 or Python (`bplus_tree.py`).

Technical Requirements:
1. Node Structure & Order $M$:
   - Internal Nodes store search keys and child page IDs.
   - Leaf Nodes store keys, value data pointers, and a `next_leaf` pointer forming a doubly linked list for range scans.
2. Inserter & Page Split Engine:
   - When a leaf node overflows ($N > M-1$ keys), split node into two halves and push median key up to parent node.
   - Propagate splits recursively up to the root node if parent also overflows.
3. Search & Range Scan API:
   - `search(key)`: Returns value in $O(\log_M N)$ steps.
   - `range_search(start_key, end_key)`: Traverses leaf node linked list to return sorted range of values.
4. Delete & Borrow/Merge Logic:
   - Underflow handling: When node falls below $\lceil M/2 \rceil$ keys, attempt to borrow a key from sibling node; if sibling is at minimum capacity, merge nodes and remove key from parent.

Include a verification suite inserting 10,000 random keys, performing range scans, and verifying tree balance properties.
```

### Why AIs Struggle:
- **Parent Pointer Propagation on Root Split:** Models often fail to update the root pointer correctly when the root node splits, resulting in orphaned subtrees.
- **Leaf Linked List Pointer Integrity:** Losing `next_leaf` pointers during node splits breaks range search functionality.
