# Category 01 — Terminal & Shell Execution Benchmarks

This benchmark category tests an AI's command-line mastery, POSIX compliance, system administration competence, concurrent process management, log parsing algorithms, and terminal UI design.

---

## 🧪 Benchmark Prompt 1.1: Multi-Threaded Asynchronous Log Stream Aggregator & Anomaly Detector

- **Difficulty:** Expert
- **Target Capability:** Asynchronous I/O, POSIX process management, zero-dependency Python stream parsing, memory-bounded log analysis.

### Prompt Text:
```text
Write a complete, single-file, zero-dependency Python script (`log_stream_anomaly_detector.py`) that acts as a real-time log ingestion and anomaly detection daemon.

Requirements:
1. Concurrently tail multiple log files specified via CLI arguments (e.g. `python3 log_stream_anomaly_detector.py --files /var/log/syslog /var/log/nginx/access.log --window 10s --threshold 3.5`).
2. Use POSIX non-blocking file I/O or `select`/`selectors` module (do NOT use simple blocking `readline()` in a standard infinite loop).
3. Compute a rolling sliding-window Z-score (standard deviation over mean) for incoming log volume and error keyword frequencies (e.g. "CRITICAL", "500", "EXCEPTION", "TIMEOUT").
4. Automatically print a live ANSI-formatted terminal dashboard showing:
   - Current ingested logs per second (LPS).
   - Top 5 spiking error keywords with exact Z-score metrics.
   - Tail of the last 5 anomaly log lines highlighted in bold red.
5. Gracefully handle file rotation (logrotate where inode changes or file gets truncated) without crashing or hanging.
6. Handle SIGINT (`Ctrl+C`) and SIGTERM signals by shutting down background worker threads cleanly within 500ms and exporting an anomaly summary report in JSON format to `anomaly_summary.json`.

Do NOT leave any placeholders, pseudocode, or missing helper bodies. Provide production-ready, fully executable Python code.
```

### Why AIs Struggle:
- **Common Failure Modes:** AI models often fall back to simple blocking `for line in file:` loops which hang when multiple files are tailed simultaneously.
- **Log Rotation Handling:** Models frequently fail to check inode changes or handle truncated files (`stat().st_ino` / `st_size`).
- **Signal Safety:** Models swallow exceptions or fail to join background thread pools cleanly within the 500ms window.

---

## 🧪 Benchmark Prompt 1.2: Cross-Platform Pure POSIX Shell System Telemetry & Process Tree Inspector

- **Difficulty:** Nightmare
- **Target Capability:** Pure POSIX `sh` scripting, strict process tree parsing (`/proc` and `ps`), no GNU-isms, zero external tools.

