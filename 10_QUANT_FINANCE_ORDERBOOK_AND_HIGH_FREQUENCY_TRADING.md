# Category 10 — Quantitative Finance, Orderbook & High-Frequency Trading Benchmarks

This benchmark category evaluates an AI model's real-time financial software engineering skills: Limit Order Book (L3 Matching Engine) data structures, FIX 4.2 binary protocol parsing, VWAP/TWAP order execution algorithms, and low-latency tick feed processing.

---

## 🧪 Benchmark Prompt 10.1: Ultra-Low Latency $O(1)$ Limit Order Book (L3 Matching Engine) in C++17

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Algorithmic Data Structures, High-Frequency Trading (HFT) Matching Engines, $O(1)$ Insertion/Cancellation/Matching, Zero Dynamic Allocations.

### Prompt Text:
```text
Implement a complete, zero-dynamic-allocation Limit Order Book (L3 Matching Engine) in C++17 (`matching_engine.cpp`).

Technical Specifications:
1. Data Structure Architecture:
   - Price Levels: Double-linked lists of Orders at each price point.
   - Fast Lookup: Fixed-size Array or Flat Hash Map mapping `order_id` -> `OrderNode*` to achieve strict $O(1)$ order cancellation and modification.
   - Price Tree: Fixed-capacity B-Tree or Bitset Index for fast $O(1)$ / $O(\log \text{Prices})$ Best Bid / Best Ask discovery.
2. Core Order Types:
   - `LIMIT_BUY`, `LIMIT_SELL`
   - `MARKET_BUY`, `MARKET_SELL`
   - `CANCEL_ORDER`, `MODIFY_ORDER` (Price/Quantity change with time priority preservation if quantity decreases).
3. Trade Execution Engine:
   - Price-Time Priority Matching: Incoming aggressive limit/market orders match against passive resting orders in exact price-time sequence.
   - Emits `TradeEvent` callbacks (`buy_order_id`, `sell_order_id`, `price`, `executed_qty`, `timestamp_ns`).
4. High-Throughput Verification Harness:
   - Include a `main()` benchmark generating 1,000,000 synthetic orders.
   - Measure and print: Throughput (Million Orders/Sec) and Latency percentiles (p50, p99, p99.9 in nanoseconds).

Do NOT use `std::map` with dynamic heap allocations (`new`/`delete`) inside the hot path. Pre-allocate memory pools (`std::array` / object pools).
```

### Why AIs Struggle:
- **Hot-Path Memory Allocation:** AI models almost universally fall back to `std::map<double, std::list<Order>>` which triggers dynamic heap allocations (`malloc`/`free`) on every order, failing low-latency HFT constraints.
- **Time Priority Violation on Order Modify:** Failing to preserve queue position when an order quantity is reduced without price change.

---

## 🧪 Benchmark Prompt 10.2: FIX 4.2 Binary Protocol Encoder/Decoder & Session State Machine

- **Difficulty:** Expert
- **Target Capability:** Financial Protocol Engineering, FIX Protocol (Financial Information eXchange), Checksum Calculation, Session Layer State Machine.

### Prompt Text:
```text
Write a standalone Python FIX 4.2 Protocol Engine and Parser (`fix42_engine.py`).

Requirements:
1. FIX Tag Value Parser:
   - Parse raw FIX ASCII messages formatted with SOH (`\x01`) delimiter (e.g. `8=FIX.4.2\x019=68\x0135=A\x01...10=182\x01`).
   - Validate mandatory header tags (Tag 8 `BeginString`, Tag 9 `BodyLength`, Tag 35 `MsgType`, Tag 49 `SenderCompID`, Tag 56 `TargetCompID`, Tag 34 `MsgSeqNum`, Tag 10 `CheckSum`).
   - Calculate and verify Tag 10 checksum (sum of all bytes up to `10=` modulo 256).
2. Message Types Supported:
   - `Logon` (35=A), `Heartbeat` (35=0), `TestRequest` (35=1), `NewOrderSingle` (35=D), `ExecutionReport` (35=8), `Reject` (35=3).
3. FIX Session State Machine:
   - Manage `MsgSeqNum` sequence numbers for inbound/outbound messages.
   - Handle out-of-sequence messages by issuing `ResendRequest` (35=2).

Include executable tests generating and parsing `NewOrderSingle` messages with invalid checksum detection.
```

### Why AIs Struggle:
- **Checksum Calculation Off-by-One:** Models often include the `10=XXX\x01` checksum string itself in the modulo 256 calculation, leading to validation errors.
