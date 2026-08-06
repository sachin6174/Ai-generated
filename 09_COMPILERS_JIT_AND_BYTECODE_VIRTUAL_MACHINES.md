# Category 09 — Compilers, JIT Engines & Bytecode Virtual Machines

This benchmark category evaluates an AI model's programming language runtime design skills: Bytecode Instruction Set Architecture (ISA), Virtual Machine Execution Loops, Register Allocation, Pratt Parsers, and Intermediate Representation (IR) Optimization Passes.

---

## 🧪 Benchmark Prompt 9.1: Stack-Based Bytecode Virtual Machine with Garbage Collector in C/C++

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Virtual Machine Design, Bytecode ISA, Mark-and-Sweep Garbage Collection, Value Tagging / NaN Boxing.

### Prompt Text:
```text
Implement a complete Stack-Based Bytecode Virtual Machine and Mark-and-Sweep Garbage Collector in single-file C++17 or C (`stack_vm.cpp`).

Engine Architecture:
1. Bytecode Instruction Set (ISA):
   - Opcodes: `OP_CONSTANT`, `OP_ADD`, `OP_SUB`, `OP_MUL`, `OP_DIV`, `OP_PRINT`, `OP_POP`, `OP_DEFINE_GLOBAL`, `OP_GET_GLOBAL`, `OP_JUMP`, `OP_JUMP_IF_FALSE`, `OP_CALL`, `OP_RETURN`.
2. Value Representation:
   - Implement tagged unions or NaN Boxing for runtime values (`VAL_NUMBER`, `VAL_BOOL`, `VAL_OBJ`).
3. Garbage Collector (Mark-and-Sweep):
   - Objects (`ObjString`, `ObjClosure`, `ObjFunction`) allocated on heap.
   - Tracing GC: `markRoots()` traverses VM evaluation stack, global variables, and call frames.
   - `sweep()` frees un-marked heap objects and resets mark flags.
   - Trigger GC automatically when allocated memory exceeds dynamic threshold (`bytesAllocated > nextGC`).
4. Sample Execution Program:
   - Hand-craft bytecode instructions for a recursive Fibonacci function (`fib(10)`), execute it on the VM, and verify GC garbage collection runs cleanly without memory leaks.

Provide the complete executable file without skipping instruction handlers.
```

### Why AIs Struggle:
- **GC Sweep Stack Corruption:** Models often forget to mark active call frame functions or temporary stack evaluation values, causing the GC to free live objects mid-execution.

---

## 🧪 Benchmark Prompt 9.2: Pratt Parser & AST Constant Folding Compiler Optimization Pass

- **Difficulty:** Expert
- **Target Capability:** Compiler Optimizations, Pratt Precedence Parsing, AST Transformations, Constant Folding.

### Prompt Text:
```text
Write a complete Pratt Expression Parser and Compiler Optimizer in Python (`pratt_compiler_optimizer.py`).

Requirements:
1. Pratt Operator Precedence Parser:
   - Handle binary operators (`+`, `-`, `*`, `/`, `^`), unary operators (`-`, `!`), and parenthesized expressions with correct associativity and precedence tables.
2. AST Optimizer Pass (Constant Folding & Dead Code Elimination):
   - Traverses AST and evaluates constant subexpressions at compile time (e.g. `(3 + 5) * x` folds to `8 * x`).
   - Algebraic Simplifications: `x * 0` -> `0`, `x + 0` -> `x`, `x ^ 1` -> `x`, `false && x` -> `false`.
3. Disassembler & Emitter:
   - Emits target stack bytecode for the optimized AST.

Include unit tests comparing un-optimized vs optimized instruction count reductions.
```

### Why AIs Struggle:
- **Associativity & Precedence Table Bugs:** Incorrect binding power values in Pratt parser tables causing `2 + 3 * 4` to parse as `(2 + 3) * 4`.
