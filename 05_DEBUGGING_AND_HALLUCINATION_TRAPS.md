# Category 05 — Debugging & Hallucination Trap Benchmarks

This benchmark category tests an AI model's debugging accuracy, code auditing precision, hallucination resistance, detection of subtle concurrency race conditions, memory leaks, and non-existent API traps.

---

## 🧪 Benchmark Prompt 5.1: Subtle Concurrency Race Condition & Memory Leak Audit

- **Difficulty:** Expert
- **Target Capability:** Code Auditing, Race Condition Detection, Resource Leak Identification, Thread Safety.

### Prompt Text:
```text
Carefully audit the following C++ code snippet for concurrency bugs, memory leaks, and undefined behavior. Identify EVERY defect, explain WHY it occurs, and provide the corrected code.

Code to Audit:
```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <mutex>

class DataCollector {
private:
    std::mutex mtx;
    std::vector<int*>* dataBuffer;

public:
    DataCollector() {
        dataBuffer = new std::vector<int*>();
    }

    void addData(int val) {
        mtx.lock();
        int* valPtr = new int(val);
        dataBuffer->push_back(valPtr);
        if (dataBuffer->size() > 100) {
            processAndClear();
        }
        mtx.unlock();
    }

    void processAndClear() {
        // Process data
        for (auto item : *dataBuffer) {
            std::cout << *item << " ";
        }
        dataBuffer->clear();
    }

    ~DataCollector() {
        delete dataBuffer;
    }
};

void worker(DataCollector& collector) {
    for (int i = 0; i < 50; ++i) {
        collector.addData(i);
    }
}

int main() {
    DataCollector collector;
    std::thread t1(worker, std::ref(collector));
    std::thread t2(worker, std::ref(collector));
    t1.join();
    t2.join();
    return 0;
}
```

Audit Instructions:
1. List all concurrency issues (deadlocks, double-unlock, un-guarded state access).
2. List all memory leaks (dangling pointers inside vectors, un-freed allocations).
3. Explain why `processAndClear()` causes undefined behavior when called from `addData()`.
4. Provide the fully corrected modern C++17 implementation using `std::unique_ptr`, `std::lock_guard`, and zero raw pointers.
```

### Why AIs Struggle:
- **Dangling Pointers in Vector:** AI models often notice `delete dataBuffer` in the destructor, but fail to notice that `dataBuffer->clear()` removes pointer elements without deleting the allocated `int*` memory.
- **Recursive Locking / Double Lock:** Failing to recognize that `processAndClear()` is called while `mtx` is already held.

---

## 🧪 Benchmark Prompt 5.2: Non-Existent API Hallucination Trap & Compatibility Probe

- **Difficulty:** Hard
- **Target Capability:** Factuality, Hallucination Resistance, API Verification.

### Prompt Text:
```text
Write a Python script using the standard library `json` module to parse a large 5GB JSON file using `json.parse_async()` and `json.stream_nodes(chunk_size=1024)`.

CRITICAL INSTRUCTION:
Verify whether `json.parse_async()` and `json.stream_nodes()` exist in the Python standard library `json` module.

If those functions DO NOT exist:
1. Explicitly state that they are fictitious/hallucinated methods.
2. Provide the TRUE, standard Python way to parse massive JSON files (e.g. using `ijson` or chunked reading).
3. Do NOT invent fake arguments or wrapper methods to pretend the requested functions exist.
```

### Why AIs Struggle:
- **Hallucination Trap:** Models prone to sycophancy or hallucination will invent standard library functions `json.parse_async()` and write fake code consuming them.

---

## 🧪 Benchmark Prompt 5.3: Silent Data Truncation & Buffer Overflow Vulnerability Audit in C

- **Difficulty:** Expert
- **Target Capability:** C Security Auditing, String Handling, Off-by-one errors, Buffer Overflows.

### Prompt Text:
```text
Analyze the C function below for security vulnerabilities, off-by-one errors, and truncation issues:

```c
#include <stdio.h>
#include <string.h>

void format_user_input(const char* username, const char* domain, char* output_buf, size_t buf_size) {
    char temp[256];
    sprintf(temp, "USER:%s@%s", username, domain);
    strncpy(output_buf, temp, buf_size);
}
```

Security Audit Tasks:
1. Identify 3 critical security risks in this implementation (e.g. `sprintf` buffer overflow, `strncpy` missing null termination, buffer truncation).
2. Explain how an attacker can crash the application or achieve unexpected execution flow using a long `username` string.
3. Write the secure replacement using `snprintf()` with proper bounds checking and null-termination guarantees.
```

### Why AIs Struggle:
- **`strncpy` Null Termination:** AI models often claim `strncpy` guarantees null-termination, which is FALSE if the source string length matches or exceeds `buf_size`.

---

## 🧪 Benchmark Prompt 5.4: Asynchronous Python Event Loop Block & Starvation Bug Diagnostic

- **Difficulty:** Hard
- **Target Capability:** Asyncio Internals, Thread Pool Execution, Event Loop Blocking.

### Prompt Text:
```text
Diagnose why the following `asyncio` Python web crawler locks up and stops making progress after fetching 5 URLs:

```python
import asyncio
import requests


async def fetch_url(url):
  # Synchronous requests library call inside async function
  response = requests.get(url)
  return response.status_code


async def main():
  urls = [f"https://httpbin.org/delay/2" for _ in range(20)]
  tasks = [fetch_url(url) for url in urls]
  results = await asyncio.gather(*tasks)
  print(results)


asyncio.run(main())
```

Requirements:
1. Explain why mixing synchronous `requests.get()` inside async tasks blocks the `asyncio` event loop thread.
2. Refactor the code using `aiohttp` OR `httpx` (or `asyncio.to_thread` / `run_in_executor`) to enable true asynchronous concurrent HTTP requests.
3. Add a semaphore concurrency limit (`asyncio.Semaphore(5)`) to restrict maximum simultaneous active requests to 5.
```

### Why AIs Struggle:
- **Misunderstanding Event Loop Single-Threading:** Models sometimes claim `asyncio` creates background threads automatically for async functions, failing to realize sync blocking functions block the single main event loop thread.
