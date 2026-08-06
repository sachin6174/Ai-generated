# Category 14 — WebAssembly Parsers & Bytecode Translators

This benchmark category evaluates an AI model's binary compiler and WebAssembly specification decoding skills: LEB128 variable-length integer parsing, WASM section decoding, and WASM stack-based execution loops.

---

## 🧪 Benchmark Prompt 14.1: Pure Python WebAssembly (`.wasm`) Binary Module Decoder & Executor

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Binary Parsing, WebAssembly Core Specification, LEB128 Decoding, Type/Function/Code Section Parser.

### Prompt Text:
```text
Write a complete, single-file WebAssembly binary parser and stack interpreter in Python (`wasm_interpreter.py`).

Requirements:
1. Binary Section Parser:
   - Validate WASM Magic Number (`\x00asm`) and Version (`\x01\x00\x00\x00`).
   - Implement LEB128 (Little Endian Base 128) variable-length unsigned & signed integer decoder.
   - Decode Sections: Type Section (1), Function Section (3), Export Section (7), Code Section (10).
2. WASM Stack Interpreter Engine:
   - Execute WASM bytecodes: `i32.const`, `i32.add`, `i32.sub`, `i32.mul`, `call`, `return`.
3. Executable Verification Harness:
   - Parse and execute a raw byte string representing a compiled WebAssembly binary function `add(a: i32, b: i32) -> i32`.
   - Verify `add(40, 2)` returns `42`.

Provide 100% complete Python code without using `wasmtime` or external WASM runtimes.
```

### Why AIs Struggle:
- **LEB128 Decoding Bugs:** Models often miscalculate high bit continuation flags (`byte & 0x80`) in multi-byte LEB128 integers.