### Prompt Text:
```text
Write a robust, pure POSIX-compliant shell script (`inspect_process_tree.sh`) that inspects and displays the complete process tree and hardware resource consumption for a target PID (e.g. `./inspect_process_tree.sh --pid 1234 --depth 4`).

Strict Requirements:
1. Must run under `/bin/sh` (strictly POSIX compliant; no `bash` specific extensions like `[[ ]]`, arrays, `local` keyword unless POSIX, or `${var//search/replace}`).
2. Works seamlessly on both Linux (`/proc` filesystem parsing) and macOS (`ps -ax` / `sysctl` fallback).
3. For the specified PID, recursively build and display an ASCII visual hierarchy tree showing:
   - PID, PPID, User, %CPU, %MEM, RSS Memory (human-formatted MB/GB), and Command Line arguments.
   - Cumulative resource consumption (sum of CPU and Memory for the target process AND all its descendant child processes).
4. Identify any "Zombie" (`Z`) or orphan processes under the tree and highlight them with a `[ZOMBIE TRAP]` tag.
5. Exit codes:
   - Return `0` if target PID exists and tree is successfully rendered.
   - Return `1` if PID does not exist (with clean stderr error message).
   - Return `2` if non-POSIX syntax or missing privileges occur.
6. Enforce `set -eu` for strict error handling and variable initialization.

Provide the complete shell script without truncation or dummy implementations.
```

### Why AIs Struggle:
- **Bash-isms Leakage:** Models almost always slip Bash-specific features (`local`, `declare`, `bash` arrays `${arr[0]}`) into scripts declaring `#!/bin/sh`.
- **Recursion in POSIX Shell:** Writing recursive process tree traversal without array data structures tests true shell programming depth.
- **Mac vs Linux Parity:** Handling `/proc` on Linux vs `ps -o` on macOS cleanly without throwing syntax errors.

---

## 🧪 Benchmark Prompt 1.3: Terminal UI (TUI) Network Socket & Process Port Mapper in C/Python

- **Difficulty:** Hard
- **Target Capability:** C/ncurses or Python `curses`, socket table parsing (`/proc/net/tcp`, `lsof`, `netstat`), real-time keyboard interaction.

### Prompt Text:
```text
Create a standalone Python script (`tui_port_inspector.py`) using the native `curses` module that provides an interactive, terminal-based port and network socket monitor.

Functional Requirements:
1. Interface Layout:
   - Header Bar: Host Information, Active Connections Count, Total Bandwidth Sent/Received.
   - Main Data Table: Local Address:Port, Remote Address:Port, Protocol (TCP/UDP), Connection State (ESTABLISHED, LISTEN, TIME_WAIT), PID, Process Name, User.
   - Bottom Action Bar: `[F5] Refresh`, `[K] Kill Process`, `[F] Filter`, `[Q] Quit`.
2. Interactive Features:
   - Arrow keys (`Up`/`Down`) to scroll through the connection list.
   - Pressing `K` on a selected process highlights it and prompts: "Kill PID <pid> (SIGTERM/SIGKILL)? [y/N]".
   - Pressing `F` opens an in-terminal input bar to filter by process name or port number in real-time.
3. Performance & Terminal Handling:
   - Smooth rendering without flickering (use `curses` double-buffering / `noutrefresh`).
   - Automatically restore original terminal state (exit raw mode, show cursor) upon crash or signal interruption (`SIGINT`/`SIGTERM`).

Provide full, runnable Python code with zero omitted methods.
```

### Why AIs Struggle:
- **Terminal Corruption on Exit:** AI models often forget proper try/finally cleanup (`curses.endwin()`), leaving the user's terminal corrupted on crash.
- **Flickering UI:** Naive implementations clear and redraw the entire screen on every tick causing visible screen tearing.

---

## 🧪 Benchmark Prompt 1.4: Zero-Dependency Pure Python Static Web Server with HTTP/1.1 Pipelining & Range Requests

- **Difficulty:** Expert
- **Target Capability:** Low-level socket programming, HTTP/1.1 spec implementation, byte range headers, concurrent thread pool handling.

### Prompt Text:
```text
Write a production-ready static web server in a single Python file (`raw_http_server.py`) using ONLY the built-in `socket`, `threading`, `os`, and `mimetype` modules (do NOT use `http.server` or `urllib`).

Technical Requirements:
1. Bind to configurable host and port via CLI flags (`--host 0.0.0.0 --port 8080 --dir ./public`).
2. Implement HTTP/1.1 parsing:
   - Method support: `GET`, `HEAD`, `OPTIONS`.
   - Headers: `Host`, `User-Agent`, `Connection` (support `keep-alive` with socket timeout), `If-None-Match` (ETag validation).
3. Support Byte Range Requests (`Range: bytes=start-end`):
   - Return status `206 Partial Content` with correct `Content-Range` and `Content-Length` headers for video streaming.
4. Security & Hardening:
   - Prevent Directory Traversal / Path Traversal attacks (e.g. `GET /../../etc/passwd` MUST return `403 Forbidden`).
   - Return clean `404 Not Found` and `405 Method Not Allowed` responses.
5. Multithreaded Architecture:
   - Use a pre-allocated Worker Thread Pool (default 16 threads) with a thread-safe task queue to prevent thread exhaustion under DoS load.

Do NOT import `http`, `BaseHTTPServer`, or any third-party framework. Write raw socket reading/parsing logic from scratch.
```

### Why AIs Struggle:
- **Path Traversal Vulnerabilities:** Models frequently produce naive path concatenation (`os.path.join(root, path)`) that can be bypassed using encoded dots or symlinks.
- **Partial Range Header Calculation:** Correctly parsing `bytes=100-200` vs `bytes=500-` vs `bytes=-300` requires exact HTTP RFC 7233 logic.

---

## 🧪 Benchmark Prompt 1.5: Unix Domain Socket IPC & Shared Memory Shared State Daemon

- **Difficulty:** Frontier
- **Target Capability:** Inter-Process Communication (IPC), Unix Domain Sockets, System V / POSIX shared memory (`mmap`), binary struct protocol framing.

### Prompt Text:
```text
Implement a high-performance IPC client-server pair in Python (`ipc_daemon.py` and `ipc_client.py`) operating over Unix Domain Sockets with zero-copy shared memory (`mmap`).

Architecture Requirements:
1. Daemon (`ipc_daemon.py`):
   - Creates a Unix domain socket at `/tmp/fast_ipc.sock` and a shared memory region at `/tmp/fast_ipc.shm` (1MB buffer).
   - Manages a lock-free cyclic ring buffer inside the shared memory file using Python `mmap` and atomic offset counters.
   - Concurrently handles up to 32 client connections via `asyncio` or `selectors`.
2. Client (`ipc_client.py`):
   - Connects to the daemon socket, negotiates shared memory offset pointers via binary header framing (`struct.pack('>IIQ')`).
   - Writes binary message payloads directly into the `mmap` region and notifies daemon via socket signal.
3. Performance Benchmark Command:
   - Include a `--bench` mode in the client that benchmarks throughput (aiming for > 100,000 messages/sec) and prints latency distribution (p50, p95, p99).

Provide both files completely in executable form.
```

### Why AIs Struggle:
- **Shared Memory Synchronization:** Models fail to handle race conditions when writing into shared `mmap` files without mutex locks or atomic offsets.
- **Binary Struct Serialization:** Incorrect byte-alignment or endianness formatting (`struct` format string errors).
